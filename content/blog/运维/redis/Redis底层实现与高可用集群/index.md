+++
title = "Redis 底层实现与高可用集群"
date = 2026-10-16T23:10:00+08:00
weight = 24
tags = ["Redis", "单线程", "跳表", "rehash", "主从复制", "Sentinel", "Cluster", "运维"]
summary = "Redis 系列（五）：从事件驱动、单线程模型、SDS 与底层编码讲起，再到渐进式 rehash、主从复制、Sentinel 故障转移与 Cluster 分片。"

+++

前一篇讲的是"怎么用"，这一篇往下挖：**Redis 内部是怎么跑的**，以及**怎么让它扛住故障**。

内容分两部分。前半部分解释几个经常被问到的原理问题：为什么说 Redis 是单线程的、`object encoding` 里的那些值是什么意思、哈希表扩容为什么不会卡住。后半部分讲高可用：主从复制、Sentinel、Cluster。

## 一、Redis 的事件驱动与命令执行模型

Redis 是**事件驱动**的服务器，核心是一个**事件循环**。

它要处理两类事件：

- **文件事件**：客户端连接、可读、可写。
- **时间事件**：定时任务，比如清理过期键、更新统计。

简化后的循环是这样的：

```text
while (server is running):
    处理到期的时间事件（如过期键清理）
    epoll_wait 等待文件事件（带超时）
    for 每个就绪的客户端连接:
        读请求 → 解析命令 → 执行命令 → 写响应
```

**关键点是 `epoll`（Linux 下的 I/O 多路复用）**。它让单个线程可以同时监听成千上万个连接，而不需要为每个连接开线程。这就是 Redis 能用单线程支撑高并发的原因——**瓶颈不在"有多少连接"，而在"命令执行有多快"**。

主循环里 `epoll_wait` 会带一个超时，这样即使没有网络事件，也能定期执行时间事件（比如 `hz` 控制的周期任务，默认每秒 10 次）。

## 二、单线程执行命令的含义与误区

### 1、准确的说法

"Redis 是单线程的"这句话**只说对了一半**。准确的说法是：

> **Redis 用单线程执行命令（命令的处理是串行的），但整个 Redis 进程不止一个线程。**

除了主线程，Redis 还有若干后台线程：

- **bio 线程**：处理 `UNLINK`、AOF fsync 等耗时操作。
- **AOF 重写 / RDB 保存**：fork 出子进程来做。
- **Redis 6 之后的 I/O 线程**：分担网络读写。

所以更精确的表述是：**命令的执行是单线程的，其他环节可以是多线程的**。

### 2、为什么命令执行要单线程

好处很明显：

- **模型简单**。不用考虑锁和竞态，代码容易维护。
- **命令天然原子**。一条命令执行期间不会被其他命令打断，这让 `INCR`、`SETNX` 天然安全。
- **避免了上下文切换和锁竞争的开销**。在内存操作足够快的前提下，单线程反而效率更高。

代价也很明确：**任何一条慢命令都会阻塞所有其他请求**。

### 3、实测：单线程阻塞

用一个 `DEBUG SLEEP` 命令模拟慢操作，观察其他客户端是否被阻塞：

```bash
daiyinbao@debian13:~$ redis-cli -p 6391 debug sleep 2 &
daiyinbao@debian13:~$ redis-cli -p 6391 ping
```

另一个终端里同时执行 `ping`，测量耗时：

```bash
daiyinbao@debian13:~$ time redis-cli -p 6391 ping
PONG

real	0m1.717s
user	0m0.015s
sys	0m0.026s
```

![DEBUG SLEEP 阻塞其他客户端](assets/image-2026101622010196.png)


**`ping` 本身只要几微秒，却等了 1.7 秒**——因为它在等 `debug sleep 2` 执行完。这就是单线程的直接后果。

同样的现象也会出现在：

- **`KEYS *`** 大键空间遍历。
- **大 key 的删除**（`DEL` 一个大 Hash）。
- **慢 Lua 脚本**。
- **`SORT`、`ZUNIONSTORE` 等复杂命令**。

Lua 脚本阻塞时，其他客户端会收到明确的提示：

```text
BUSY Redis is busy running a script. You can only call SCRIPT KILL or SHUTDOWN NOSAVE.
```

**这解释了为什么前面反复强调"慎用 O(N) 命令"**——在单线程模型下，一条慢命令的代价是整个实例的停顿。

## 三、I/O 多线程与命令执行的区别

Redis 6.0 引入了 **I/O 多线程**，但很多人误解了它的作用。

**它优化的只是网络 I/O，不是命令执行**：

```text
旧模型（单线程）：
  主线程：读 socket → 解析命令 → 执行命令 → 写 socket

I/O 多线程模型：
  I/O 线程们：读 socket → 解析命令 ┐
                                   ├→ 主线程：执行命令
  I/O 线程们：写 socket ←──────────┘
```

也就是说：

- **读取请求和写回响应**可以由多个 I/O 线程并行完成。
- **执行命令仍然是单线程**，一个接一个地跑。

**为什么这么设计**？因为在很多场景下，CPU 的瓶颈在网络的读写和协议解析上，而不是命令执行本身。把 I/O 并行化能提升吞吐，同时保持"命令串行"这个简单模型。

**默认是关闭的**：

```bash
127.0.0.1:6379> config get io-threads
1) "io-threads"
2) "1"
```

`io-threads 1` 表示只用主线程，也就是传统模型。要启用需要显式配置，通常建议设为 CPU 核数减一（且不超过 8）：

```text
io-threads 4
io-threads-do-reads yes
```

**结论**：I/O 多线程提升了网络吞吐，但**没有改变"慢命令会阻塞"这个事实**——因为命令执行依然是单线程的。

## 四、SDS 简单动态字符串

Redis 没有直接用 C 的字符串，而是自己实现了 **SDS（Simple Dynamic String）**。

**为什么不用 C 字符串**？C 字符串有几个硬伤：

- **获取长度要 O(N)**。`strlen` 得一直数到 `\0`。
- **二进制不安全**。C 字符串以 `\0` 结尾，没法存包含 `\0` 的数据（比如图片、序列化后的对象）。
- **拼接容易溢出**。需要手动管理内存。

**SDS 的结构**大致是：

```text
struct sdshdr {
    int len;      // 已使用长度
    int alloc;    // 已分配容量（不含 header 和 null）
    char buf[];   // 实际字节
}
```

带来的好处：

| 问题 | SDS 的解法 |
| --- | --- |
| 获取长度 O(N) | `len` 字段直接读，O(1) |
| 二进制不安全 | 用 `len` 判断结尾，可以存任意字节 |
| 拼接溢出 | 写入前检查并自动扩容 |
| 频繁扩容 | 预分配策略，减少内存重分配次数 |

**这解释了前面 `object encoding` 的一个现象**：

```bash
127.0.0.1:6379> set s "hello world"
OK
127.0.0.1:6379> object encoding s
"embstr"
127.0.0.1:6379> set long "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
OK
127.0.0.1:6379> object encoding long
"raw"
```

- **`embstr`**：短字符串（≤44 字节），SDS 头和字符串内存一起分配，只需要一次内存分配。
- **`raw`**：长字符串，SDS 头和数据分开分配。

44 这个数字的来历是：`redisObject`（16 字节）+ `sdshdr`（若干字节）+ 字符串 + `\0`，刚好凑成一个 64 字节的内存块。**这正是"用一次分配换取更好缓存局部性"的思路。**

## 五、List、Hash、Set、ZSet 的底层编码

Redis 的每个值都用 `redisObject` 表示，其中 `encoding` 字段决定底层用什么结构。**同一个逻辑类型，可以根据数据大小切换不同的编码**，这是 Redis 省内存的关键。

用 `object encoding` 观察：

```bash
127.0.0.1:6379> rpush l2 a
(integer) 1
127.0.0.1:6379> object encoding l2
"listpack"
127.0.0.1:6379> sadd s2 1 2
(integer) 2
127.0.0.1:6379> object encoding s2
"intset"
127.0.0.1:6379> hset h2 f v
(integer) 1
127.0.0.1:6379> object encoding h2
"listpack"
127.0.0.1:6379> zadd z2 1 a
(integer) 1
127.0.0.1:6379> object encoding z2
"listpack"
```

![object encoding 观察编码转换](assets/image-2026101622020196.png)


### 1、各类型的编码

| 类型 | 小数据量编码 | 大数据量编码 |
| --- | --- | --- |
| String | `int` / `embstr` | `raw` |
| List | `listpack` | `quicklist` |
| Hash | `listpack` | `hashtable` |
| Set | `intset`（全整数）/ `listpack` | `hashtable` |
| ZSet | `listpack` | `skiplist` |

### 2、转换的阈值

这些转换由配置控制。默认值：

```bash
127.0.0.1:6379> config get hash-max-listpack-entries
1) "hash-max-listpack-entries"
2) "512"
127.0.0.1:6379> config get zset-max-listpack-entries
1) "zset-max-listpack-entries"
2) "128"
127.0.0.1:6379> config get set-max-intset-entries
1) "set-max-intset-entries"
2) "512"
127.0.0.1:6379> config get set-max-listpack-entries
1) "set-max-listpack-entries"
2) "128"
127.0.0.1:6379> config get list-max-listpack-size
1) "list-max-listpack-size"
2) "-2"
```

`list-max-listpack-size` 的负值是有特殊含义的：

| 值 | 含义 |
| --- | --- |
| 正数 | 每个 listpack 最多存多少个元素 |
| `-1` | 每个 listpack 最大 4KB |
| `-2` | 每个 listpack 最大 8KB（默认） |
| `-3` | 每个 listpack 最大 16KB |
| `-4` | 每个 listpack 最大 32KB |
| `-5` | 每个 listpack 最大 64KB |

注意 List 的编码是 `quicklist`——**它是"由多个 listpack 组成的双向链表"**，兼顾了内存紧凑和插入效率。

### 3、实测编码转换

**Hash 在 512 字段处从 listpack 变成 hashtable**：

```bash
# 512 个字段
127.0.0.1:6379> object encoding h
"listpack"
# 第 513 个字段
127.0.0.1:6379> object encoding h
"hashtable"
```

**ZSet 在 128 个元素处从 listpack 变成 skiplist**：

```bash
127.0.0.1:6379> object encoding z
"listpack"
127.0.0.1:6379> object encoding z
"skiplist"
```

**Set 在 512 个整数处从 intset 变成 hashtable**：

```bash
127.0.0.1:6379> object encoding s
"intset"
127.0.0.1:6379> object encoding s
"hashtable"
```

**这些转换是单向的**——数据量涨上去之后就变不回来了，即使后来把元素删掉。这对内存规划有直接影响：

```text
一个曾经存过 600 个字段的 Hash，
即使删到只剩 10 个字段，
它的编码依然是 hashtable，比 listpack 占更多内存。
```

**实践建议**：如果知道某个 Hash/ZSet 可能超过阈值，要么从一开始就按大结构规划内存，要么主动分片控制在阈值以内。

## 六、哈希表扩容与渐进式 rehash

### 1、为什么需要 rehash

Redis 的全局键空间就是一个哈希表，Hash 类型的 `hashtable` 编码也是哈希表。哈希表需要**在装载因子过高时扩容**，否则冲突链会变长，查找变成 O(N)。

但 rehash 有个问题：**它需要重新计算所有键的位置**。如果数据量很大（比如几百万个键），一次性 rehash 会造成明显的停顿。

### 2、渐进式 rehash

Redis 的解法是**把 rehash 分摊到多次操作中**：

```text
同时维护两张哈希表：ht[0]（旧）和 ht[1]（新，容量翻倍）
    |
每条命令执行时，顺便迁移一部分数据
    |
查找时：先查 ht[0]，没有再查 ht[1]
新增时：直接写进 ht[1]
    |
迁移完成后，释放 ht[0]，用 ht[1] 替换它
```

这样**单次操作的额外开销很小**，避免了一次性停顿。

### 3、观察 rehash 过程

`info memory` 里可以看到 rehash 的状态：

```bash
daiyinbao@debian13:~$ redis-cli -p 6390 info memory | grep -E "rehashing|rehash"
mem_overhead_db_hashtable_rehashing:0
mem_overhead_db_hashtable_rehashing:524288
mem_overhead_db_hashtable_rehashing:0
mem_overhead_db_hashtable_rehashing:1048576
mem_overhead_db_hashtable_rehashing:0
```

在持续写入大量键的过程中，这个值**时而为 0 时而不为 0**，正好印证了"rehash 是分步进行、穿插在命令之间"的。

`memory stats` 里的字段能看得更细：

```bash
127.0.0.1:6379> memory stats
overhead.hashtable.main
18294176
overhead.db.hashtable.lut
6291456
overhead.db.hashtable.rehashing
2097152
db.dict.rehashing.count
1
keys.count
300000
keys.bytes-per-key
40
dataset.bytes
12176584
```

![memory stats 观察 rehash 开销](assets/image-2026101622030196.png)


- `overhead.db.hashtable.rehashing`：rehash 过程中额外占用的内存（正在迁移的那张表）。
- `db.dict.rehashing.count`：正在 rehash 的字典数量。**大于 0 就说明此刻正在 rehash**。

**这也解释了一个运维现象**：在数据量快速增长的阶段，内存占用会**比预期多出一部分**，因为要同时容纳新旧两张表。规划容量时要考虑这个峰值。

## 七、跳表与有序集合

ZSet 大数据量时用 **`skiplist`（跳表）** 实现。理解跳表能解释 ZSet 的性能特征。

**普通链表的问题**：查找是 O(N)，因为只能一个一个往后走。

**跳表的思路**：给链表加"多级索引"，类似给书加目录。

```text
Level 3:  1 -----------------------> 9
Level 2:  1 -------> 5 -----------> 9
Level 1:  1 -> 3 -> 5 -> 7 -> 9（完整链表）
```

查找时从最高层开始，发现下一个节点比目标大就往下一层走。这样查找复杂度降到 **O(log N)**，和平衡树相当，但**实现更简单，且天然支持范围查询**。

**为什么 Redis 用跳表而不是平衡树（如红黑树）**？

- **实现简单**。跳表的插入删除只需要调整指针，不需要旋转。
- **范围查询更自然**。找到起点后顺着底层链表往后走即可。
- **并发友好**（虽然 Redis 命令是单线程的，但跳表的锁粒度小）。
- **内存可控**。索引层数是概率性的，可以控制平均开销。

**注意 ZSet 其实用了两个结构**：

```text
ZSet = 字典（dict） + 跳表（skiplist）
       ↓                    ↓
   member → score       按 score 排序
```

- **字典**负责 O(1) 地查某个成员的分数（`ZSCORE`）。
- **跳表**负责按分数排序和范围查询（`ZRANGE`、`ZRANGEBYSCORE`）。

两个结构共享同一份成员对象（通过指针），所以内存开销是"字典 + 跳表"两部分。**这就是为什么前面的实测中，同样 10000 个元素，ZSet 约 997KB，明显高于 Set 的 517KB。**

## 八、渐进式遍历及其边界

前面讲过 `SCAN` 比 `KEYS` 安全，这里从实现角度解释**为什么 `SCAN` 那么设计**。

**`SCAN` 要解决的矛盾**：

- 要遍历全部数据，但又不能一次遍历完（会阻塞）。
- 分多次遍历时，数据可能被增删，结构可能 rehash。

**Redis 的应对是"游标 + 反向二进制迭代"**，它的核心保证是：

- **不会漏过"从遍历开始到结束一直存在"的元素**。
- 有可能会漏过"在遍历过程中新增"的元素。

**`SCAN` 的边界**再强调一遍：

- **可能返回重复元素**。因为 rehash 期间同一桶可能被访问两次。
- **不保证完整**。遍历期间被删除或新增的元素，行为不确定。
- **`COUNT` 只是建议值**。Redis 可能返回更多或更少。

所以 `SCAN` 的正确用法是：

```text
用游标循环遍历
对结果做去重（如果需要唯一性）
不要假设"遍历期间数据不变"
```

**如果业务真的需要一个稳定快照**，那就不该用 `SCAN`，而应该：

- 在低峰期用 `KEYS`（数据量小时）。
- 或者从**从库**遍历，避免影响主库。
- 或者用 RDB 文件离线分析。

## 九、大 Key 对延迟的影响

结合前面讲的实现细节，可以更清楚地解释大 Key 的危害。

**大 Key 为什么慢**：

- **`HGETALL`/`LRANGE key 0 -1` 这类命令要遍历整个结构**，O(N) 且在主线程执行。
- **删除大 Key**（`DEL`）要逐个释放元素，也是 O(N)。如果元素里还有嵌套引用，实际耗时可能远超预期。
- **序列化开销**。要把大量数据编码成 RESP 协议写回客户端。
- **网络传输**。几 MB 的数据会占满带宽，同时阻塞其他请求。
- **持久化时更容易触发 COW**。大 key 对应的内存页更多，fork 期间被改写的概率也更高。

**用 `DEBUG OBJECT` 看一个值的内部信息**：

```bash
127.0.0.1:6379> debug object k
Value at:0x7f7f660dff00 refcount:1 encoding:embstr serializedlength:2 lru:13779414 lru_seconds_idle:0
127.0.0.1:6379> debug object l
Value at:0x7f7f66122890 refcount:1 encoding:listpack serializedlength:19 lru:13779414 lru_seconds_idle:0
```

注意几个字段：

- `encoding`：底层编码（前面讲过）。
- `serializedlength`：序列化后的长度，**这个值能反映"如果这个 key 被写入 RDB 或传输到从库，会有多大"**。
- `refcount`：引用计数，用于共享对象。
- `lru`/`lru_seconds_idle`：最近访问时间，**LRU 淘汰策略的依据**。

`DEBUG OBJECT` 需要开启 `enable-debug-command`，生产环境默认关闭：

```bash
daiyinbao@debian13:~$ redis-server --port 6391 --enable-debug-command local
```

**大 Key 的处理原则**在前面第三篇讲过，这里补一个实现层面的理解：**因为删除大 Key 会阻塞，所以要用 `UNLINK` 让释放过程在后台线程完成。**

```bash
127.0.0.1:6379> unlink big:key
(integer) 1
```

`UNLINK` 只是把 key 从键空间摘除（O(1)），真正的内存回收交给后台线程。

## 十、主从复制原理

进入高可用部分。**主从复制的目标是：让从库拥有一份和主库相同的数据**，用于读扩展和故障恢复。

### 1、建立复制关系

配置方式有三种：

**配置文件**：

```text
replicaof 127.0.0.1 6379
```

**启动参数**：

```bash
daiyinbao@debian13:~$ redis-server --port 6380 --replicaof 127.0.0.1 6379
```

**运行时命令**（动态生效，重启失效）：

```bash
127.0.0.1:6379> replicaof 127.0.0.1 6481
OK
127.0.0.1:6379> replicaof no one
OK
```

`replicaof no one` 表示**断开复制关系，把自己提升为主库**——这是故障转移的关键操作。

### 2、复制流程

```text
1. 从库连接主库，发送 PSYNC
2. 主库决定是"全量复制"还是"部分重同步"
3. 全量：主库 fork 生成 RDB，发给从库，再把期间的写命令补发
   部分：只补发从库缺失的那部分命令
4. 之后主库持续把写命令传播给从库
```

复制是**异步**的：主库执行完写命令就返回给客户端，不等待从库确认。**这是 Redis 复制最重要的特征，也是很多一致性问题的根源。**

## 十一、全量复制与部分重同步

### 1、全量复制

**触发时机**：

- 从库第一次连接主库。
- 从库的复制偏移量已经不在主库的积压缓冲区范围内。
- 主库的 run_id 发生变化（比如重启）。

**流程**：

```text
主库 fork 出子进程生成 RDB 快照
    |
    v
把 RDB 发送给从库
    |
    v
从库加载 RDB（此时数据是"快照时刻"的状态）
    |
    v
主库把"生成快照期间新产生的写命令"补发给从库
    |
    v
数据追平，进入命令传播阶段
```

**全量复制的代价很大**：

- 主库要 fork，有 COW 内存开销。
- 要传输整个 RDB 文件，占用带宽。
- 从库加载 RDB 期间**无法提供服务**。

所以**要尽量避免频繁的全量复制**。

### 2、部分重同步

**部分重同步（PSYNC）** 是 Redis 2.8 引入的优化：如果从库只是短暂断开，重连后**只需要补发断连期间丢失的那部分命令**，不用重新传全量数据。

判断依据是：

- 主库的 `run_id` 是否变化。
- 从库的偏移量是否还在 `repl_backlog`（积压缓冲区）范围内。

观察主库状态：

```bash
127.0.0.1:6379> info replication
role:master
connected_slaves:1
slave0:ip=127.0.0.1,port=6480,state=online,offset=364444,lag=1
master_failover_state:no-failover
master_replid:799adfee88320f7d08d65e9a0255d03500ca507b
master_replid2:75d536cf62d93e897986eaa6eff9e69acde53170
master_repl_offset:364444
second_repl_offset:2928
repl_backlog_active:1
repl_backlog_size:1048576
repl_backlog_first_byte_offset:1
repl_backlog_histlen:364444
```

几个关键字段：

| 字段 | 含义 |
| --- | --- |
| `master_replid` | 当前复制 ID |
| `master_replid2` | 上一次的复制 ID（用于部分重同步） |
| `master_repl_offset` | 主库的复制偏移量 |
| `slaveN` 的 `offset` | 从库的偏移量 |
| `lag` | 从库落后主库的秒数 |

**`lag` 是判断主从延迟的核心指标**。它持续增长说明从库跟不上。

还可用 `WAIT` 命令**同步等待**复制完成：

```bash
127.0.0.1:6379> set waitkey v
OK
127.0.0.1:6379> wait 1 1000
(integer) 0
```

`WAIT numreplicas timeout` 表示"等待至少 numreplicas 个从库确认，最多等 timeout 毫秒"，返回实际确认的从库数。**返回 0 意味着没有从库在超时时间内确认**——这正说明了复制的异步性。

## 十二、复制积压缓冲区

`repl_backlog`（复制积压缓冲区）是**部分重同步的基础**。

它是一个**固定大小的环形缓冲区**，主库把最近的写命令都记在里面：

```bash
127.0.0.1:6379> info replication | grep backlog
repl_backlog_active:1
repl_backlog_size:1048576
repl_backlog_first_byte_offset:1
repl_backlog_histlen:364444
```

| 字段 | 含义 |
| --- | --- |
| `repl_backlog_active` | 是否启用 |
| `repl_backlog_size` | 缓冲区大小（默认 1MB） |
| `repl_backlog_first_byte_offset` | 缓冲区里第一条命令的偏移量 |
| `repl_backlog_histlen` | 当前已用大小 |

**工作原理**：

```text
从库断连时记录自己的 offset
    |
    v
重连后发送 PSYNC <run_id> <offset>
    |
    v
主库检查：offset 是否还在 backlog 范围内？
    |
    ├─ 在  → 部分重同步，只补发缺失部分
    └─ 不在 → 缓冲区已经被覆盖，只能全量复制
```

**默认 1MB 的缓冲区在高写入场景下很容易被覆盖**。如果写入量大约每秒 1MB，缓冲区只够撑 1 秒——从库只要断开超过 1 秒就要全量复制。

**调优建议**：

```text
# 按"预计最长断连时间 × 写入速率 × 2"来估
repl-backlog-size 64mb
```

比如预估从库最多断 60 秒，写入速率 1MB/s，那么至少需要 60MB，乘 2 的余量就是 120MB。

## 十三、主从延迟与读写一致性

**主从延迟是异步复制的必然结果**。常见原因：

- **网络延迟**。跨机房尤其明显。
- **从库处理能力不足**。主库能扛的写入量，从库可能扛不住（比如从库还要服务大量读请求）。
- **大 key 复制**。一个几 MB 的 key 会拖慢整个复制流。
- **从库执行耗时命令**。从库上的慢查询会阻塞复制线程。

**延迟带来的问题就是读写不一致**：

```text
用户写下订单（写主库）
    |
    v
立刻跳转到订单详情页（读从库）
    |
    v
从库还没同步到 → 查不到订单！
```

**几种应对方式**：

**方式一：写后读主库**。在"写操作之后的一段时间内"，强制读主库。

```text
用户写操作 → 设置一个短期的标记（如 Cookie 或 Session）
后续 N 秒内的读请求 → 强制走主库
超过 N 秒 → 恢复读从库
```

**方式二：用 `WAIT` 保证同步**。写完后等待至少一个从库确认：

```bash
127.0.0.1:6379> set order:1001 created
OK
127.0.0.1:6379> wait 1 100
(integer) 1
```

拿到返回值 1 后再返回给客户端，此时从库已经确认收到。代价是**增加了写请求的延迟**。

**方式三：关键数据不走从库**。强一致的读直接走主库，只有允许延迟的读才走从库。

**方式四：监控 `lag` 并动态路由**。`lag` 超过阈值时，把读请求切回主库。

**实践建议**：**不要默认"从库能提供强一致读"**。读从库适合报表、列表页、非关键展示这类能容忍延迟的场景。

## 十四、Sentinel 哨兵机制

主从解决了数据冗余，但**主库挂了怎么办**？手动 `replicaof no one` 再改一堆配置显然不现实。**Sentinel 就是用来做自动故障转移的**。

Sentinel 的功能：

- **监控**：持续检查主库、从库、其他 Sentinel 是否存活。
- **通知**：实例状态变化时通过 API 或 Pub/Sub 通知。
- **自动故障转移**：主库不可用时，选一个从库提升为新主库。
- **配置中心**：客户端可以从 Sentinel 查询当前的主库地址。

**部署结构**：

```text
        Sentinel 1
       /     |     \
Sentinel 2 ---+--- Sentinel 3
       \     |     /
        Master（主库）
         |        \
      Replica1   Replica2
```

**关键要求：Sentinel 必须部署奇数个，且至少 3 个。** 因为故障判定需要"多数派"同意，偶数容易脑裂。

### 搭建 Sentinel 环境

**第一步：准备主从**。启动一个主库和两个从库：

```bash
daiyinbao@debian13:~$ redis-server --port 6479 --daemonize yes --dir /home/xiaoyaoxian/redis-lab/repl/6479
daiyinbao@debian13:~$ redis-server --port 6480 --daemonize yes --dir /home/xiaoyaoxian/redis-lab/repl/6480 --replicaof 127.0.0.1 6479
daiyinbao@debian13:~$ redis-server --port 6481 --daemonize yes --dir /home/xiaoyaoxian/redis-lab/repl/6481 --replicaof 127.0.0.1 6479
```

**第二步：写 Sentinel 配置**。三个 Sentinel 分别用 26791/26792/26793 端口：

```text
port 26791
daemonize yes
dir /home/xiaoyaoxian/redis-lab/sentinel/s1
logfile /home/xiaoyaoxian/redis-lab/sentinel/s1/sentinel.log
sentinel monitor mymaster 127.0.0.1 6479 2
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
```

配置项的含义：

| 配置 | 含义 |
| --- | --- |
| `sentinel monitor <name> <ip> <port> <quorum>` | 监控的主库和判定所需的票数 |
| `down-after-milliseconds` | 多少毫秒无响应算"主观下线" |
| `failover-timeout` | 故障转移的超时时间 |
| `parallel-syncs` | 同时向新主库同步的从库数量 |

**第三步：启动 Sentinel**：

```bash
daiyinbao@debian13:~$ redis-server /home/xiaoyaoxian/redis-lab/sentinel/s1/sentinel.conf --sentinel
```

注意 `--sentinel` 参数，它让 Redis 以 Sentinel 模式启动。

**第四步：验证**。查询当前主库地址：

```bash
daiyinbao@debian13:~$ redis-cli -p 26791 sentinel get-master-addr-by-name mymaster
1) "127.0.0.1"
2) "6479"
```

查看从库列表和感知到的其他 Sentinel：

```bash
daiyinbao@debian13:~$ redis-cli -p 26791 sentinel replicas mymaster
```

## 十五、故障检测与自动故障转移

### 1、主观下线与客观下线

Sentinel 的故障判定分两步：

```text
主观下线（SDOWN）：
  某个 Sentinel 认为主库没响应（超过 down-after-milliseconds）
  这只是"我一个人的判断"

客观下线（ODOWN）：
  该 Sentinel 询问其他 Sentinel 的意见
  如果达到 quorum 个 Sentinel 都认为主库下线
  → 标记为客观下线，触发故障转移
```

**这个两步设计是为了防止误判**——单个 Sentinel 的网络抖动不应该导致故障转移。

### 2、故障转移流程

```text
1. 确认主库客观下线
2. Sentinel 之间选举出一个 Leader（基于 Raft 类似的算法）
3. Leader 从从库中选一个提升为新主库
4. 让其他从库复制新主库
5. 通知客户端新主库地址
```

**选从库的依据**（按优先级）：

- `replica-priority` 配置（值越小优先级越高）。
- 复制偏移量最大（数据最新）的。
- run_id 最小的。

### 3、实测故障转移

先确认当前主库，然后**停掉主库**：

```bash
daiyinbao@debian13:~$ redis-cli -p 26791 sentinel get-master-addr-by-name mymaster
1) "127.0.0.1"
2) "6479"

daiyinbao@debian13:~$ redis-cli -p 6479 shutdown nosave
```

等待约 10 秒后再次查询：

```bash
daiyinbao@debian13:~$ redis-cli -p 26791 sentinel get-master-addr-by-name mymaster
1) "127.0.0.1"
2) "6481"
```

![cluster info 查看集群状态](assets/image-2026101622040196.png)


**主库地址自动变成了 6481**。确认数据是否保留：

```bash
daiyinbao@debian13:~$ redis-cli -p 6480 get before:failover
"hello"
daiyinbao@debian13:~$ redis-cli -p 6481 get before:failover
"hello"
```

故障转移前的数据仍在。查看 Sentinel 日志可以看到完整的转移过程：

```text
+try-failover master mymaster 127.0.0.1 6479
+failover-state-select-slave master mymaster 127.0.0.1 6479
+failover-state-send-slaveof-noone slave 127.0.0.1:6481
+failover-state-wait-promotion slave 127.0.0.1:6481
+promoted-slave slave 127.0.0.1:6481
+failover-state-reconf-slaves master mymaster 127.0.0.1 6479
+failover-end master mymaster 127.0.0.1 6479
+switch-master mymaster 127.0.0.1 6479 127.0.0.1 6481
```

![cluster nodes 查看槽位分配](assets/image-2026101622050196.png)


最后一行 `+switch-master` 就是"主库切换"事件。

## 十六、Sentinel 的选举与配置

**Sentinel 之间怎么选出 Leader**？

- 基于**类似 Raft 的投票机制**。
- 每个 Sentinel 只能投一票，且只能投给同一个 epoch 的候选人。
- 拿到多数派（超过半数）票的成为 Leader。

**为什么要奇数个**？假设 3 个 Sentinel，quorum = 2：

- 挂掉 1 个，剩 2 个仍能满足 quorum，可以故障转移。
- 挂掉 2 个，剩 1 个不满足 quorum，**不会误判**。

如果是偶数个（比如 4 个），在部分网络分区时更容易出现"两边都以为自己够票"的脑裂。**3 个或 5 个是常见的配置。**

**Sentinel 的配置会自动重写**。故障转移后，Sentinel 会把新的主库地址写回 `sentinel.conf`：

```text
sentinel monitor mymaster 127.0.0.1 6479 2
# 故障转移后会被改写成
sentinel monitor mymaster 127.0.0.1 6481 2
```

**所以 Sentinel 的配置文件必须可写**，否则转移后会丢状态。同时**不要用配置管理工具强行覆盖它**，否则会丢失故障转移的结果。

**客户端怎么用 Sentinel**？不是连 Sentinel 的端口，而是让客户端库（如 Lettuce、Jedis）配置一个 Sentinel 列表：

```text
sentinel:
  master: mymaster
  nodes:
    - 127.0.0.1:26791
    - 127.0.0.1:26792
    - 127.0.0.1:26793
```

客户端启动时向 Sentinel 查询主库地址，并**订阅主库切换事件**，在切换后自动更新连接。这部分在下一篇的 Spring Boot 集成里会展开。

## 十七、高可用方案的边界

Sentinel + 主从能解决自动故障转移，但有几个明确的边界。

**边界一：故障转移期间有数据丢失风险**。因为复制是异步的，主库挂掉时可能有一部分写入还没同步到从库。这些数据在切换后就永久丢失了。

**边界二：故障转移需要时间**。从主库下线到新主库可用，通常需要几秒到几十秒（受 `down-after-milliseconds` 和 `failover-timeout` 影响）。这段时间服务不可用。

**边界三：无法水平扩展写**。所有写都在主库上，从库只能分担读。写能力受限于单机。

**边界四：容量受限于单机内存**。数据全量存在每一台机器上，没法通过加机器扩展容量。

**边界五：脑裂可能造成数据丢失**。网络分区时，旧主库可能还在接受写入，而 Sentinel 已经切换到了新主库。等网络恢复，旧主库的操作会丢失。

**结论**：Sentinel 适合**数据量在单机内存范围内、写压力不大、能接受秒级不可用**的场景。需要水平扩展写能力和容量时，就要上 Cluster。

## 十八、为什么需要 Redis Cluster

Sentinel 解决了可用性，但没解决**扩展性**。当出现下面这些问题时，就需要 Cluster：

- **数据量超过单机内存**。比如 100GB 数据，单机 32GB 内存放不下。
- **写入压力超过单机能力**。写请求集中在一个主库上是瓶颈。
- **需要更高的可用性**。单个主库的故障影响面太大。

Cluster 的目标是**水平分片**：把数据分散到多个主节点上，每个主节点负责一部分数据，并各自带从节点做冗余。

```text
       Cluster
    ┌─────┬─────┬─────┐
    M1    M2    M3        ← 3 个主节点，各负责一部分槽位
    |     |     |
    S1    S2    S3        ← 每个主节点带一个从节点
```

**好处**：

- **容量可以横向扩展**。加节点就能加内存。
- **写能力可以横向扩展**。不同主节点处理不同的 key。
- **部分节点故障只影响一部分数据**，其他槽位仍可用。

**代价**：

- **运维复杂度大幅上升**。节点管理、数据迁移、故障转移都更复杂。
- **多 key 操作受限**。跨槽的操作不被允许。
- **客户端必须支持 Cluster 协议**。

## 十九、哈希槽与数据分片

Redis Cluster 的核心概念是**哈希槽（hash slot）**。

**整个集群共有 16384 个槽（0 ~ 16383）**，数据按下面的公式分配到槽，再由槽分配到节点：

```text
slot = CRC16(key) mod 16384
```

**为什么是 16384 个槽**？

- **够用且够细**。16384 个槽足以让数据分布均匀。
- **心跳包大小可控**。每个节点都要维护一份槽位映射图，槽太多会让心跳包变大（16384 个槽用位图表示只要 2KB）。
- **16384 是 2 的 14 次方**，计算快。

**查看槽的分配情况**：

```bash
127.0.0.1:6379> cluster info
cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_slots_pfail:0
cluster_slots_fail:0
cluster_known_nodes:6
cluster_size:3
cluster_current_epoch:6
cluster_my_epoch:1
```

![MOVED 重定向](assets/image-2026101622060196.png)


| 字段 | 含义 |
| --- | --- |
| `cluster_state` | 集群状态，`ok` 表示所有槽都有节点负责 |
| `cluster_slots_assigned` | 已分配的槽数，必须是 16384 |
| `cluster_slots_ok` | 状态正常的槽数 |
| `cluster_slots_pfail` | 疑似故障的槽数 |
| `cluster_slots_fail` | 确认故障的槽数 |
| `cluster_known_nodes` | 节点总数 |
| `cluster_size` | 主节点数量（提供服务的分片数） |

**查看每个节点的槽位范围**：

```bash
127.0.0.1:6379> cluster nodes
0231913f... 172.19.0.5:6379@16379 slave c4f47f0c... 0 1792164375060 3 connected
59d94868... 172.19.0.6:6379@16379 slave f3bbd888... 0 1792164375162 1 connected
9665e3a6... 172.19.0.3:6379@16379 master - 0 1792164375000 2 connected 5461-10922
d1a07fcb... 172.19.0.7:6379@16379 slave 9665e3a6... 0 1792164375568 2 connected
c4f47f0c... 172.19.0.4:6379@16379 master - 0 1792164376077 3 connected 10923-16383
f3bbd888... 172.19.0.2:6379@16379 myself,master - 0 0 1 connected 0-5460
```

![redis-cli -c 自动重定向](assets/image-2026101622070196.png)


输出每行的格式是：

```text
<节点ID> <ip:port@集群总线端口> <角色> <主节点ID> <Ping时间> <Pong时间> <配置纪元> <连接状态> <负责的槽>
```

从最后两列可以看出 3 个主节点分别负责 `0-5460`、`5461-10922`、`10923-16383`——正好把 16384 个槽平分。

**计算某个 key 落在哪个槽**：

```bash
127.0.0.1:6379> cluster keyslot user:1001
(integer) 5712
127.0.0.1:6379> cluster keyslot user:2002
(integer) 15855
```

## 二十、节点间通信与集群拓扑

Cluster 里节点之间通过**集群总线（cluster bus）** 通信，端口是"服务端口 + 10000"。比如 6379 对应的集群总线端口是 16379：

```text
172.19.0.5:6379@16379
              ^^^^^ 
              这就是集群总线端口
```

**通信内容**：

- 心跳（ping/pong），用于故障检测。
- 槽位信息的同步。
- 故障转移的投票。
- 节点加入/移除的通知。

**每个节点都保存完整的槽位映射**，并通过 gossip 协议互相传播。所以**任何节点都能计算出某个 key 应该去哪个节点**，这也是为什么客户端连任意一个节点都能工作。

## 二十一、重定向：MOVED 与 ASK

客户端连到"错误的节点"时，节点不会自己转发请求，而是**返回重定向指令，让客户端去正确的节点**。

**`MOVED`**：表示**槽已经永久迁移到别的节点**。

```bash
daiyinbao@debian13:~$ redis-cli -h 127.0.0.1 -p 7001 set demo:1 hello
(error) MOVED 14352 172.19.0.4:6379
```

![cluster check 检查集群](assets/image-2026101622080196.png)


含义是：`demo:1` 属于槽 14352，这个槽现在由 `172.19.0.4:6379` 负责，客户端应该去那里。

**`ASK`**：表示**槽正在迁移中，这次请求请去目标节点执行**。

```text
ASK 14352 172.19.0.4:6379
```

区别在于：

| 重定向 | 含义 | 客户端行为 |
| --- | --- | --- |
| `MOVED` | 槽已永久迁移 | **更新本地槽位缓存**，以后都去新节点 |
| `ASK` | 迁移进行中，只是这次 | **只对本次请求**临时去目标节点，不更新缓存 |

**为什么要区分**？因为迁移是渐进的。迁移过程中，一部分 key 已经搬走了，一部分还在原节点。`ASK` 让客户端只处理当前这个 key，等迁移完成后才会收到 `MOVED`。

**`redis-cli` 加 `-c` 参数可以自动处理重定向**：

```bash
daiyinbao@debian13:~$ redis-cli -c -h 127.0.0.1 -p 7001 set demo:1 hello
-> Redirected to slot [14352] located at 172.19.0.4:6379
OK
```

![sentinel 故障转移后主库地址](assets/image-2026101622090196.png)


`-> Redirected to slot [...]` 就是 `redis-cli` 处理重定向的提示。**Java 客户端（Lettuce、Jedis）会自动处理，业务代码不需要关心。**

## 二十二、数据迁移与扩缩容

### 1、添加新节点

```bash
daiyinbao@debian13:~$ redis-cli --cluster add-node 127.0.0.1:7007 127.0.0.1:7001
```

新节点默认是**主节点，但没有槽**，所以还不会分担数据。要让它有数据，需要迁移槽过去。

如果是要加从节点：

```bash
daiyinbao@debian13:~$ redis-cli --cluster add-node 127.0.0.1:7008 127.0.0.1:7001 --cluster-slave --cluster-master-id <主节点ID>
```

### 2、迁移槽

**交互式迁移**：

```bash
daiyinbao@debian13:~$ redis-cli --cluster reshard 127.0.0.1:7001
```

它会依次询问：要迁移多少个槽、迁给哪个节点、从哪些节点迁。

**非交互式迁移**（适合脚本化）：

```bash
daiyinbao@debian13:~$ redis-cli --cluster reshard 127.0.0.1:7001 \
    --cluster-from <源节点ID> \
    --cluster-to <目标节点ID> \
    --cluster-slots 1000 \
    --cluster-yes
```

### 3、检查集群状态

```bash
daiyinbao@debian13:~$ redis-cli --cluster check 127.0.0.1:7001
[OK] 6 keys in 3 masters.
0.00 keys per slot on average.
>>> Performing Cluster Check (using node 127.0.0.1:7001)
M: f3bbd888... 127.0.0.1:7001
   slots:[0-5460] (5461 slots) master
   1 additional replica(s)
...
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.
```

![Sentinel 日志中的 switch-master](assets/image-2026101622100196.png)


`--cluster check` 会检查：

- 每个节点的槽位是否连续完整。
- 是否存在没有主人的槽（open slots）。
- 是否所有 16384 个槽都被覆盖。
- 配置文件是否一致。

**这是扩容/缩容后必做的验证。**

### 4、删除节点

```bash
daiyinbao@debian13:~$ redis-cli --cluster del-node 127.0.0.1:7001 <节点ID>
```

**注意：删除前必须先把它的槽迁走**，否则剩下的槽会变成"无人负责"，集群状态变成 `fail`。

### 5、重量级迁移的操作要点

- **迁移会消耗 CPU 和带宽**，建议在低峰期做。
- **`--cluster-from` 每次只能指定一个源节点**，多个源要分多次执行。
- **迁移过程中集群仍可服务**，但相关槽的请求会变慢（有重定向）。
- **迁移完成后要用 `--cluster check` 验证**。

## 二十三、多 Key 操作与 Hash Tag

Cluster 下最需要注意的是**多 key 操作的限制**。

**跨槽操作会被拒绝**：

```bash
daiyinbao@debian13:~$ redis-cli -h 127.0.0.1 -p 7001 mget demo:1 "{tag}:a"
(error) CROSSSLOT Keys in request don't hash to the same slot
```

`MSET`、`MGET`、`SINTER`、`SUNION`、涉及多个 key 的 Lua 脚本，都要求**所有 key 在同一个槽**。

**Hash Tag 就是用来强制"同槽"的**。规则是：**如果 key 里有 `{...}`，只有花括号里的内容参与哈希计算**。

```bash
127.0.0.1:6379> cluster keyslot "{user}:1001"
(integer) 5474
127.0.0.1:6379> cluster keyslot "{user}:2002"
(integer) 5474
```

因为两个 key 都用 `{user}` 作为 tag，所以**落到同一个槽**。这样多 key 操作就能正常执行：

```bash
daiyinbao@debian13:~$ redis-cli -c -h 127.0.0.1 -p 7001 mset "{user}:1001" a "{user}:2002" b
OK
daiyinbao@debian13:~$ redis-cli -c -h 127.0.0.1 -p 7001 mget "{user}:1001" "{user}:2002"
1) "a"
2) "b"
```

**Hash Tag 的使用原则**：

- **只在确实需要多 key 操作时用**。比如用 Lua 脚本做原子操作、需要 `SINTER` 的场景。
- **tag 的粒度要合理**。用 `{user}` 会让所有用户相关 key 落在同一个槽——如果用户数据量大，这会变成热点。
- **不要滥用**。如果所有 key 都用同一个 tag，等于退化成单机，失去了分片的意义。

**一个典型的合理用法**：用业务 ID 做 tag，让"同一个用户的多个 key"落在同一节点，既能做多 key 操作，又保证了整体分散：

```text
{order:1001}:detail      ┐
{order:1001}:status      ├─ 同一个订单的多个 key，同槽
{order:1001}:items       ┘
```

## 二十四、集群故障检测与选主

Cluster 的故障检测借鉴了 Sentinel 的思路，但由节点自己完成。

**故障判定**：

```text
1. 节点 A 发现节点 B 超过 cluster-node-timeout 没响应
   → 把 B 标记为 PFAIL（疑似下线）
2. A 通过 gossip 协议把这个信息告诉其他节点
3. 如果多数主节点都认为 B 是 PFAIL
   → B 被标记为 FAIL（确认下线）
```

**从节点提升**：

如果挂掉的是主节点，它的从节点会发起选举：

```text
1. 从节点发现自己的主节点是 FAIL
2. 从节点向其他主节点请求投票
3. 拿到多数主节点投票的从节点成为新主节点
4. 接管原主节点的所有槽
5. 通知客户端拓扑变化
```

**关键区别**：

| 对比项 | Sentinel | Cluster |
| --- | --- | --- |
| 故障检测者 | 独立的 Sentinel 进程 | 集群内的节点 |
| 是否需要额外进程 | 需要 | 不需要 |
| 选主范围 | 所有从库 | 故障主节点的从节点 |
| 判定依据 | quorum 票数 | 多数主节点 |

**`cluster-require-full-coverage`** 是一个重要配置（默认 `yes`）：如果任何槽不可用，**整个集群拒绝服务**。

```text
cluster-require-full-coverage yes
```

这个默认值比较保守：一个槽挂了，整个集群停摆。如果业务能容忍"部分数据不可用"，可以改成 `no`，让可用的槽继续服务。

## 二十五、Cluster、Sentinel 与单机部署的区别

最后用一张表把三种部署方式放在一起：

| 维度 | 单机 | 主从 + Sentinel | Cluster |
| --- | --- | --- | --- |
| **数据容量** | 单机内存 | 单机内存（每台全量） | 可水平扩展 |
| **写能力** | 单机 | 单机（写都在主库） | 可水平扩展 |
| **读能力** | 单机 | 可扩展（读从库） | 可扩展 |
| **自动故障转移** | 无 | 有（Sentinel） | 有（内置） |
| **服务端口** | 1 个 | 每个实例 1 个 + Sentinel 端口 | 每个实例 1 个 + 集群总线 |
| **客户端要求** | 无 | 需支持 Sentinel | 需支持 Cluster |
| **多 key 操作** | 无限制 | 无限制 | 受限于同槽 |
| **运维复杂度** | 低 | 中 | 高 |
| **适用数据量** | < 10GB | < 单机内存 | 大容量 |

**选型建议**：

- **数据量小、可接受短暂宕机** → 单机 + 持久化 + 定期备份。
- **数据量在单机内存内、需要自动故障转移** → 主从 + Sentinel。这是**最常用的生产方案**。
- **数据量超过单机内存，或写压力巨大** → Cluster。

**一个常见的误区**是"一上来就用 Cluster"。Cluster 的运维成本和多 key 限制都是实打实的代价，**在数据量没到瓶颈之前，Sentinel 方案更简单也更好维护**。

## 小结

这一篇从实现讲到架构：

**原理部分**：

- **Redis 用单线程执行命令**，`epoll` 让它能用单线程处理大量连接。实测证明一条慢命令会阻塞所有其他请求。
- **I/O 多线程只优化网络读写**，命令执行仍是单线程。
- **SDS 解决了 C 字符串的三个痛点**，`embstr`/`raw` 的划分是为了内存分配效率。
- **每种类型都有"小数据编码"和"大数据编码"**，超过阈值会单向转换，且不会转回来。
- **渐进式 rehash 把扩容开销分摊到多次操作**，代价是瞬时内存会多出一张表。
- **ZSet 用"字典 + 跳表"**，这也是它比 Set 更费内存的原因。

**架构部分**：

- **主从复制是异步的**，`lag` 和 `WAIT` 是观察同步状态的两个工具。
- **复制积压缓冲区决定部分重同步能否成功**，默认 1MB 通常偏小。
- **Sentinel 用"主观下线 + 客观下线"两步判定**，实测完成了自动故障转移和数据保留验证。
- **Sentinel 需部署 3 个以上奇数个**，配置文件会被自动改写，必须可写。
- **Cluster 用 16384 个哈希槽分片**，`MOVED` 是永久重定向，`ASK` 是临时重定向。
- **多 key 操作必须同槽**，Hash Tag 是解决手段，但要控制粒度避免热点。
- **Sentinel 解决可用性，Cluster 解决扩展性**，没到容量瓶颈前不必上 Cluster。

下一篇是最后一篇：用 Spring Boot 把 Redis 真正接进项目，并补充消息队列、限流和 Lua 脚本这些进阶专题。
