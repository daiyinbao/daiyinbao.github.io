+++
title = "Redis 持久化与内存管理"
date = 2026-10-16T22:50:00+08:00
weight = 22
tags = ["Redis", "RDB", "AOF", "持久化", "淘汰策略", "内存管理", "运维"]
summary = "Redis 系列（三）：讲清 RDB 与 AOF 的原理、配置与区别，fork 和写时复制带来的开销，以及过期删除、淘汰策略、大 Key 热 Key 与内存排查。"

+++

前两篇讲的是"怎么用"。这一篇讨论两个绕不开的运维问题：**重启后数据还在不在**，以及**内存不够时会发生什么**。

很多人对 Redis 有个误解，觉得它是"内存数据库，重启就丢"。实际上 Redis 有一套完整的持久化机制，只是它的持久化强度和 MySQL 不是一个量级——理解这个差异，才知道该把什么数据放在 Redis 里。

## 一、为什么以内存为主的 Redis 仍需要持久化

如果 Redis 真的只是缓存，丢了就回源重建，那确实可以不持久化。但现实中有很多数据**重建成本高，或者根本无法重建**：

- **缓存雪崩时的自保**。如果 Redis 重启后是空的，所有请求会瞬间打到 MySQL，很容易把数据库打挂。持久化能让重启后仍有一部分数据可用。
- **半持久化的业务数据**。比如文章阅读量、点赞数、积分，如果在内存里累加，丢了就真的丢了。
- **无法从数据库重建的数据**。比如用 Redis 存的分布式锁状态、限流的计数窗口、会话数据。
- **运维便利性**。有持久化文件就意味着可以**备份、迁移、复制到另一台机器**恢复。

所以结论是：**即使以内存为主，Redis 也必须能把内存状态落到磁盘**。它提供了两种机制：RDB 快照和 AOF 日志。

## 二、RDB 快照的原理与配置

### 1、RDB 是什么

RDB（Redis Database）是**某一时刻内存数据的二进制快照**。可以把它理解成"给整个数据集拍张照，存成一个文件"。

它的工作流程是：

```text
主进程 fork 出子进程
    |
    v
子进程把当前内存数据写入临时文件
    |
    v
写完后用临时文件替换旧的 dump.rdb
    |
    v
主进程继续处理请求
```

关键点在于：**fork 出来的子进程负责写文件，主进程不受影响继续服务**。这也是为什么 RDB 对性能影响相对小。

### 2、触发方式

RDB 有三种触发方式。

**配置自动触发**。默认配置是：

```text
save 3600 1 300 100 60 10000
```

意思是满足任意一条就触发：

- 3600 秒内至少 1 次修改。
- 300 秒内至少 100 次修改。
- 60 秒内至少 10000 次修改。

**手动触发**：

```bash
127.0.0.1:6379> bgsave
Background saving started
127.0.0.1:6379> lastsave
(integer) 1792163833
```

![bgsave 触发快照](assets/image-2026101622013348.png)


`bgsave` 是异步的，立即返回，后台子进程慢慢写。`lastsave` 返回上一次成功保存的 Unix 时间戳。

还有一个 `save` 命令（不带 `bg`），它是**同步阻塞**的，会卡住主进程直到写完。**生产环境永远不要用 `save`，用 `bgsave`。**

**关闭时触发**。Redis 正常关闭（收到 `SHUTDOWN`）时会执行一次保存。

### 3、观察 RDB 状态

```bash
127.0.0.1:6379> info persistence
loading:0
rdb_changes_since_last_save:1
rdb_bgsave_in_progress:0
rdb_last_save_time:1792163833
rdb_last_bgsave_status:ok
rdb_last_bgsave_time_sec:0
rdb_saves:5
rdb_last_cow_size:909312
```

![redis-check-rdb 校验 RDB](assets/image-2026101622023348.png)


![info persistence 查看持久化状态](assets/image-2026101622033348.png)


| 字段 | 含义 |
| --- | --- |
| `rdb_changes_since_last_save` | 距上次保存改了多少次 |
| `rdb_bgsave_in_progress` | 是否正在后台保存 |
| `rdb_last_bgsave_status` | 上次保存结果，`ok` 或 `err` |
| `rdb_last_bgsave_time_sec` | 上次保存耗时 |
| `rdb_last_cow_size` | 上次 fork 的写时复制内存开销 |

**`rdb_last_bgsave_status` 是必须监控的字段**。如果它变成 `err`，说明快照一直失败，此时磁盘上可能是很旧的数据。默认配置下，保存失败会让 Redis **拒绝写入**（`stop-writes-on-bgsave-error yes`），这是为了避免"以为有持久化，实际上没有"。

### 4、相关配置

```text
dir /var/lib/redis
dbfilename dump.rdb
rdbcompression yes
rdbchecksum yes
stop-writes-on-bgsave-error yes
```

- `dir`/`dbfilename`：文件位置和名字。
- `rdbcompression yes`：对字符串做压缩，省空间但费一点 CPU。
- `rdbchecksum yes`：写入 CRC64 校验和，能发现文件损坏。
- `stop-writes-on-bgsave-error yes`：保存失败时停止写入。

### 5、校验 RDB 文件

Redis 自带 `redis-check-rdb` 工具：

```bash
daiyinbao@debian13:~/redis-lab$ redis-check-rdb data/dump.rdb
[offset 0] Checking RDB file data/dump.rdb
[offset 26] AUX FIELD redis-ver = '8.0.2'
[offset 40] AUX FIELD redis-bits = '64'
[offset 52] AUX FIELD ctime = '1792163848'
[offset 67] AUX FIELD used-mem = '24100344'
[offset 88] Checksum OK
[offset 88] \o/ RDB looks OK! \o/
[info] 0 keys read
[info] 0 expires
```

![redis-check-aof 校验 AOF](assets/image-2026101622043348.png)


看到 `RDB looks OK!` 就说明文件完整。**迁移或恢复前先校验一遍，能避免把损坏的文件塞给新实例**。

## 三、AOF 日志的原理与刷盘策略

### 1、AOF 是什么

AOF（Append Only File）记录的是**每一条写命令**。可以理解成"把 Redis 执行过的写操作记成流水账，恢复时从头重放一遍"。

```text
客户端 SET k v
    |
    v
Redis 执行命令，同时把命令追加到 AOF 缓冲区
    |
    v
按 appendfsync 策略刷到磁盘
    |
    v
重启时重新执行 AOF 里的所有命令
```

看一个真实的 AOF 文件内容：

```text
SELECT
flushall
lazy:key
PXAT
1792163847846
noexpire:1
MULTI
exp:1
$100
xxxxxxxxxxxxxxxx...
PXAT
1792167447759
```

可以看到几个特点：

- 命令是**文本（RESP 协议）**形式，可读性好。
- 设置了过期时间的键，写的是 `PXAT`（绝对过期时间戳）而不是相对秒数。这样重放时不会因为时间流逝而出错。
- 多条命令会被包在 `MULTI`/`EXEC` 里，保证原子重放。

### 2、三种刷盘策略

`appendfsync` 决定什么时候把缓冲区刷到磁盘，这是 AOF 最关键的配置：

```text
appendfsync everysec
```

| 策略 | 行为 | 数据安全性 | 性能 |
| --- | --- | --- | --- |
| `always` | 每条命令都 fsync | 最高，几乎不丢 | 最差，每次写都等磁盘 |
| `everysec` | 每秒 fsync 一次 | 最多丢 1 秒数据 | 好（推荐） |
| `no` | 交给操作系统决定 | 最差，可能丢几十秒 | 最好 |

**默认的 `everysec` 是绝大多数场景的正确答案**。它在可靠性和性能之间取了个平衡：正常情况最多丢 1 秒的数据。

`always` 虽然最安全，但每条写命令都要等一次磁盘 fsync，QPS 会大幅下降，除非业务对一致性要求极高，否则不建议。

### 3、AOF 重写

AOF 是"追加"的，命令越积越多，文件会越来越大。比如一个计数器被 `INCR` 了一万次，AOF 里就有一万条命令——但恢复时其实只需要最后那条 `SET`。

**AOF 重写就是把这些冗余命令压缩成能表达当前状态的最少命令。**

```bash
127.0.0.1:6379> bgrewriteaof
Background append only file rewriting started
```

重写由 `BGREWRITEAOF` 或以下配置自动触发：

```text
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

含义是：**AOF 文件比上次重写后的大小增长超过 100%，且总大小超过 64MB 时，自动触发重写**。

### 4、AOF 的文件结构

Redis 7 之后，AOF 不再是单一文件，而是放在 `appendonlydir` 目录下：

```bash
daiyinbao@debian13:~/redis-lab/data/appendonlydir$ ls
appendonly.aof.1.base.rdb    # 基础文件（可能是 RDB 格式）
appendonly.aof.1.incr.aof    # 增量命令文件
appendonly.aof.manifest      # 清单，记录有哪些文件
```

清单文件内容：

```text
file appendonly.aof.1.base.rdb seq 1 type b
file appendonly.aof.1.incr.aof seq 1 type i startoffset 0
```

**多文件设计的好处很明显**：重写时只需生成新的 base 文件，不用重写全部历史；增量文件也能按大小滚动。这个改动让 AOF 的重写和恢复都更高效。

### 5、校验与修复 AOF

```bash
daiyinbao@debian13:~/redis-lab/data/appendonlydir$ redis-check-aof appendonly.aof.1.incr.aof
Start checking Old-Style AOF
AOF analyzed: filename=appendonly.aof.1.incr.aof, size=16887857, ok_up_to=16887857, ok_up_to_line=1153567, diff=0
AOF appendonly.aof.1.incr.aof is valid
```

![rdb_last_cow_size 观察 COW 开销](assets/image-2026101622053348.png)


如果 AOF 末尾因为崩溃而写了一半，可以用 `--fix` 把不完整的部分截掉：

```bash
daiyinbao@debian13:~$ redis-check-aof --fix appendonly.aof.1.incr.aof
```

**这一步会丢弃最后一个不完整命令之后的数据，但能让 Redis 正常启动。** 相比整个实例起不来，这是更可接受的取舍。

## 四、RDB 与 AOF 的区别

把两者放在一起对比：

| 维度 | RDB | AOF |
| --- | --- | --- |
| 记录内容 | 数据快照 | 写命令 |
| 文件大小 | 小（可压缩） | 大（需重写压缩） |
| 恢复速度 | 快（直接加载） | 慢（重放命令） |
| 数据安全性 | 差（可能丢几分钟） | 好（最多丢 1 秒） |
| 对性能影响 | 小（fork + COW） | 略大（持续写盘） |
| 可读性 | 二进制，不可读 | 文本，可读，便于分析 |
| 适用场景 | 备份、灾难恢复、容许丢少量数据 | 对数据安全要求较高的场景 |

一个实用的判断：

```text
纯缓存，丢了能回源重建  → 只用 RDB，甚至可以不开
数据有价值，不能丢太多  → RDB + AOF 同时开
```

## 五、混合持久化

RDB 恢复快但可能丢数据，AOF 数据安全但恢复慢。**混合持久化（aof-use-rdb-preamble）把两者的优点结合起来**：

```text
aof-use-rdb-preamble yes
```

开启后，AOF 重写时生成的新文件是**"前半部分是 RDB 格式的快照，后半部分是 AOF 格式的增量命令"**。

```text
[ RDB 格式的基础数据 ][ AOF 格式的增量命令 ]
       恢复快              数据全
```

恢复时先加载 RDB 部分（快），再重放增量命令（少），既快又完整。Redis 4.0 引入这个特性，**Redis 5.0 之后默认就是开启的**（`aof-use-rdb-preamble yes`），所以现在开启 AOF 其实就自动用上了混合持久化。

从上面 `appendonlydir` 的 `ls` 结果也能看出来：基础文件是 `appendonly.aof.1.base.rdb`，扩展名就是 `.rdb`。

## 六、fork、写时复制与内存开销

这一节解释一个常见的生产问题：**"为什么 Redis 一执行 bgsave，内存就涨了一大截？"**

### 1、fork 的基础知识

Redis 用 `fork()` 创建子进程来做持久化。现代 Linux 的 `fork` 使用**写时复制（Copy-On-Write，COW）**：fork 之后父子进程**共享同一份物理内存页**，只有在某一方写入时，才把该页复制一份。

```text
fork 前：   [ Redis 主进程 ] ---> [ 物理内存页 ]

fork 后：   [ Redis 主进程 ] --+
                               +--> [ 同一份物理内存页 ]（只读共享）
            [ 子进程 ] --------+

写入时：    [ 主进程改某页 ] ---> 复制出新页（COW）
```

### 2、COW 带来的内存开销

问题在于：**fork 期间如果主进程有大量写入，被修改的内存页就得复制，内存占用可能翻倍。**

极端情况下，如果 fork 期间几乎所有数据都被改了一遍，内存消耗接近 `used_memory` 的量级。虽然实际很难达到，但**规划容量时必须留出余量**，尤其是在"写很多、数据又大"的实例上。

`info persistence` 里的 `rdb_last_cow_size` 就是这个开销的度量：

```bash
127.0.0.1:6379> info persistence | grep cow
rdb_last_cow_size:909312
```

同时还有几个相关字段：

```text
current_cow_peak:0
current_cow_size:0
current_fork_perc:0.00
current_save_keys_processed:0
current_save_keys_total:0
```

**`current_fork_perc` 表示持久化进度**，长耗时快照时可以观察它。如果它长时间卡住不动，说明数据量大或者磁盘慢。

### 3、怎么减少 fork 的开销

- **控制单实例数据量**。数据越大，fork 和 COW 的代价越高。这也是 Redis 建议单实例不超过 10GB 级的原因之一。
- **避开写入高峰做持久化**。调整 `save` 的时间点，或者用 `bgsave` 手动在低峰触发。
- **开启 `lazyfree`**。Redis 4.0 起，删除大 key 可以异步进行，避免主线程卡顿：

```text
lazyfree-lazy-eviction no
lazyfree-lazy-expire no
lazyfree-lazy-server-del no
lazyfree-lazy-user-del no
```

这几个默认都是 `no`，对延迟敏感的场景可以按需开启。比如 `lazyfree-lazy-expire yes` 能让过期大 key 的删除在后台完成。

- **关闭透明大页（THP）**。THP 会让 COW 的粒度从 4KB 变成 2MB，显著放大内存复制开销。生产环境通常建议关闭。

## 七、持久化文件损坏与恢复

### 1、RDB 损坏

先用工具检查：

```bash
daiyinbao@debian13:~$ redis-check-rdb dump.rdb
```

如果文件损坏，`redis-check-rdb` 会指出出错的位置。RDB 的容错能力比较弱——**如果中间某处损坏，后面的数据通常无法恢复**。

应对手段主要是**多个备份点**：定期把 RDB 文件传到对象存储，保留多个历史版本。

### 2、AOF 损坏

AOF 的问题通常出在**末尾**（崩溃时最后一条命令没写完）。此时：

```bash
daiyinbao@debian13:~$ redis-check-aof --fix appendonly.aof.1.incr.aof
```

`--fix` 会从后往前找到最后一个完整命令，把之后的内容截断。**代价是丢掉最后那部分数据，但实例能正常启动。**

### 3、恢复流程

把持久化文件放到 `dir` 指定的目录，然后启动 Redis：

```bash
daiyinbao@debian13:~$ sudo systemctl restart redis-server
daiyinbao@debian13:~$ redis-cli info persistence | grep loading
loading:0
```

启动时看两个信号：

- **日志里的加载信息**，会打印加载了哪个文件、多少 key。
- **`info persistence` 的 `loading` 字段**，加载期间是 1。

如果同时存在 RDB 和 AOF，**Redis 优先用 AOF 恢复**，因为 AOF 通常更新更完整。

## 八、如何选择持久化策略

给一套按场景的推荐：

| 场景 | RDB | AOF | 说明 |
| --- | --- | --- | --- |
| 纯缓存，可回源 | 可选 | 关 | 追求性能优先，甚至可以全关 |
| 缓存 + 少量状态数据 | 开 | 开（everysec） | 兼顾性能和安全 |
| 重要业务数据 | 开 | 开（everysec） | 标准推荐，RDB 用于备份 |
| 极高一致性要求 | 开 | 开（always） | 接受性能下降 |
| 只做数据备份/迁移 | 开 | 关 | RDB 文件小、恢复快 |

落到配置上，一个比较稳妥的模板是：

```text
# RDB：低频全量备份
save 900 1
save 300 10
save 60 10000

# AOF：秒级持久化
appendonly yes
appendfsync everysec
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
aof-use-rdb-preamble yes
```

**同时开 RDB 和 AOF 是常见做法**：AOF 保证数据基本不丢，RDB 用于快速恢复和备份。

## 九、Key 的过期时间与 TTL

持久化解决"数据存不存下来"，接下来讲"数据什么时候该删掉"。先回顾 TTL（第一篇讲过，这里补几个细节）。

设置过期的几种方式：

```bash
127.0.0.1:6379> setex session:abc 3600 "token"
OK
127.0.0.1:6379> set cache:1 "v" EX 60
OK
127.0.0.1:6379> expire session:abc 1800
(integer) 1
127.0.0.1:6379> pexpire session:abc 1800000
(integer) 1
127.0.0.1:6379> expireat session:abc 1792170000
(integer) 1
```

TTL 的返回值再强调一次，因为它影响排查：

| 返回 | 含义 |
| --- | --- |
| > 0 | 剩余秒数 |
| -1 | 存在但永不过期 |
| -2 | 键不存在 |

## 十、惰性删除与定期删除

Redis 怎么删除过期的键？它不是"到点就删"，而是两种策略配合。

### 1、惰性删除

**访问时才检查是否过期**。当客户端访问一个键时，Redis 先看它有没有过期，过期就删掉再返回 `nil`。

```bash
127.0.0.1:6379> set lazy:key v PX 100
OK
127.0.0.1:6379> get lazy:key
"v"
```

等 300 毫秒后再访问：

```bash
127.0.0.1:6379> exists lazy:key
(integer) 0
127.0.0.1:6379> ttl lazy:key
(integer) -2
```

惰性删除的优点是**不浪费 CPU**，缺点是**如果某个过期键一直不被访问，它会长期占着内存**。

### 2、定期删除

为了弥补惰性删除的漏洞，Redis 会**周期性地随机抽查一部分带过期时间的键，把过期的删掉**。

这个周期由 `hz` 控制，默认 10，表示每秒执行 10 次：

```bash
127.0.0.1:6379> config get hz
1) "hz"
2) "10"
```

抽查的机制是：每次随机取若干个设置了过期时间的键，删除其中已过期的；如果过期比例超过 25%，就继续抽，直到比例降下来或者达到时间上限。**这是一种折中——既不会长时间阻塞，又能持续清理。**

两种策略配合的效果是：**被访问的过期键立刻消失，不被访问的过期键最终也会被清掉**。

## 十一、maxmemory 配置

Redis 默认 `maxmemory 0`，也就是**不限制内存**。这意味着它会一直申请内存直到把机器撑爆，然后被系统 OOM Killer 杀掉。

```bash
127.0.0.1:6379> config get maxmemory
1) "maxmemory"
2) "0"
```

**生产环境必须显式设置 `maxmemory`**，而且通常要留出余量：

```text
# 假设机器 8GB 内存，Redis 最多用 5GB
maxmemory 5gb
```

为什么不能设成 8GB？因为还要考虑：

- **fork 时的 COW 开销**，可能额外占用几十个百分点。
- **内存碎片**，`used_memory_rss` 通常大于 `used_memory`。
- **复制缓冲区**，主从复制时会有额外内存。
- **客户端的输出缓冲区**。

经验值是**留 30%~50% 余量**，具体看写入压力和 fork 频率。

## 十二、noeviction、LRU、LFU 等淘汰策略

设置了 `maxmemory` 之后，内存满了怎么办？这由 `maxmemory-policy` 决定。

```bash
127.0.0.1:6379> config get maxmemory-policy
1) "maxmemory-policy"
2) "noeviction"
```

八种策略可以分成三组：

| 策略 | 淘汰范围 | 选择依据 |
| --- | --- | --- |
| `noeviction` | 不淘汰 | 内存满了直接对写操作报错 |
| `allkeys-lru` | 所有键 | 最久未使用的 |
| `allkeys-lfu` | 所有键 | 使用频率最低的 |
| `allkeys-random` | 所有键 | 随机 |
| `volatile-lru` | 有 TTL 的键 | 最久未使用的 |
| `volatile-lfu` | 有 TTL 的键 | 使用频率最低的 |
| `volatile-random` | 有 TTL 的键 | 随机 |
| `volatile-ttl` | 有 TTL 的键 | 剩余生存时间最短的 |

**`noeviction` 的实际行为**：内存满了之后，**写命令会直接报错**，但读命令正常。

```bash
127.0.0.1:6379> set newkey 1
(error) OOM command not allowed when used memory > 'maxmemory'.
```

这其实是一种保护——**宁可让写入失败，也不悄悄删掉数据**。对于不能丢数据的场景（比如当数据库用），应该用 `noeviction`，并通过监控提前扩容。

**`allkeys-lru` 的实际行为**：内存满了就淘汰最久未使用的键，写入继续成功。

```bash
127.0.0.1:6379> config set maxmemory-policy allkeys-lru
OK
127.0.0.1:6379> set a 1
OK
127.0.0.1:6379> info stats | grep evicted_keys
evicted_keys:27504
```

`evicted_keys` 就是被淘汰的键数量。**这个指标持续增长，说明内存长期吃紧，要么扩容，要么优化数据结构。**

LRU 和 LFU 的区别值得单独说：

- **LRU（Least Recently Used）**：淘汰最久没被访问的。关注"最近用没用过"。
- **LFU（Least Frequently Used）**：淘汰访问频率最低的。关注"用得多不多"。

**LFU 更适合有明显冷热分化的场景**。比如一个偶尔被扫一次、但实际几乎没价值的冷数据，用 LRU 会因为"刚被访问过"而保留；用 LFU 则会因为"总访问次数低"被淘汰。

LRU/LFU 都是**近似算法**，通过随机采样（`maxmemory-samples`，默认 5）来估算，而不是维护精确的排序结构。这样省内存也省 CPU。

## 十三、过期删除与内存淘汰的区别

这两个概念经常被混淆，其实完全不同：

| 对比项 | 过期删除 | 内存淘汰 |
| --- | --- | --- |
| 触发原因 | 键的 TTL 到了 | 内存使用超过 `maxmemory` |
| 删除对象 | 已过期的键 | 未过期的键（也可能是过期的） |
| 由谁决定 | 键自身的过期时间 | `maxmemory-policy` |
| 影响 | 正常的数据生命周期 | 可能删除业务上还需要的数据 |

**一句话区分：过期删除是"该删了"，内存淘汰是"没地方放了"。**

两者在监控上的指标也不同：

- **过期删除** 看 `expired_keys`。
- **内存淘汰** 看 `evicted_keys`。

```bash
127.0.0.1:6379> info stats | grep -E "expired_keys|evicted_keys"
expired_keys:2
evicted_keys:22448
```

**`evicted_keys` 快速增长是危险的信号**——意味着缓存命中率会下降，请求会穿透到数据库。应该立即排查。

## 十四、大 Key 与热 Key 的风险

### 1、大 Key

大 Key 指**单个键的 value 特别大**，比如一个存了几百万元素的 Hash、一个几 MB 的 String。

它的危害是多方面的：

- **阻塞主线程**。删除一个大 Hash、对它做 `HGETALL`，都是 O(N) 操作，会卡住整个实例。
- **放大持久化开销**。大 key 在 fork 时更容易触发 COW 复制。
- **网络带宽压力**。读取一个大 key 会瞬间占用大量带宽。
- **主从同步延迟**。大 key 的复制会拖慢从库。

**怎么发现大 Key**：

```bash
daiyinbao@debian13:~$ redis-cli --bigkeys
# Scanning the entire keyspace to find biggest keys as well as
# average sizes per key type. You can use -i 0.1 to sleep 0.1 sec
# per 100 SCAN commands (not usually needed).

-------- summary -------

Sampled 4 keys in the keyspace!
Total key length in bytes is 12 (avg len 3.00)

Biggest string found "s" has 6 bytes

4 strings with 11 bytes (100.00% of keys, avg size 2.75)
0 lists with 0 items (00.00% of keys, avg size 0.00)
0 hashs with 0 fields (00.00% of keys, avg size 0.00)
```

![info keyspace 查看过期键比例](assets/image-2026101622063348.png)


`--bigkeys` 内部用 `SCAN` 遍历，**不会阻塞**，但它统计的是"元素个数"而不是"字节数"。想看字节数用 `--memkeys`：

```bash
daiyinbao@debian13:~$ redis-cli --memkeys
2 strings with 96 bytes (100.00% of keys, avg size 48.00)
```

也可以对单个键用 `memory usage`：

```bash
127.0.0.1:6379> memory usage m:hash
(integer) 596712
```

**怎么治理大 Key**：

- **拆分**。一个几百万字段的 Hash 拆成多个小 Hash，比如按用户 ID 取模分片。
- **压缩**。String 里存大 JSON 时可以考虑压缩后再存。
- **异步删除**。删除大 key 用 `unlink` 而不是 `del`，让实际释放内存在后台进行。

```bash
127.0.0.1:6379> unlink big:key
(integer) 1
```

`del` 是同步删除，会阻塞；`unlink` 只是把键从键空间摘掉，真正的内存释放交给后台线程。

### 2、热 Key

热 Key 指**访问频率特别高的键**。它的危害是：

- **单节点压力过大**。Cluster 模式下热 key 只能落在一个节点上，其他节点帮不上忙。
- **可能打满网络带宽**。
- **缓存击穿时重建压力集中**。

**怎么发现热 Key**：

```bash
127.0.0.1:6379> config set maxmemory-policy allkeys-lfu
OK
daiyinbao@debian13:~$ redis-cli --hotkeys
hot key found with counter: 5	keyname: "hot:40"
hot key found with counter: 5	keyname: "hot:39"
hot key found with counter: 5	keyname: "hot:9"
```

![info memory 查看内存与碎片率](assets/image-2026101622073348.png)


`--hotkeys` **需要 LFU 策略**，因为它依赖 LFU 的访问计数。如果策略不是 LFU，会提示无法统计。

**怎么治理热 Key**：

- **多级缓存**。在应用本地（如 Caffeine）也缓存一份，减少对 Redis 的访问。
- **读写分离**。热 key 的读分摊到多个从库。
- **key 拆分**。把一个热 key 拆成多个副本（如 `hot:1`、`hot:2`），读取时随机选一个，写的时候写多份。
- **Cluster 下加 hash tag 要谨慎**。用了 hash tag 会让相关 key 强制落到同一节点，可能加剧热点。

## 十五、内存碎片与内存使用分析

### 1、内存碎片

Redis 用 jemalloc 管理内存。当大量键被删除后，释放的内存块可能不连续，无法被后续的小对象复用，就产生了**内存碎片**。

衡量指标是 `mem_fragmentation_ratio`：

```bash
127.0.0.1:6379> info memory | grep -E "used_memory:|used_memory_rss:|mem_fragmentation"
used_memory:4353904
used_memory_rss:10526720
mem_fragmentation_ratio:2.44
mem_fragmentation_bytes:6208592
```

![redis-cli --bigkeys 扫描大 Key](assets/image-2026101622083348.png)


`used_memory_rss`（操作系统看到的物理内存）与 `used_memory`（Redis 统计的逻辑内存）的比值就是碎片率。

| 比值 | 含义 |
| --- | --- |
| 接近 1.0 | 理想状态 |
| 1.0 ~ 1.5 | 正常范围 |
| 明显大于 1.5 | 碎片较多，考虑整理 |
| 小于 1 | 说明部分内存被换到了 swap，**性能会急剧下降** |

**碎片率小于 1 是更危险的情况**——它意味着内存不够，操作系统把一部分 Redis 内存换到了磁盘 swap 上。此时 Redis 的响应会变得极慢，必须立刻处理。

**怎么处理碎片**：

- **开启主动碎片整理**：

```bash
127.0.0.1:6379> config get activedefrag
1) "activedefrag"
2) "no"
127.0.0.1:6379> config set activedefrag yes
OK
```

主动整理会消耗 CPU，建议在低峰期开启，并配合 `active-defrag-ignore-bytes`、`active-defrag-threshold-lower` 等参数控制力度。

- **重启实例**。最彻底的办法，但要接受一次故障切换。
- **减少大量小对象的频繁增删**。

### 2、完整的分析路径

`memory doctor` 会给出一个粗略的诊断：

```bash
127.0.0.1:6379> memory doctor
Hi Sam, this instance is empty or is using very little memory, my issues
detector can't be used in these conditions...
```

数据量小的时候它会说"样本不足"，有数据时才会给出具体建议。

更细的分类统计用 `memory stats`：

```bash
127.0.0.1:6379> memory stats
peak.allocated
39430048
total.allocated
4398248
startup.allocated
670856
replication.backlog
0
clients.slaves
0
clients.normal
0
aof.buffer
0
```

它会列出各类开销：`clients.normal`（客户端缓冲区）、`aof.buffer`、`replication.backlog`（复制积压缓冲区）等。**排查"内存去哪了"时，这些分类很有价值**——比如 `clients.normal` 异常大，说明某个客户端堆积了大量未读取的输出。

## 十六、Redis 内存突然增长的排查思路

最后给一套可以照着走的排查流程。

**第一步：确认是"逻辑内存涨了"还是"碎片涨了"**

```bash
127.0.0.1:6379> info memory
used_memory:4353904          # 逻辑内存
used_memory_rss:10526720     # 物理内存
mem_fragmentation_ratio:2.44 # 碎片率
```

- `used_memory` 涨 → 真的有更多数据。
- `used_memory_rss` 涨但 `used_memory` 没怎么涨 → 碎片问题。

**第二步：看是不是客户端缓冲区**

```bash
127.0.0.1:6379> info clients
127.0.0.1:6379> client list
```

重点看客户端的 `omem`（输出缓冲区占用）。如果某个客户端 `omem` 很大，说明它在堆积数据不被消费。**这是内存突增的常见原因之一，尤其是监控脚本或慢消费者。**

**第三步：看是不是复制缓冲区**

```bash
127.0.0.1:6379> info replication | grep backlog
repl_backlog_size:1048576
```

如果主从网络不通或者从库处理慢，积压缓冲区会持续增长。

**第四步：定位具体的 Key**

```bash
daiyinbao@debian13:~$ redis-cli --bigkeys
daiyinbao@debian13:~$ redis-cli --memkeys
```

如果是突然多出大量 key，用 `SCAN` 按前缀统计：

```bash
daiyinbao@debian13:~$ redis-cli --scan --pattern 'order:*' | wc -l
```

**第五步：看过期和淘汰是否生效**

```bash
127.0.0.1:6379> info stats | grep -E "expired_keys|evicted_keys"
127.0.0.1:6379> info keyspace
# Keyspace
db0:keys=94433,expires=94432,avg_ttl=72088,subexpiry=0
```

![redis-cli --hotkeys 扫描热 Key](assets/image-2026101622093348.png)


`info keyspace` 里的 `expires` 是"设置了过期时间的键数量"。如果发现 `expires` 远小于 `keys`，说明**大量键没有设置 TTL**，它们会一直占内存。这是内存只增不减的最常见原因。

**第六步：看是不是 AOF 重写或 fork**

```bash
127.0.0.1:6379> info persistence | grep -E "in_progress|cow_size|fork_perc"
```

AOF 重写期间的缓冲区、fork 的 COW，都会造成临时性的内存上涨。这类增长通常是暂时的，重写完成后会回落。

**总结一下排查顺序**：

```text
1. info memory       → 逻辑内存还是碎片？
2. info clients      → 客户端输出缓冲区？
3. info replication  → 复制积压缓冲区？
4. --bigkeys/--memkeys → 哪个 key 大？
5. info keyspace     → 是不是大量键没设 TTL？
6. info persistence  → 是不是 AOF 重写 / fork 造成？
```

## 小结

这一篇覆盖了 Redis 的"生存问题"：

- **RDB 是快照，AOF 是命令日志**。RDB 恢复快但可能丢数据，AOF 更安全但恢复慢，混合持久化把两者结合。
- **`appendfsync everysec` 是绝大多数场景的答案**，最多丢 1 秒数据。
- **fork 与写时复制会让持久化期间内存上涨**，规划容量时必须留余量。
- **`maxmemory` 默认不限制**，生产必须显式设置；`maxmemory-policy` 决定内存满了淘汰谁。
- **过期删除和内存淘汰是两回事**：前者是 TTL 到期，后者是内存不够。分别看 `expired_keys` 和 `evicted_keys`。
- **大 Key 阻塞主线程，热 Key 打爆单节点**，两者都需要提前发现和治理。
- **内存突增有一套固定的排查路径**：逻辑内存 → 客户端缓冲 → 复制缓冲 → 大 key → TTL 覆盖 → 持久化开销。

下一篇进入缓存设计：Cache-Aside 模式、穿透击穿雪崩的应对，以及分布式锁的正确实现方式。
