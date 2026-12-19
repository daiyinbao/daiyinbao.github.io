+++
title = "Redis 基础入门与配置"
date = 2026-10-16T22:30:00+08:00
weight = 20
tags = ["Redis", "缓存", "内存数据库", "运维"]
summary = "Redis 系列（一）：讲清 Redis 的定位、它与 MySQL 的区别，并完成安装、启动、客户端连接与常用配置。"

+++

这个系列想从"会用"一路写到"敢在生产用"。第一篇先解决最基础的问题：Redis 到底是什么、它和 MySQL 是什么关系、怎么装怎么连，以及一个刚装好的 Redis 有哪些配置是必须先看明白的。

## 一、Redis 是什么，为什么需要 Redis

### 1、从一次查询说起

假设有一个文章详情接口，每次请求都要去 MySQL 里查一次文章内容：

```text
客户端请求
    |
    v
应用服务 ---- SELECT * FROM article WHERE id = 1001 ----> MySQL
    |
    v
返回文章内容
```

单机、低并发的时候这套流程没有任何问题。但文章内容本身很少变化，同一个 `id` 可能被成千上万次请求读取，每次都去查一遍数据库，就出现了两个浪费：

- **磁盘 I/O 浪费**：MySQL 的数据最终落在磁盘上，一次查询要经历解析、优化、索引查找、回表，最后还要读磁盘页。
- **计算能力浪费**：数据库连接、SQL 解析、结果集封装，这些开销都花在了重复的数据上。

既然数据没变，能不能把已经查出来的结果**放在内存里**，下次直接从内存拿？这就是缓存，而 Redis 就是最常用的那个内存缓存。

```text
客户端请求
    |
    v
应用服务 ---- GET article:1001 ----> Redis（命中，直接返回）
    |
    |（未命中）
    v
   MySQL ---- 查库后写回 Redis
```

### 2、Redis 的定位

Redis（**RE**mote **DI**ctionary **S**erver）是一个开源的、基于内存的键值数据库。它的名字其实已经说明了定位：一个可以远程访问的内存数据结构服务器。

它的几个关键特征：

- **数据在内存里**：读写都在内存完成，所以非常快，单机轻松达到每秒十万级操作。
- **键值结构，但值很丰富**：value 不只是一个字符串，还可以是 Hash、List、Set、ZSet，甚至 Bitmap、Stream。
- **单线程执行命令**：命令是一条一条顺序执行的，因此单条命令天然具备原子性。
- **可以持久化**：虽然以内存为主，但支持 RDB 和 AOF，重启后能恢复数据。
- **支持高可用和集群**：主从复制、Sentinel、Cluster 都有成熟的方案。

Redis 官方给出的定位是"数据结构服务器（data structures server）"，这个说法很准确：它不只是缓存，更像是把常用的数据结构搬到内存里，让多个进程可以通过网络共享它们。

### 3、为什么需要 Redis

把 Redis 加入系统，通常是为了解决下面几类问题。

**减轻数据库压力**。这是最常见的用途。热点数据读多写少，缓存到 Redis 后，数据库只需要承接少量的冷数据请求和写请求。

**提升响应速度**。内存访问是纳秒到微秒级，磁盘是毫秒级，两者差了几个数量级。对于接口响应时间敏感的场景，去掉一次磁盘查询往往就能把耗时降下来一大截。

**承担数据库不擅长的功能**。比如：

- 计数与限流：`INCR`、`EXPIRE` 组合就能实现接口限流。
- 排行榜：`ZSet` 天然支持按分数排序。
- 分布式锁：`SET key value NX PX` 可以在多台机器之间互斥。
- 会话共享：多个服务实例共享同一份 Session。
- 消息队列：`List`、`Stream`、`Pub/Sub` 都能做简单的消息传递。

**应对突发流量**。缓存或队列可以在流量洪峰时挡在前面，避免请求直接打到数据库。

需要注意的是，引入 Redis 也带来了新的问题：缓存和数据库不一致、缓存穿透击穿雪崩、分布式锁的安全性……这些都会在后面的文章里逐个展开。

## 二、Redis 与 MySQL 的区别

Redis 和 MySQL 经常被放在一起讨论，但它们不是替代关系，而是分工关系。下面从几个维度对比。

| 维度 | Redis | MySQL |
| --- | --- | --- |
| 数据存储位置 | 内存为主 | 磁盘为主 |
| 数据模型 | Key-Value（value 支持多种结构） | 关系表（行、列、外键） |
| 查询方式 | 按 Key 直接访问 | SQL，支持复杂条件、联合查询 |
| 事务 | 命令原子性 / 弱事务（MULTI） | 完整的 ACID 事务 |
| 持久化 | RDB、AOF，属于"可选" | 天然持久化，属于"必选" |
| 单机容量 | 受内存限制（通常几十 GB） | 受磁盘限制（可到 TB、PB） |
| 读写性能 | 十万级 QPS | 千到万级 QPS |
| 索引 | Key 即索引 | B+ 树索引，支持多列 |
| 典型场景 | 缓存、计数、锁、队列 | 业务数据的最终存储 |

从这张表能看出两者的核心差异：**MySQL 负责"存得住、查得动"，Redis 负责"扛得住、响应快"**。

一个常见误区是"既然 Redis 快，那业务数据也放 Redis 不就行了"。问题在于内存贵、容量小，而且 Redis 的持久化机制在极端情况下仍可能丢数据，它没有 MySQL 那样严格的事务保证。所以更合理的分工是：

```text
       写请求
         |
         v
      MySQL  ---------> 业务数据的唯一真相来源
         |
         | 同步/异步
         v
      Redis  ---------> 热点数据的加速层
         ^
         |
       读请求
```

**MySQL 是数据的最终归宿，Redis 是数据的高速缓存。** 记住这句话，后面很多设计取舍都会围绕它展开。

## 三、内存数据库与传统关系型数据库

这一节单独把"内存数据库"这个概念讲清楚，因为它决定了 Redis 的能力边界。

**传统关系型数据库（以 MySQL 为代表）** 把数据持久化在磁盘上，内存里的缓冲池（Buffer Pool）只是加速手段。即使缓冲池全部丢失，数据依然在磁盘上，重启后照样能查到。为了保证这一点，它引入了复杂的机制：redo log、undo log、binlog、两阶段提交、MVCC……这些都是为了在"写磁盘"这个前提下尽量保证一致性和并发性能。

**内存数据库（以 Redis 为代表）** 把数据主体放在内存里。内存的特点是快但易失——进程一退出，内存就没了。所以它必须额外解决两个问题：

- **如何持久化**：Redis 用 RDB 快照和 AOF 日志把内存数据落盘。
- **内存不够怎么办**：Redis 提供了 `maxmemory` 和淘汰策略，内存满了可以按规则删除数据。

由此带来两个直接的后果：

**第一，Redis 的"持久化"和 MySQL 的"持久化"不是一回事。** MySQL 写完就算落盘（在 `innodb_flush_log_at_trx_commit=1` 下），Redis 的 AOF 默认是 `everysec`，最多丢 1 秒的数据；RDB 更是隔一段时间才存一次快照。所以 Redis 更适合放"丢了也能重建"的数据。

**第二，容量必须提前规划。** MySQL 磁盘不够可以加盘，Redis 内存不够只能扩容、分片或淘汰。这也是为什么大公司会把 Redis 拆成很多个实例。

```text
MySQL：磁盘是主体，内存是加速
   [磁盘数据]  <-->  [Buffer Pool]  <-->  查询

Redis：内存是主体，磁盘是备份
   [内存数据]  --(RDB/AOF)-->  [磁盘文件]  --重启加载-->  [内存数据]
```

理解了这一点，就不会指望用 Redis 去做"不可丢失的账本"了。

## 四、Redis 安装、启动与客户端连接

下面以 Debian 13 为例，走一遍完整流程。

### 1、使用 apt 安装

Debian 官方源里已经带了 Redis，直接安装即可：

```bash
daiyinbao@debian13:~$ sudo apt update
daiyinbao@debian13:~$ sudo apt install redis-server -y
```

安装完成后确认版本：

```bash
daiyinbao@debian13:~$ redis-server --version
Redis server v=8.0.2 sha=00000000:0 malloc=jemalloc-5.3.0 bits=64 build=b52b02bf0759f5b4
daiyinbao@debian13:~$ redis-cli --version
redis-cli 8.0.2
```

![redis-server 与 redis-cli 版本](assets/image-2026101622016024.png)

apt 安装会自动注册一个 systemd 服务，名字叫 `redis-server`：

```bash
daiyinbao@debian13:~$ sudo systemctl start redis-server
daiyinbao@debian13:~$ sudo systemctl enable redis-server
daiyinbao@debian13:~$ sudo systemctl status redis-server
```

`enable` 是为了让 Redis 开机自启，`status` 用来确认它已经处于 `active (running)`。

![systemctl status redis-server](assets/image-2026101622026024.png)

### 2、连接与验证

服务起来之后，直接用 `redis-cli` 连接本机：

```bash
daiyinbao@debian13:~$ redis-cli
127.0.0.1:6379> ping
PONG
127.0.0.1:6379> info server
# Server
redis_version:8.0.2
redis_mode:standalone
os:Linux 6.12.73+deb13-amd64 x86_64
arch_bits:64
multiplexing_api:epoll
tcp_port:6379
uptime_in_seconds:42
uptime_in_days:0
```

`PONG` 代表连接正常，`info server` 可以看到版本、运行模式（`standalone` 表示单机模式）、监听端口等信息。

![redis-cli ping 与 info server](assets/image-2026101622036024.png)

### 3、用 Docker 快速起一个

如果不想装到系统里，用 Docker 起一个更干净：

```bash
daiyinbao@debian13:~$ docker run -d --name redis-lab \
    -p 6379:6379 \
    -v redis-data:/data \
    redis:7-alpine \
    redis-server --appendonly yes
```

进入容器里的客户端：

```bash
daiyinbao@debian13:~$ docker exec -it redis-lab redis-cli
127.0.0.1:6379> ping
PONG
```

两种方式选一种即可。**注意不要在一台机器上用同一份数据目录同时启动两个 Redis 实例**，否则 RDB/AOF 文件会互相覆盖。

## 五、redis-cli 常用操作

`redis-cli` 是最常用的工具，先把它本身的常用参数过一遍。

### 1、连接参数

```bash
# 指定主机和端口
daiyinbao@debian13:~$ redis-cli -h 127.0.0.1 -p 6379

# 带密码（生产环境建议用 REDISCLI_AUTH 环境变量，避免密码出现在历史记录里）
daiyinbao@debian13:~$ redis-cli -a yourpassword

# 直接操作 1 号库
daiyinbao@debian13:~$ redis-cli -n 1

# 执行单条命令后立即退出（适合脚本）
daiyinbao@debian13:~$ redis-cli ping
PONG
```

### 2、基础键操作

进入交互模式后，最常见的命令是这几个：

```bash
127.0.0.1:6379> set user:1001:name "张三"
OK
127.0.0.1:6379> get user:1001:name
"张三"
127.0.0.1:6379> exists user:1001:name
(integer) 1
127.0.0.1:6379> type user:1001:name
string
127.0.0.1:6379> append user:1001:name "同学"
(integer) 8
127.0.0.1:6379> strlen user:1001:name
(integer) 8
127.0.0.1:6379> del user:1001:name
(integer) 1
127.0.0.1:6379> exists user:1001:name
(integer) 0
```

几个细节：

- `exists` 返回 1 或 0，表示键是否存在。
- `type` 返回键的数据类型，还没写过的键会返回 `none`。
- `del` 返回实际删除的键数量，删除不存在的键返回 0（不报错）。

### 3、批量操作与库操作

```bash
127.0.0.1:6379> mset k1 v1 k2 v2 k3 v3
OK
127.0.0.1:6379> mget k1 k2 k3
1) "v1"
2) "v2"
3) "v3"
127.0.0.1:6379> dbsize
(integer) 3
127.0.0.1:6379> select 1
OK
127.0.0.1:6379[1]> dbsize
(integer) 0
127.0.0.1:6379[1]> select 0
OK
```

`mset`/`mget` 一次网络往返处理多个键，能明显减少 RTT。数据库默认有 16 个（`databases 16`），`select` 可以切换，但**生产环境更推荐用不同的 key 前缀区分业务，而不是用多库**，因为 Cluster 模式只支持 0 号库。

### 4、查看键与遍历

```bash
127.0.0.1:6379> keys *
1) "k1"
2) "k2"
3) "k3"
127.0.0.1:6379> scan 0
1) "0"
2) "k1"
3) "k2"
4) "k3"
```

**`keys *` 在生产环境是危险命令**。它会遍历整个键空间，且因为 Redis 单线程执行命令，键多的时候会阻塞其他请求。线上应该用 `scan` 游标遍历，或者用 `redis-cli --scan`：

```bash
daiyinbao@debian13:~$ redis-cli --scan --pattern 'user:*'
user:1001:name
```

`scan` 和 `keys` 的区别会在下一篇详细讲。

### 5、几个好用的辅助命令

```bash
# 查看整体信息
daiyinbao@debian13:~$ redis-cli info
daiyinbao@debian13:~$ redis-cli info memory

# 每秒刷新一次统计，类似 top
daiyinbao@debian13:~$ redis-cli --stat

# 连续执行 3 次 ping
daiyinbao@debian13:~$ redis-cli -r 3 ping
PONG
PONG
PONG

# 实时打印服务端收到的命令（排查问题用，慎在生产环境长时间开启）
daiyinbao@debian13:~$ redis-cli monitor

# 扫描并统计大 key
daiyinbao@debian13:~$ redis-cli --bigkeys
```

`--stat` 输出的末尾会带上 `keys`、`mem`、`clients` 等字段，可以快速判断实例当前的负载情况。

## 六、Key 命名规范与过期时间

### 1、命名规范

Redis 没有表结构，所有数据平铺在一个键空间里，所以**命名规范就是 Redis 的"表设计"**。实践中一般遵循这几条：

**用冒号分层**。这是最通用的约定，结构是 `业务:对象:标识`：

```text
user:1001:name          用户基本信息
user:1001:session       用户会话
article:1001:content    文章内容
order:status:1001       订单状态
```

**前缀统一且可枚举**。一个业务用一个固定前缀，方便按前缀统计和清理。比如博客系统统一用 `blog:` 开头。

**避免过长**。键名会占用内存，也会出现在每次请求中。`user:1001:name` 就够了，不需要 `myproject:module:user:1001:basic:name`。

**避免过短和含义不清**。`u1n` 这种节省不了多少内存，但会让排查问题变得痛苦。

**不要用可变数据做键名**。比如把时间戳拼进 key 又不设过期，键会无限增长。

| 推荐 | 不推荐 | 原因 |
| --- | --- | --- |
| `cache:article:1001` | `ARTICLE_1001_CACHE` | 前缀统一，便于按业务清理 |
| `lock:order:1001` | `lock1001` | 一眼能看出用途和对象 |
| `rank:game:202610` | `排行榜202610` | 避免非 ASCII，兼容性更好 |

### 2、过期时间

给缓存设过期时间是**必须的**，否则一旦写错或不再使用，数据会一直占着内存。

```bash
127.0.0.1:6379> setex session:abc123 3600 "token-value"
OK
127.0.0.1:6379> ttl session:abc123
(integer) 3600
```

`setex key seconds value` 是"写入并设置过期时间"的原子操作。更灵活的写法是 `set` 的选项：

```bash
127.0.0.1:6379> set cache:article:1001 "内容" EX 60 NX
OK
127.0.0.1:6379> ttl cache:article:1001
(integer) 60
```

- `EX 60`：60 秒后过期，也可以用 `PX 60000` 表示毫秒。
- `NX`：只有键不存在时才设置成功，常用于"缓存写入不覆盖已有值"。

对已有键单独设置和查看过期：

```bash
127.0.0.1:6379> expire session:abc123 50
(integer) 1
127.0.0.1:6379> ttl session:abc123
(integer) 50
127.0.0.1:6379> persist session:abc123
(integer) 1
127.0.0.1:6379> ttl session:abc123
(integer) -1
```

`ttl` 有三种返回值，需要区分：

| 返回值 | 含义 |
| --- | --- |
| 大于 0 | 剩余过期时间（秒） |
| -1 | 键存在，但没有设置过期时间（永不过期） |
| -2 | 键不存在（可能已过期被删除） |

`persist` 用来移除过期时间，让键变成永久键。**`-1` 和 `-2` 的区分很重要**，很多"为什么键消失了"的排查都是在这里弄错的。

还有一个细节：`expire` 支持 `NX`、`XX`、`GT`、`LT` 选项，分别表示"只在没有过期时间时设置""只在有过期时间时设置""只在新的过期时间更大时设置""只在新的过期时间更小时设置"。

```bash
127.0.0.1:6379> set k v
OK
127.0.0.1:6379> expire k 100 NX
(integer) 1
127.0.0.1:6379> expire k 200 NX
(integer) 0     # 已经有 TTL，NX 不生效
127.0.0.1:6379> expire k 300 GT
(integer) 1     # 300 > 100，可以延长
```

**过期时间是 Redis 内存管理的基础**，下一篇会讲它到底是怎么被删除的。

## 七、Redis 配置文件与常用配置

apt 安装后，配置文件在 `/etc/redis/redis.conf`。这里挑出最需要关注的几项，看一下默认值。

### 1、网络与基础

```text
bind 127.0.0.1 -::1
protected-mode yes
port 6379
timeout 0
tcp-keepalive 300
```

- `bind`：只监听本机回环地址。默认这样配置是为了安全，**如果要让其他机器访问，需要改成 `0.0.0.0` 或者指定内网 IP**。
- `protected-mode yes`：在没设密码又对外开放时，Redis 会拒绝外部连接，避免被直接暴露。这是 Redis 的一个保护机制。
- `port`：默认 6379。
- `timeout 0`：客户端空闲不断开。

**如果要把 Redis 暴露给其他机器，至少要同时做三件事**：设置 `requirepass`、把 `bind` 限制在内网地址、用防火墙限制来源 IP。裸奔的 Redis 是被挖矿脚本扫得最狠的服务之一。

### 2、进程与日志

```text
daemonize yes
pidfile /run/redis/redis-server.pid
logfile /var/log/redis/redis-server.log
databases 16
dir /var/lib/redis
dbfilename dump.rdb
```

- `daemonize yes`：后台运行。用 systemd 管理时，Debian 的服务文件会传 `--daemonize no --supervised systemd`，让 systemd 接管进程。
- `dir`：**持久化文件的工作目录**，RDB 和 AOF 都写到这里。这个目录必须有写权限。
- `dbfilename`：RDB 文件名。

日志是排查问题的第一现场，启动异常、持久化失败、内存告警都会写在这里：

```bash
daiyinbao@debian13:~$ sudo tail -f /var/log/redis/redis-server.log
```

### 3、持久化

```text
save 3600 1 300 100 60 10000
appendonly no
appendfsync everysec
```

- `save`：RDB 触发条件，含义是"3600 秒内有 1 次修改""300 秒内有 100 次修改""60 秒内有 10000 次修改"，满足任意一条就存一次快照。
- `appendonly no`：默认**不开启** AOF。也就是说，**默认配置下 Redis 只靠 RDB 恢复数据**，重启可能丢掉最后几分钟的数据。
- `appendfsync everysec`：如果开启 AOF，每秒刷一次盘。

持久化的细节放在第三篇讲，这里先建立一个印象：默认配置的持久化强度并不高。

### 4、内存与淘汰

```text
maxmemory 0
maxmemory-policy noeviction
maxmemory-samples 5
```

- `maxmemory 0`：**默认不限制内存**。这意味着 Redis 会一直申请内存，直到把机器撑爆或者被系统 OOM Killer 杀掉。生产环境必须显式设置。
- `maxmemory-policy noeviction`：默认策略是"内存满了不淘汰，直接对新写入报错"。对纯缓存场景，通常要改成 `allkeys-lru`。

### 5、查看与修改配置

不在配置文件里翻，也可以直接查：

```bash
127.0.0.1:6379> config get maxmemory
1) "maxmemory"
2) "0"
127.0.0.1:6379> config get maxmemory-policy
1) "maxmemory-policy"
2) "noeviction"
127.0.0.1:6379> config get save
1) "save"
2) "3600 1 300 100 60 10000"
```

运行时修改（重启后失效）：

```bash
127.0.0.1:6379> config set maxmemory 512mb
OK
127.0.0.1:6379> config set maxmemory-policy allkeys-lru
OK
```

如果想让运行时修改持久化到配置文件，可以执行 `config rewrite`（需要服务以配置文件启动，否则会提示 `The server is running without a config file`）。

一条经验：**`config set` 改的参数重启就没了，正式变更要落到配置文件里，用配置管理工具维护**。

## 八、Redis 在 Java 后端项目中的应用场景

回到 Java 项目，Redis 最常出现在下面这些位置。

**缓存**。这是最主要的用途。商品详情、用户信息、配置项这些读多写少的数据，放在 Redis 里，用 `GET`/`SET` 加过期时间管理。Spring Boot 里用 `StringRedisTemplate` 或 `RedisTemplate` 就能操作。

**分布式锁**。多实例部署时，同一个订单不能被两个线程同时处理。用 `SET lock:order:1001 <唯一值> NX PX 30000` 抢占锁，处理完再释放。

**计数器与限流**。文章阅读量、接口调用次数用 `INCR` 累加；接口限流用 `INCR` + `EXPIRE` 或者 `ZSet` 滑动窗口。

**会话共享**。多个服务实例共享登录态，把 Session 放进 Redis，任一实例都能读到。

**排行榜**。`ZSet` 按分数排序，取 Top N、查排名都是 O(log N)。

**消息与异步任务**。轻量的异步任务可以用 `List` 做队列，复杂一点的用 `Stream` 或者专门的 MQ。

**幂等与去重**。用 `SET key NX` 或 `SETNX` 记录已处理过的请求 ID，配合过期时间做去重。

**位图统计**。签到、活跃用户这类"每人每天一位"的场景，用 `Bitmap` 能把内存压到极低。

后面五篇会按照"数据类型 → 持久化内存 → 缓存与锁 → 底层与集群 → Spring Boot 集成"的顺序，把这些场景逐一展开。

## 小结

这一篇把 Redis 的"地基"打了一下：

- Redis 是**基于内存的键值数据结构服务器**，擅长缓存、计数、锁、队列这类场景。
- 它和 MySQL 是**分工关系而不是替代关系**：MySQL 是数据的最终存储，Redis 是热点数据的加速层。
- 内存数据库的本质决定了它的持久化是"尽力而为"，容量必须提前规划。
- 安装、启动、`redis-cli` 连接这三步，以及 Key 命名规范和 `TTL` 的三种返回值，是每天都会用到的基础。
- 配置文件里最该改的两项是 `maxmemory` 和 `maxmemory-policy`，默认值都不适合生产缓存场景。

下一篇进入数据类型：String、Hash、List、Set、ZSet 五大常用结构，以及 Bitmap、HyperLogLog、GEO、Stream 这些进阶结构，重点讲清"什么场景该选哪个"。
