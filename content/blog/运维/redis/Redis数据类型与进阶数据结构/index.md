+++
title = "Redis 数据类型与进阶数据结构"
date = 2026-10-16T22:40:00+08:00
weight = 21
tags = ["Redis", "数据结构", "Bitmap", "HyperLogLog", "GEO", "Stream", "运维"]
summary = "Redis 系列（二）：从 String 到 ZSet 五大常用类型，再到 Bitmap、HyperLogLog、GEO、Stream、Pub/Sub，讲清每种结构的用法、时间复杂度与适用场景。"

+++

上一篇把 Redis 跑起来了。这一篇进到 Redis 最核心的部分：数据类型。

Redis 之所以叫"数据结构服务器"，是因为它的 value 不只有字符串一种。选对数据结构，代码能少写一半；选错数据结构，性能可能差一个数量级。这篇按"五大常用类型 → 进阶结构 → 怎么选"的顺序来讲。

## 一、String：缓存、计数器、简单标记

String 是最基础的类型，value 可以是字符串、数字，也可以是二进制（比如一张小图片）。单键最大 512MB。

### 1、基本命令

```bash
127.0.0.1:6379> set user:1001:name "张三"
OK
127.0.0.1:6379> get user:1001:name
"张三"
127.0.0.1:6379> setex session:abc123 3600 "token-value"
OK
127.0.0.1:6379> ttl session:abc123
(integer) 3600
127.0.0.1:6379> setnx user:1001:name "李四"
(integer) 0
127.0.0.1:6379> setnx user:1002:name "李四"
(integer) 1
```

`set` 后面可以跟一堆选项，组合起来能应付大部分写入场景：

```bash
127.0.0.1:6379> set cache:article:1001 "内容" EX 60 NX
OK
127.0.0.1:6379> ttl cache:article:1001
(integer) 60
```

| 选项 | 含义 |
| --- | --- |
| `EX seconds` / `PX ms` | 设置过期时间 |
| `NX` | 键不存在时才设置（等价于 SETNX） |
| `XX` | 键存在时才设置 |
| `GET` | 返回旧值（Redis 6.2+） |
| `KEEPTTL` | 保留原有的过期时间 |

### 2、计数

`INCR`、`DECR`、`INCRBY`、`DECRBY`、`INCRBYFLOAT` 是原子自增自减，天然适合做计数器：

```bash
127.0.0.1:6379> set blog:article:view:1001 0
OK
127.0.0.1:6379> incr blog:article:view:1001
(integer) 1
127.0.0.1:6379> incrby blog:article:view:1001 9
(integer) 10
127.0.0.1:6379> decrby blog:article:view:1001 3
(integer) 7
127.0.0.1:6379> incrbyfloat price:1001 10.5
"10.5"
```

**这就是"阅读量"最经典的做法**：每次阅读 `INCR` 一下，需要展示时 `GET` 出来，定时任务再批量刷回 MySQL。省掉了对数据库的频繁写。

`INCR` 有一个边界行为值得注意：**它对不存在的键会当作 0 处理**，所以第一次 `incr` 返回 1。但如果这个键存的不是数字，就会直接报错：

```bash
127.0.0.1:6379> set k "hello"
OK
127.0.0.1:6379> incr k
(error) ERR value is not an integer or out of range
```

这类"类型用错"的错误在 Redis 里很常见，后面统一说。

### 3、字符串与字节操作

String 本质是字节序列，所以可以按位置读写：

```bash
127.0.0.1:6379> set msg "hello"
OK
127.0.0.1:6379> append msg " world"
(integer) 11
127.0.0.1:6379> strlen msg
(integer) 11
127.0.0.1:6379> getrange msg 0 4
"hello"
127.0.0.1:6379> getrange msg -5 -1
"world"
127.0.0.1:6379> setrange msg 0 "HELLO"
(integer) 11
127.0.0.1:6379> get msg
"HELLO world"
```

`getrange` 的下标支持负数，`-1` 表示最后一个字节。这套能力是 Bitmap 的基础，后面会看到。

### 4、编码与内存

String 有三种底层编码，可以用 `object encoding` 观察：

```bash
127.0.0.1:6379> set n 12345
OK
127.0.0.1:6379> object encoding n
"int"
127.0.0.1:6379> set s "hello world"
OK
127.0.0.1:6379> object encoding s
"embstr"
127.0.0.1:6379> set long "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
OK
127.0.0.1:6379> object encoding long
"raw"
```

![object encoding 观察 String 编码](assets/image-2026101622016652.png)


| 编码 | 触发条件 | 说明 |
| --- | --- | --- |
| `int` | 值能解析为 long 范围内的整数 | 直接用整数存储，省内存 |
| `embstr` | 字符串长度 ≤ 44 字节 | 键和值的内存一次性分配 |
| `raw` | 字符串长度 > 44 字节 | 需要单独分配 |

这里的 44 字节是 `embstr` 的边界。这个细节在使用上不需要关心（Redis 会自动转换），但它解释了为什么"存数字比存字符串更省内存"。

**String 的典型场景**：缓存对象（JSON 串）、计数器、分布式锁、简单标记（`SET flag:xxx 1`）、限流。

## 二、Hash：对象属性与局部更新

Hash 是一个键里放多个字段，类似 Java 里的 `Map<String, String>`。它解决的是 String 的一个痛点：**如果我只需要改对象里的一个字段，用 String 就得整体读出来、改完再整体写回去。**

### 1、基本命令

```bash
127.0.0.1:6379> hset user:1001 name "tom" age 20 city "hangzhou"
(integer) 3
127.0.0.1:6379> hget user:1001 name
"tom"
127.0.0.1:6379> hgetall user:1001
1) "name"
2) "tom"
3) "age"
4) "20"
5) "city"
6) "hangzhou"
127.0.0.1:6379> hmget user:1001 name age
1) "tom"
2) "20"
127.0.0.1:6379> hlen user:1001
(integer) 3
127.0.0.1:6379> hkeys user:1001
1) "name"
2) "age"
3) "city"
127.0.0.1:6379> hvals user:1001
1) "tom"
2) "20"
3) "hangzhou"
```

![hgetall 查看 Hash 字段](assets/image-2026101622026652.png)


### 2、局部更新

这就是 Hash 最好用的地方——**只改一个字段，不用碰其他字段**：

```bash
127.0.0.1:6379> hincrby user:1001 age 1
(integer) 21
127.0.0.1:6379> hset user:1001 city "beijing"
(integer) 0
127.0.0.1:6379> hdel user:1001 city
(integer) 1
127.0.0.1:6379> hgetall user:1001
1) "name"
2) "tom"
3) "age"
4) "21"
```

`hset` 返回的是"新增了几个字段"，字段已存在时返回 0。`hincrby` 可以对某个字段做原子自增。

### 3、Hash vs String 存对象

用一个用户对象举例，两种存法：

```text
方案一：String 整体存
  key = user:1001
  value = {"name":"tom","age":20,"city":"hangzhou"}
  改年龄：GET → 解析 → 改 → 序列化 → SET（整个对象重写）

方案二：Hash 分字段存
  key = user:1001
  field = name / age / city
  改年龄：HSET user:1001 age 21（只写一个字段）
```

| 对比项 | String | Hash |
| --- | --- | --- |
| 局部更新 | 需要整体读写 | 支持，只改字段 |
| 序列化开销 | 每次都要序列化/反序列化 | 无 |
| 过期粒度 | 整个 key | 整个 key（7.4 起支持字段级 HEXPIRE） |
| 内存 | 少量数据时更省 | 字段多时更省（省了重复的 key） |
| 适合场景 | 小对象、整体读写 | 字段多、频繁局部更新 |

**什么时候用 Hash？** 需要频繁更新对象的部分字段，或者字段数量较多、字段名会重复（用 Hash 能省掉重复的 key 前缀）。

**什么时候用 String？** 对象整体读写的场景，或者需要和 JSON 序列化统一处理（Spring Boot 里很常见）。

Redis 7.4 开始，Hash 支持给单个字段设过期时间：

```bash
127.0.0.1:6379> hset h1 f1 v1 f2 v2
(integer) 2
127.0.0.1:6379> hexpire h1 100 FIELDS 1 f1
1) (integer) 1
127.0.0.1:6379> httl h1 FIELDS 1 f1
1) (integer) 100
127.0.0.1:6379> hpersist h1 FIELDS 1 f1
1) (integer) 1
```

## 三、List：列表、队列的基础用法

List 是**双向链表**（底层实现后面讲），支持从两端插入和弹出。它的定位是"有序、可重复、能在两端高效操作"。

### 1、基本命令

```bash
127.0.0.1:6379> rpush recent:view 1001 1002 1003
(integer) 3
127.0.0.1:6379> lrange recent:view 0 -1
1) "1001"
2) "1002"
3) "1003"
127.0.0.1:6379> lpush recent:view 1000
(integer) 4
127.0.0.1:6379> lrange recent:view 0 -1
1) "1000"
2) "1001"
3) "1002"
4) "1003"
127.0.0.1:6379> llen recent:view
(integer) 4
127.0.0.1:6379> lindex recent:view 0
"1000"
```

`lpush` 从左插、`rpush` 从右插，`lrange 0 -1` 是取出全部。

### 2、当作队列和栈

List 最经典的两种用法：

```bash
# 队列：左边进，右边出（或反过来），先进先出
127.0.0.1:6379> rpush queue:order o1 o2 o3
(integer) 3
127.0.0.1:6379> lpop queue:order
"o1"
127.0.0.1:6379> lpop queue:order
"o2"

# 栈：同一端进出，后进先出
127.0.0.1:6379> lpush stack a b c
(integer) 3
127.0.0.1:6379> lpop stack
"c"
```

配合 `BLPOP`/`BRPOP` 还能做阻塞式消费：

```bash
127.0.0.1:6379> blpop queue:order 5
```

`5` 是超时秒数，表示最多等 5 秒。如果队列为空，它会阻塞到有数据或超时为止。**这是 List 做简单消息队列的关键**——消费者不用轮询，空队列时不消耗 CPU。

### 3、截断与裁剪

```bash
127.0.0.1:6379> rpush q a b c d e
(integer) 5
127.0.0.1:6379> ltrim q 0 2
OK
127.0.0.1:6379> lrange q 0 -1
1) "a"
2) "b"
3) "c"
127.0.0.1:6379> lpos q b
(integer) 1
127.0.0.1:6379> linsert q BEFORE b X
(integer) 4
127.0.0.1:6379> lrange q 0 -1
1) "a"
2) "X"
3) "b"
4) "c"
127.0.0.1:6379> lpop q 2
1) "a"
2) "X"
```

![ltrim 截断 List](assets/image-2026101622036652.png)


`ltrim` 是**只保留指定区间**，做"最近 N 条记录"非常方便。比如只保留最新 100 条浏览记录：

```text
LPUSH recent:view 1004
LTRIM recent:view 0 99
```

这两条命令组合，就是一个固定长度的"最近记录"列表。

### 4、List 做消息队列的边界

用 List 做队列很直观，但要知道它的局限：

- **没有 ACK 机制**。`LPOP` 拿走后如果消费者崩了，消息就丢了。Redis 6.2 的 `BLMOVE` 可以搬到备份队列来缓解，但不如专业 MQ。
- **没有消费组**。多个消费者只是简单地抢同一个队列，不能做"不同业务各读一份"。
- **没有持久化投递语义**。消息被弹出后就没了。

所以 List 适合**轻量的、允许丢的异步任务**。要求可靠性时应该用 Stream 或专业 MQ。

## 四、Set：去重、交集、并集

Set 是**无序、不重复**的集合，最擅长的是去重和集合运算。

### 1、基本命令

```bash
127.0.0.1:6379> sadd tags:post:1 redis cache
(integer) 2
127.0.0.1:6379> sadd tags:post:1 cache mysql
(integer) 1
127.0.0.1:6379> smembers tags:post:1
1) "redis"
2) "cache"
3) "mysql"
127.0.0.1:6379> sismember tags:post:1 redis
(integer) 1
127.0.0.1:6379> sismember tags:post:1 kafka
(integer) 0
127.0.0.1:6379> scard tags:post:1
(integer) 3
127.0.0.1:6379> srem tags:post:1 redis
(integer) 1
```

`sadd` 返回的是**实际新增的数量**，重复添加返回 0——这就是天然的去重：

```bash
127.0.0.1:6379> sadd tags:post:1 cache
(integer) 0
```

### 2、交集、并集、差集

这是 Set 最有价值的部分：

```bash
127.0.0.1:6379> sadd follow:A x y z
(integer) 3
127.0.0.1:6379> sadd follow:B y z w
(integer) 3
127.0.0.1:6379> sinter follow:A follow:B
1) "y"
2) "z"
127.0.0.1:6379> sunion follow:A follow:B
1) "x"
2) "y"
3) "z"
4) "w"
127.0.0.1:6379> sdiff follow:A follow:B
1) "x"
127.0.0.1:6379> sinterstore common follow:A follow:B
(integer) 2
127.0.0.1:6379> smembers common
1) "y"
2) "z"
```

![sinter 求交集](assets/image-2026101622046652.png)


| 命令 | 含义 | 典型场景 |
| --- | --- | --- |
| `SINTER` | 交集 | 共同关注、共同好友 |
| `SUNION` | 并集 | 合并标签 |
| `SDIFF` | 差集 | A 关注但 B 没关注 |
| `SINTERSTORE` | 交集并保存 | 预计算共同关注 |
| `SINTERCARD` | 交集数量（可限量） | 只想知道"有几个共同好友" |

```bash
127.0.0.1:6379> sintercard 2 follow:A follow:B
(integer) 2
127.0.0.1:6379> smismember follow:A x w
1) (integer) 1
2) (integer) 0
```

### 3、随机元素

`SRANDMEMBER` 和 `SPOP` 常用在抽奖、随机推荐：

```bash
127.0.0.1:6379> srandmember follow:A
"y"
127.0.0.1:6379> srandmember follow:A 2
1) "x"
2) "z"
```

区别是：`srandmember` 只读取不删除，`spop` 会把元素移除。

**Set 的典型场景**：标签去重、共同关注、抽奖、黑名单/白名单、文章已读去重。

## 五、ZSet：排行榜、积分排序、时间范围查询

ZSet（有序集合）在 Set 的基础上给每个元素加了一个分数（score），并按分数排序。它是 Redis 里**唯一能高效做范围查询和排序**的结构。

### 1、基本命令

```bash
127.0.0.1:6379> zadd rank 95 tom 88 jerry 76 bob
(integer) 3
127.0.0.1:6379> zrange rank 0 -1 WITHSCORES
1) "bob"
2) "76"
3) "jerry"
4) "88"
5) "tom"
6) "95"
127.0.0.1:6379> zrevrange rank 0 -1 WITHSCORES
1) "tom"
2) "95"
3) "jerry"
4) "88"
5) "bob"
6) "76"
127.0.0.1:6379> zscore rank tom
"95"
127.0.0.1:6379> zrank rank bob
(integer) 0
127.0.0.1:6379> zrevrank rank tom
(integer) 0
```

`zrange` 按分数升序，`zrevrange` 降序。`zrank` 是升序排名，`zrevrank` 是降序排名——**排行榜要用 `zrevrank`，并且它是从 0 开始的**，展示时要加 1。

### 2、排行榜

```bash
127.0.0.1:6379> zrevrange rank 0 1 WITHSCORES
1) "tom"
2) "95"
3) "jerry"
4) "88"
```

取 Top N 就是 `zrevrange rank 0 N-1`，取某人的排名就是 `zrevrank`。分页也很自然：

```text
第 1 页：ZREVRANGE rank 0 9 WITHSCORES
第 2 页：ZREVRANGE rank 10 19 WITHSCORES
```

### 3、积分变动

`ZINCRBY` 是"加分并重排"，用在积分变化、点赞数这类场景：

```bash
127.0.0.1:6379> zincrby rank 10 bob
"86"
127.0.0.1:6379> zrevrange rank 0 -1 WITHSCORES
1) "tom"
2) "95"
3) "jerry"
4) "88"
5) "bob"
6) "86"
```

`ZADD` 还支持带条件的更新，避免并发覆盖：

```bash
127.0.0.1:6379> zadd rank GT 50 bob
(integer) 0
127.0.0.1:6379> zscore rank bob
"86"
127.0.0.1:6379> zadd rank GT 200 bob
(integer) 0
127.0.0.1:6379> zscore rank bob
"200"
```

| 选项 | 含义 |
| --- | --- |
| `NX` | 只在元素不存在时添加 |
| `XX` | 只在元素存在时更新 |
| `GT` | 只在新分数更大时更新 |
| `LT` | 只在新分数更小时更新 |
| `CH` | 返回"变更的元素数"而不是"新增数" |
| `INCR` | 以 `ZINCRBY` 的方式返回新分数 |

`GT`/`LT` 是"最高分记录"的利器。比如记录用户的历史最高分，直接 `ZADD rank GT <score> <user>`，不用担心把高分覆盖成低分。

### 4、时间范围查询

把时间戳当作 score，ZSet 就变成了一个**时间索引**：

```bash
127.0.0.1:6379> zadd timeline 1792160000 "文章A" 1792160300 "文章B" 1792160600 "文章C"
(integer) 3
127.0.0.1:6379> zrangebyscore timeline 1792160200 1792160700 WITHSCORES
1) "文章B"
2) "1792160300"
3) "文章C"
4) "1792160600"
127.0.0.1:6379> zrangebyscore timeline "(1792160300" +inf WITHSCORES
1) "文章C"
2) "1792160600"
```

![zrangebyscore 按时间范围查询](assets/image-2026101622056652.png)


`(` 表示开区间，`+inf`/`-inf` 表示正负无穷。**这套用法是"按时间范围查询"的核心**：查询"最近一天发布的文章""某时间段内的操作记录"，都可以把时间戳放进 score。

还可以用 `LIMIT` 做分页，`ZREMRANGEBYSCORE` 清理过期数据：

```text
ZRANGEBYSCORE timeline -inf +inf LIMIT 0 10
ZREMRANGEBYRANGEBYSCORE timeline -inf <一天前的时间戳>
```

**ZSet 的典型场景**：排行榜、按时间排序的列表、延迟队列（score 存执行时间）、滑动窗口限流。

## 六、常见命令、时间复杂度与边界行为

用得多之后，需要形成一个"哪个命令贵、哪个命令便宜"的直觉。下面是五大类型的核心命令复杂度。

| 类型 | 命令 | 复杂度 | 说明 |
| --- | --- | --- | --- |
| String | `GET`/`SET` | O(1) | |
| String | `APPEND`/`GETRANGE` | O(N) | N 是追加/返回的长度 |
| Hash | `HSET`/`HGET`/`HDEL` | O(1) | |
| Hash | `HGETALL`/`HKEYS`/`HVALS` | O(N) | N 是字段数，**字段多时慎用** |
| List | `LPUSH`/`RPUSH`/`LPOP`/`RPOP` | O(1) | |
| List | `LRANGE` | O(S+N) | 与偏移量和返回数量有关 |
| List | `LINSERT`/`LREM` | O(N) | 需要遍历 |
| Set | `SADD`/`SREM`/`SISMEMBER` | O(1) | |
| Set | `SMEMBERS` | O(N) | 元素多时慎用 |
| Set | `SINTER`/`SUNION`/`SDIFF` | O(N*M) | N、M 是各集合元素数，集合大时开销明显 |
| ZSet | `ZADD`/`ZSCORE` | O(log N) | |
| ZSet | `ZRANGE`/`ZREVRANGE` | O(log N + M) | M 是返回数量 |
| ZSet | `ZRANGEBYSCORE` | O(log N + M) | |

从这张表能总结出两条实践经验：

**第一，带 "ALL" 和 "MEMBERS" 的命令要小心**。`HGETALL`、`SMEMBERS`、`LRANGE key 0 -1` 在数据量大时都是 O(N)，会长时间占用单线程。需要遍历时用 `HSCAN`、`SSCAN`、`ZSCAN`。

**第二，集合运算的成本是相乘的**。`SINTER` 两个几万元素的集合，开销不可忽视。频繁做的话，应该用 `SINTERSTORE` 预计算，或者放到从库/离线算。

### 边界行为

几个容易踩的坑，用"错误示范"来记：

**类型用错会直接报错**：

```bash
127.0.0.1:6379> set s "v"
OK
127.0.0.1:6379> lpush s x
(error) WRONGTYPE Operation against a key holding the wrong kind of value
127.0.0.1:6379> get s
"v"
```

注意 `lpush` 失败后，原来的值不受影响。**这个错误在项目里经常出现，通常是 key 命名冲突导致的**——比如两个业务用了同一个 key。

**空集合会被自动删除**：

```bash
127.0.0.1:6379> rpush l a
(integer) 1
127.0.0.1:6379> lpop l
"a"
127.0.0.1:6379> exists l
(integer) 0
```

List、Set、Hash、ZSet 在元素被删空后，key 会自动消失。所以判断"业务上是否存在"不能只看 `EXISTS`。

**LRANGE 越界不报错**：

```bash
127.0.0.1:6379> lrange l 0 100
(empty array)
```

超出范围的区间会返回空数组，这和其他语言的数组越界不一样。

**浮点分数有精度问题**。ZSet 的 score 是 double，做积分累加时要意识到这一点。精确的金额计算不该依赖 ZSet 的 score。

**Redis 是单线程执行命令**。一条 O(N) 的命令执行期间，其他所有请求都得排队。这是"命令复杂度"在 Redis 里格外重要的原因。

## 七、Redis 进阶数据结构

五大类型能覆盖大部分场景，但有些需求用它们做会很别扭。Redis 为此提供了几个专门的结构。

### 1、Bitmap：签到、在线状态

Bitmap 不是独立的数据类型，而是**在 String 上做位操作**。它把字符串的每一个 bit 当作一个独立的开关，非常适合"每个对象只有两种状态"的场景。

**签到**是最经典的例子。假设用 `sign:1001` 记录用户 1001 这个月的签到情况，第 N 天签到就把第 N 位置 1：

```bash
127.0.0.1:6379> setbit sign:1001 0 1
(integer) 0
127.0.0.1:6379> setbit sign:1001 1 1
(integer) 0
127.0.0.1:6379> setbit sign:1001 2 0
(integer) 0
127.0.0.1:6379> setbit sign:1001 3 1
(integer) 0
```

`setbit key offset value` 返回的是**该位原来的值**，这点常被用来判断"是不是第一次签到"。

读取和统计：

```bash
127.0.0.1:6379> getbit sign:1001 2
(integer) 0
127.0.0.1:6379> bitcount sign:1001
(integer) 3
```

`bitcount` 统计值为 1 的位数，也就是"这个月签到 3 天"。它还能统计字节范围：

```bash
127.0.0.1:6379> bitcount sign:1001 0 0
(integer) 1
```

**在线状态**是另一个典型用途。用用户 ID 做 offset：

```bash
127.0.0.1:6379> setbit online:20261016 1001 1
(integer) 0
127.0.0.1:6379> setbit online:20261016 1002 1
(integer) 0
127.0.0.1:6379> setbit online:20261016 1005 1
(integer) 0
127.0.0.1:6379> getbit online:20261016 1003
(integer) 0
127.0.0.1:6379> bitcount online:20261016
(integer) 3
127.0.0.1:6379> memory usage online:20261016
(integer) 232
```

![scan 游标遍历](assets/image-2026101622066652.png)


**注意内存的算法**：offset 决定的是"位数"，Redis 会按最长的那一位分配。上面的例子里最大 offset 是 1005，也就是 1006 个 bit，约 126 字节，加上对象开销后 `memory usage` 显示 232 字节。**这就是 Bitmap 的关键：内存开销由最大 offset 决定，而不是由"置 1 的个数"决定。**

所以用 Bitmap 有两个前提：

- **offset 要连续、密集**。如果用户 ID 是雪花算法的 19 位数字，直接用 ID 做 offset 会浪费巨量空间，必须先映射成自增的连续编号。
- **状态只有两种**。需要记录"签到时间"这类多值信息就不适合。

Bitmap 还支持整块运算：

```bash
127.0.0.1:6379> bitop AND result b1 b2
127.0.0.1:6379> bitpos sign:1001 1
(integer) 0
127.0.0.1:6379> bitfield sign:1001 GET u7 0
1) (integer) 127
```

`bitop` 支持 `AND`/`OR`/`XOR`/`NOT`，可以做"两天都活跃的用户"。`bitpos` 找第一个置 1 的位。`bitfield` 能把一段连续的位当作整数读取，常用来实现"连续签到天数"（把最近 7 天读成 7 位无符号整数，看是不是全 1）。

**小结**：Bitmap 适合签到、在线状态、活跃统计这类"一人一位"的场景，代价是 offset 必须可控。

### 2、HyperLogLog：近似去重计数

统计"今天有多少个不同的用户访问"，如果用 Set 存用户 ID，100 万个用户大约要几十 MB，而且还得考虑清理。HyperLogLog（HLL）用**固定约 12KB 的内存**就能给出误差在 0.81% 以内的估算值。

```bash
127.0.0.1:6379> pfadd uv:day1 u1 u2 u3 u4
(integer) 1
127.0.0.1:6379> pfcount uv:day1
(integer) 4
127.0.0.1:6379> pfadd uv:day2 u3 u4 u5 u6
(integer) 1
127.0.0.1:6379> pfcount uv:day1 uv:day2
(integer) 6
127.0.0.1:6379> pfmerge uv:total uv:day1 uv:day2
OK
127.0.0.1:6379> pfcount uv:total
(integer) 6
127.0.0.1:6379> type uv:total
string
```

![bitcount 统计签到天数](assets/image-2026101622076652.png)


- `pfadd`：添加元素。
- `pfcount`：估算基数，**可以一次传多个 key，返回合并后的基数**。
- `pfmerge`：把多个 HLL 合并，适合"按天统计再汇总成月/年"。

`type` 返回 `string`，因为 HLL 底层就是特殊的字符串。

内存对比很直观（下面这组数据是在同一实例上实测的）：

| 方案 | 10 万唯一值的内存 | 计数结果 |
| --- | --- | --- |
| Set | 约 5.5 MB | 精确 100000 |
| HyperLogLog | 约 14 KB | 约 99725（标准误差 0.81%） |

```bash
127.0.0.1:6379> scard set:100k
(integer) 100000
127.0.0.1:6379> memory usage set:100k
(integer) 5572976
127.0.0.1:6379> pfcount hll:100k
(integer) 99725
127.0.0.1:6379> memory usage hll:100k
(integer) 14392
```

**能力边界**：

- **只能估数，不能取成员**。没有"列出所有 UV"的能力，因为它根本没存原始数据。
- **有误差**。官方标称标准误差 0.81%，百万级数据偏差通常在千分之几。
- **不能删除单个元素**。`pfadd` 可以加，但没有"去掉一个"。

所以 HLL 只适合 UV 统计、搜索词去重这类"只关心数量、允许误差"的场景。需要精确或需要列出成员，就得用 Set。

### 3、GEO：附近的人与地理位置检索

GEO 也是**基于 ZSet 实现的**，把经纬度编码成一个 52 位的整数作为 score，从而复用 ZSet 的范围查询能力。

```bash
127.0.0.1:6379> geoadd city:china 116.4074 39.9042 beijing
(integer) 1
127.0.0.1:6379> geoadd city:china 121.4737 31.2304 shanghai 113.2644 23.1291 guangzhou
(integer) 2
127.0.0.1:6379> geopos city:china beijing
1) "116.40740185976028442"
2) "39.90420012463194865"
127.0.0.1:6379> geodist city:china beijing shanghai km
"1067.6112"
127.0.0.1:6379> geohash city:china beijing
1) "wx4g0bm6c40"
```

- `geoadd`：添加坐标。**经度在前、纬度在后**，这个顺序经常被写反。
- `geopos`：取回坐标（注意有精度损失）。
- `geodist`：算两个点之间的距离，单位可以是 `m`/`km`/`mi`/`ft`。
- `geohash`：返回 GeoHash 字符串，可以拿去和其他系统对接。

**"附近的人"用 `geosearch`**：

```bash
127.0.0.1:6379> geosearch city:china FROMMEMBER beijing BYRADIUS 1500 km ASC WITHDIST
1) "beijing"
2) "0.0000"
3) "shanghai"
4) "1067.6112"
```

![pfcount 估算 UV](assets/image-2026101622086652.png)


- `FROMMEMBER`：以某个成员为中心；也可以用 `FROMLONLAT <经度> <纬度>` 指定任意坐标。
- `BYRADIUS`：圆形范围；`BYBOX` 则是矩形范围。
- `ASC`/`DESC`：按距离排序。
- `WITHDIST`/`WITHCOORD`/`WITHHASH`：附带返回距离、坐标、GeoHash。

`geosearch` 是 Redis 6.2 引入的，替代了旧的 `GEORADIUS`（后者在新版本里已标记为废弃，虽然还能用）：

```bash
127.0.0.1:6379> georadius city:china 116.4074 39.9042 1500 km WITHDIST
1) 1) "shanghai"
   2) "1067.6113"
2) 1) "beijing"
   2) "0.0002"
```

**能力边界**：

- **GEO 是二维平面上的近似计算**，用的是球面距离公式，精度对"附近几公里"这类场景足够，不适合精密测绘。
- **经纬度范围有限制**：纬度 -85.05112878 ~ 85.05112878，经度 -180 ~ 180。超出会报错。
- **数据量大时 `geosearch` 仍是 O(N)**（对范围内的元素），超大列表要配合分片。

### 4、Stream：消息流与消费组

Stream 是 Redis 5.0 引入的专门消息结构，可以理解为"Redis 内置的 Kafka 简化版"。它解决了 List 做队列的两个硬伤：**没有 ACK、没有消费组**。

**写入和读取**：

```bash
127.0.0.1:6379> xadd orders * orderId 1001 amount 99.5
"1792163710849-0"
127.0.0.1:6379> xadd orders * orderId 1002 amount 199
"1792163710853-0"
127.0.0.1:6379> xlen orders
(integer) 2
127.0.0.1:6379> xrange orders - +
1) 1) "1792163710849-0"
   2) 1) "orderId"
      2) "1001"
      3) "amount"
      4) "99.5"
2) 1) "1792163710853-0"
   2) 1) "orderId"
      2) "1002"
      3) "amount"
      4) "199"
```

- ID 是 `时间戳-序号` 格式，`*` 表示让 Redis 自动生成。
- 每条消息是一个 field-value 列表，类似一个小 Hash。

**消费组**是 Stream 的核心。先创建组：

```bash
127.0.0.1:6379> xgroup create orders g1 0
OK
```

`0` 表示从最早的消息开始消费（也可以用 `$` 表示只消费新消息）。

消费者用 `xreadgroup` 拉取，`>` 表示"还没投递给任何消费者的新消息"：

```bash
127.0.0.1:6379> xreadgroup GROUP g1 consumer1 COUNT 1 STREAMS orders >
1) 1) "orders"
   2) 1) 1) "1792163710849-0"
         2) 1) "orderId"
            2) "1001"
            ...
```

**关键点：消息被投递后并没有删除，而是进入 PEL（Pending Entries List，待确认列表）**。处理完成后要显式 `XACK` 确认：

```bash
127.0.0.1:6379> xack orders g1 1792163710849-0
(integer) 1
```

查看消费组状态和待确认消息：

```bash
127.0.0.1:6379> xinfo groups orders
1) 1) "name"
   2) "g1"
   3) "consumers"
   4) (integer) 1
   5) "pending"
   6) (integer) 1
   ...
127.0.0.1:6379> xpending orders g1
1) (integer) 1
2) "1792163710853-0"
...
```

![geosearch 查询附近城市](assets/image-2026101622096652.png)


**这套机制怎么解决 List 的问题**：

| 问题 | List | Stream |
| --- | --- | --- |
| 消息丢失 | `LPOP` 后消费者崩溃就丢了 | 未 ACK 的消息留在 PEL，可重投 |
| 消费组 | 不支持 | 支持，每个组独立进度 |
| 多消费者分工 | 简单抢占 | 组内按消费者分配 |
| 消息回溯 | 不支持 | `XRANGE` 可以按 ID 重读 |
| 堆积查看 | `LLEN` | `XLEN`、`XPENDING`、`XINFO` |

常用运维命令：

```bash
# 限制长度，防止无限增长
127.0.0.1:6379> xtrim orders MAXLEN 100
# 查看堆积和消费者
127.0.0.1:6379> xinfo stream orders
127.0.0.1:6379> xinfo consumers orders g1
# 认领超时未确认的消息
127.0.0.1:6379> xautoclaim orders g1 consumer2 60000 0
```

**能力边界**：

- **需要自己处理死信和重试**。PEL 里堆积的消息不会自动重投，要靠 `xautoclaim` 或定时任务处理。
- **没有跨节点分片**。单 key 的 Stream 只能在一个节点上，超大规模要自己拆 key。
- 相比专业 MQ，缺少事务消息、延迟消息、死信队列等完整能力。

### 5、Pub/Sub：发布订阅机制

Pub/Sub 是"发出去就完事"的广播模型，发布者和订阅者完全解耦，没有存储、没有确认。

```bash
# 终端 A：订阅频道
127.0.0.1:6379> subscribe news:channel
Reading messages... (press Ctrl-C to quit)
1) "subscribe"
2) "news:channel"
3) (integer) 1

# 终端 B：发布消息
127.0.0.1:6379> publish news:channel "hello-redis"
(integer) 1
```

订阅端立刻收到：

```text
1) "message"
2) "news:channel"
3) "hello-redis"
```

`publish` 返回的是"收到消息的订阅者数量"。还支持按模式订阅：

```bash
127.0.0.1:6379> psubscribe 'news.*'
```

发布 `news.sports` 时，模式订阅者会收到：

```text
1) "pmessage"
2) "news.*"
3) "news.sports"
4) "goal"
```

查看订阅情况：

```bash
127.0.0.1:6379> pubsub channels
127.0.0.1:6379> pubsub numsub news:channel
127.0.0.1:6379> pubsub numpat
```

**Pub/Sub 的三个关键限制**，决定了它的适用范围：

- **不持久化**。没有订阅者时发布的消息直接丢弃，无法回溯。
- **不保证送达**。订阅者断线期间的消息全部丢失，网络抖动也会丢。
- **不保证顺序和确认**。没有 ACK 机制。

所以 Pub/Sub 只适合**实时通知类**场景：配置变更推送、缓存失效广播、在线状态通知、聊天室广播。**不要用它做业务消息队列**——要可靠就该用 Stream 或专业 MQ。

还有个容易踩的坑：**普通订阅模式下的客户端只能执行 `SUBSCRIBE`/`UNSUBSCRIBE`/`PING`/`QUIT`**，不能发其他命令。Redis 6 之后可以用 RESP3 的 `client` 命令解决，但实践中更常见的做法是"订阅用一个独立连接"。

### 6、各结构的内存成本与能力边界

把进阶结构和五大类型放一起，看一张横向对比（内存数据来自同实例实测，10000 个元素）：

| 结构 | 10⁴ 元素内存 | 能否取成员 | 是否精确 | 典型场景 |
| --- | --- | --- | --- | --- |
| String（单个小键） | 约 72 B | — | 精确 | 缓存、计数、锁 |
| List | 约 68 KB | 能 | 精确 | 最近记录、简单队列 |
| Set | 约 517 KB | 能 | 精确 | 去重、集合运算 |
| Hash | 约 597 KB | 能 | 精确 | 对象字段 |
| ZSet | 约 997 KB | 能 | 精确 | 排行榜、时间索引 |
| Bitmap | 由最大 offset 决定 | 能（按下标） | 精确 | 签到、在线状态 |
| HyperLogLog | 固定约 12 KB | **不能** | **有误差** | UV 统计 |
| GEO | 同 ZSet | 能 | 近似（球面距离） | 附近的人 |
| Stream | 由消息数决定 | 能 | 精确 | 消息流、消费组 |
| Pub/Sub | 不存储 | **不能** | 不保证 | 实时广播 |

几个关键结论：

- **Set 和 Hash 内存接近，ZSet 明显更贵**（多了一份跳表和分数）。能用 Set 解决就别用 ZSet。
- **HyperLogLog 是唯一"用精度换内存"的结构**，12KB 换百万级 UV 统计。
- **Bitmap 的成本取决于 offset 的上限**，而不是实际置位的数量。
- **Pub/Sub 完全不存储**，因此没有任何可靠性保证。

### 7、如何根据业务选择数据结构

给一套可落地的判断顺序：

**第一步，先问"数据要不要长期保存"。** 只是实时通知、丢了无所谓 → Pub/Sub。要能追溯、要重放 → Stream。都不用 → 继续往下。

**第二步，问"是精确还是估算"。** 只关心数量、允许误差 → HyperLogLog。必须精确 → 排除 HLL。

**第三步，问"是一对一还是一对多"。** 一个对象一个状态（签到、在线）→ Bitmap。多值集合，要判存在 → Set。要排序或范围查询 → ZSet。

**第四步，问"读写模式"。** 整体读写 → String。频繁局部更新 → Hash。要有序、两头操作 → List。

举几个真实的映射关系：

| 业务需求 | 选择 | 原因 |
| --- | --- | --- |
| 用户签到、月活 | Bitmap | 一人一位，内存极省 |
| 网站 UV、搜索词去重 | HyperLogLog | 只要数量，允许误差 |
| 附近的门店 / 骑手 | GEO | 距离和半径查询 |
| 订单流程消息、异步任务 | Stream | 需要 ACK 和消费组 |
| 配置变更推送 | Pub/Sub | 实时广播，无需保存 |
| 文章阅读量 | String + `INCR` | 高频原子自增 |
| 商品对象局部更新 | Hash | 只改字段 |
| 最近浏览记录 | List + `LTRIM` | 固定长度有序列表 |
| 用户标签去重 | Set | 自动去重 |
| 积分排行榜 | ZSet | 按分数排序 |

**选型的原则是：优先用能满足需求的最简单结构，同时避开它的复杂度陷阱。** 比如明明只需要去重，就不要用 ZSet 白白多花一倍内存。

## 八、SCAN 与 KEYS 的区别

这一节单独讲，因为它们直接关系到线上稳定性。

`KEYS pattern` 会**一次性遍历整个键空间并返回所有匹配的键**：

```bash
127.0.0.1:6379> keys *
1) "k1"
2) "k2"
3) "k3"
```

看起来很方便，但有两个致命问题：

- **时间复杂度 O(N)**，N 是整个数据库的键数量。
- **会阻塞其他命令**。Redis 单线程执行命令，`keys *` 跑的时候其他所有请求都在等。

**在有几百万键的线上实例执行 `keys *`，等于一次自我 DoS。**

`SCAN` 是它的替代方案。它用游标分批返回，每次只遍历一小部分：

```bash
127.0.0.1:6379> scan 0
1) "10"
2) 1) "k:1"
   2) "k:14"
   3) "k:15"
   4) "k:2"
   5) "k:11"
```

![xinfo groups 查看消费组](assets/image-2026101622106652.png)


返回的第一个值是**下一次的游标**，第二个值是这一批的键。当游标回到 `0` 时，表示遍历结束：

```text
游标开始：scan 0
拿到下一批要用的游标
循环调用，直到返回的游标是 0
```

`SCAN` 支持 `MATCH` 和 `COUNT`：

```bash
127.0.0.1:6379> scan 0 match "user:*" count 100
```

- `MATCH`：按模式过滤。
- `COUNT`：**每次扫描的"建议"数量**，不是精确数量，Redis 可能返回更多或更少。

| 对比项 | KEYS | SCAN |
| --- | --- | --- |
| 一次返回 | 全部结果 | 一批结果 |
| 复杂度 | O(N) | 每次 O(1)（均摊） |
| 阻塞 | 会长时间阻塞 | 每次很短暂 |
| 结果是否完整 | 完整快照 | 可能重复，不保证完整 |
| 生产可用 | 不可用 | 可用 |

`SCAN` 有三个必须知道的特性：

- **可能返回重复元素**。调用方要做去重。
- **不保证返回所有元素**。遍历期间如果键有增删，可能出现漏读。这是它的设计取舍：换来的是不阻塞。
- **同一时刻可能有多个客户端在遍历**，游标之间互不影响。

用命令行工具更方便：

```bash
daiyinbao@debian13:~$ redis-cli --scan --pattern 'user:*'
user:1001:name
```

`redis-cli --scan` 内部就是循环调用 `SCAN`，所以它是安全的。

对应地，其他大数据结构也有增量遍历命令：

| 全量命令 | 增量命令 |
| --- | --- |
| `HGETALL` | `HSCAN` |
| `SMEMBERS` | `SSCAN` |
| `ZRANGE` | `ZSCAN` |

**结论很简单：生产环境禁止 `KEYS`，需要遍历就用 `SCAN` 家族。**

## 小结

这一篇把 Redis 的数据结构铺开讲了一遍：

- **五大常用类型**各有明确分工：String 做缓存和计数，Hash 做对象局部更新，List 做有序列表和简单队列，Set 做去重和集合运算，ZSet 做排行榜和时间范围查询。
- **进阶结构**解决特定问题：Bitmap 用位节省内存做签到和在线状态，HyperLogLog 用约 12KB 固定内存做近似 UV 统计，GEO 做地理位置检索，Stream 提供带 ACK 和消费组的消息能力，Pub/Sub 做实时广播。
- **选型的核心是避开各自的边界**：Bitmap 要求 offset 可控，HyperLogLog 只给估算值，Pub/Sub 不保证送达。
- **命令的复杂度决定线上稳定性**：`HGETALL`、`SMEMBERS`、`SINTER` 这类 O(N) 命令要谨慎，生产环境禁止 `KEYS`，改用 `SCAN` 家族。

下一篇转到"数据怎么活下来"：RDB 与 AOF 两种持久化机制、`fork` 与写时复制带来的内存开销，以及 `maxmemory` 和淘汰策略如何决定内存满时删掉谁。
