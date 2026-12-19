+++
title = "Spring Boot 集成 Redis 与进阶专题"
date = 2026-10-16T23:20:00+08:00
weight = 25
tags = ["Redis", "Spring Boot", "Lettuce", "RedisTemplate", "Spring Cache", "Lua", "限流", "消息队列", "运维"]
summary = "Redis 系列（六）：用 Spring Boot 把 Redis 接进项目，覆盖序列化、连接池、Spring Cache、两级缓存，并补充消息队列、限流、Lua 脚本、可靠性、源码与面试专题。"

+++

前五篇把 Redis 从用到原理讲了一遍。这一篇落到 Java 项目：**怎么在 Spring Boot 里把 Redis 接好、用好**。最后再把大纲里的进阶专题——消息队列、限流、Lua 脚本、可靠性和面试题——收个尾。

## 一、Spring Data Redis 与 Lettuce

Spring Boot 通过 **Spring Data Redis** 操作 Redis。它有两种主流的底层客户端：

| 客户端 | 特点 |
| --- | --- |
| **Lettuce** | 基于 Netty，**线程安全**，一个连接可以被多个线程共享，支持异步和响应式 |
| **Jedis** | 直连模型，线程不安全，需要连接池；API 简单直接 |

**Spring Boot 2.x 之后默认使用 Lettuce**。原因就是线程安全——不需要为每个线程维护连接，连接数更少，也更容易做异步。

### 1、引入依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

如果要用连接池，还需要：

```xml
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
</dependency>
```

### 2、基础配置

```yaml
spring:
  data:
    redis:
      host: 127.0.0.1
      port: 6379
      timeout: 2000ms
```

注意路径是 `spring.data.redis`——**Spring Boot 3.x 之后从 `spring.redis` 改成了 `spring.data.redis`**，网上很多老教程还是旧写法。

**Lettuce 的连接模型**值得一提：默认情况下，多个线程**共享同一个连接**，Lettuce 内部用管道和事件循环来复用。这和 Jedis 的"每线程一个连接"完全不同，所以**不要用 Jedis 的思维去配置 Lettuce**。

## 二、RedisTemplate 与序列化配置

`RedisTemplate` 是操作 Redis 的入口，但它有一个必须注意的地方：**默认的序列化器是 JDK 序列化**。

**默认序列化器的问题**：

- **存进去的是二进制**，用 `redis-cli` 看到的是乱码，没法排查。
- **体积大**，JDK 序列化的开销明显高于 JSON。
- **跨语言/跨版本兼容性差**。

所以**实际项目里几乎都要自定义序列化器**。下面是配置代码（这份代码在 Spring Boot 3.4.5 + Redis 8.0.2 上实测通过）：

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);

        ObjectMapper mapper = new ObjectMapper();
        // 注册 Java 8 时间模块，否则 LocalDateTime 会序列化失败
        mapper.registerModule(new JavaTimeModule());
        mapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
        // 开启类型信息，反序列化时才能还原成原来的类型
        mapper.activateDefaultTyping(
                LaissezFaireSubTypeValidator.instance,
                ObjectMapper.DefaultTyping.NON_FINAL);
        GenericJackson2JsonRedisSerializer json =
                new GenericJackson2JsonRedisSerializer(mapper);

        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(json);
        template.setHashValueSerializer(json);
        template.afterPropertiesSet();
        return template;
    }
}
```

这个配置有几个关键点：

**`StringRedisSerializer` 用于 key**。key 是可读字符串，必须用字符串序列化，否则 `redis-cli` 里根本认不出来。

**`GenericJackson2JsonRedisSerializer` 用于 value**。用 JSON 存储，可读、体积小。

**必须注册 `JavaTimeModule`**。这是一个高频坑——**默认的序列化器不认识 `LocalDateTime`**，缓存带时间字段的对象时会直接抛异常：

```text
org.springframework.data.redis.serializer.SerializationException:
Could not write JSON: Java 8 date/time type `java.time.LocalDateTime` not supported by default
```

**`activateDefaultTyping` 的作用**。它在 JSON 里额外写入类型信息，这样反序列化时能还原成原来的类。实测存进去的值是这样：

```json
["com.example.redisdemo.model.Article",{"id":1,"title":"Redis 入门","content":"内容","createTime":[2026,10,16,23,33,18,543594858]}]
```

可以看到数组的第一个元素就是类名。**代价是与其他系统不兼容**——如果数据和别的服务共享，这个类型标记是多余的。这种场景下应该用显式的 `Jackson2JsonRedisSerializer<T>` 指定目标类型，而不是 `GenericJackson2JsonRedisSerializer`。

## 三、StringRedisTemplate 的使用

如果**只存字符串**（这是最常见的场景），直接用 `StringRedisTemplate` 更简单：

```java
@Service
public class ArticleService {

    private final StringRedisTemplate redis;

    public ArticleService(StringRedisTemplate redis) {
        this.redis = redis;
    }

    public void incrView(Long articleId) {
        String key = "blog:article:view:" + articleId;
        redis.opsForValue().increment(key);
    }

    public Long getView(Long articleId) {
        String value = redis.opsForValue().get("blog:article:view:" + articleId);
        return value == null ? 0L : Long.parseLong(value);
    }

    public void cacheArticle(Article article) {
        String key = "cache:article:" + article.getId();
        redis.opsForValue().set(key, article.getTitle(), Duration.ofMinutes(30));
    }
}
```

**`StringRedisTemplate` 已经配置好了 `StringRedisSerializer`**，key 和 value 都是可读字符串，没有乱码问题。实测：

```bash
127.0.0.1:6379> get blog:article:view:1001
"4"
127.0.0.1:6379> object encoding blog:article:view:1001
"embstr"
```

**选择建议**：

- **key 和 value 都是字符串** → `StringRedisTemplate`。
- **要存对象** → 自定义 `RedisTemplate`，并且**优先考虑在业务层手动做 JSON 序列化**，而不是依赖 Redis 的自动类型信息。

**操作各类数据结构的 API**：

```java
// String
redis.opsForValue().set("k", "v");
redis.opsForValue().increment("counter");

// Hash（操作对象的字段）
redis.opsForHash().put("user:1001", "name", "tom");
redis.opsForHash().get("user:1001", "name");

// List
redis.opsForList().leftPush("queue", "task");
redis.opsForList().rightPop("queue");

// Set
redis.opsForSet().add("tags", "redis");
redis.opsForSet().isMember("tags", "redis");

// ZSet
redis.opsForZSet().add("rank", "tom", 95);
redis.opsForZSet().reverseRange("rank", 0, 9);

// 过期
redis.expire("k", Duration.ofMinutes(10));
```

## 四、对象缓存与 JSON 序列化

**缓存对象有两种策略**。

**策略一：用 RedisTemplate 直接存对象**（依赖类型信息）：

```java
redisTemplate.opsForValue().set("cache:article:1", article);
Article cached = (Article) redisTemplate.opsForValue().get("cache:article:1");
```

**策略二：业务层手动序列化**（更可控）：

```java
private final ObjectMapper objectMapper = new ObjectMapper()
        .registerModule(new JavaTimeModule());

public void cacheArticle(Article article) throws JsonProcessingException {
    String json = objectMapper.writeValueAsString(article);
    redis.opsForValue().set("cache:article:" + article.getId(), json, Duration.ofMinutes(30));
}

public Article getArticle(Long id) throws JsonProcessingException {
    String json = redis.opsForValue().get("cache:article:" + id);
    return json == null ? null : objectMapper.readValue(json, Article.class);
}
```

**推荐策略二**，理由是：

- **JSON 内容干净**，没有类型标记，便于排查和跨系统共享。
- **不依赖序列化器的行为**，升级 Spring 版本时不会因为序列化方式变化而出问题。
- **数据结构变更时更容易控制**。比如加了新字段、做了版本迁移。

## 五、连接池、超时与连接管理

**超时的三个层次**，都要配置：

```yaml
spring:
  data:
    redis:
      timeout: 2000ms          # 命令超时
      connect-timeout: 1000ms  # 建立连接超时
      lettuce:
        shutdown-timeout: 200ms  # 关闭时的等待时间
```

**连接池配置**（Lettuce）：

```yaml
spring:
  data:
    redis:
      lettuce:
        pool:
          max-active: 16    # 最大连接数
          max-idle: 8       # 最大空闲连接
          min-idle: 2       # 最小空闲连接
          max-wait: 1000ms  # 获取连接的最大等待时间
```

**几个配置经验的说明**：

- **`max-active` 不是越大越好**。Redis 本身是单线程处理命令，连接太多只会增加上下文切换和内存开销。**几十到一两百通常足够**，具体看 QPS 和单次命令耗时。
- **`max-wait` 必须设置**。不设置的话，连接耗尽时请求会一直阻塞，导致线程池被拖垮。
- **`timeout` 是最后一道防线**。命令超时后要能快速失败，而不是无限等待。
- **Lettuce 默认共享连接**。上面的 `pool` 配置只在"使用了连接池"时才生效，需要 `commons-pool2` 依赖。

**健康检查**：

```yaml
management:
  health:
    redis:
      enabled: true
```

Spring Boot Actuator 会自动对 Redis 做健康检查，连不上时 `health` 接口会返回 `DOWN`。

## 六、Spring Cache 注解与缓存管理器

**Spring Cache 把缓存逻辑抽象成注解**，代码侵入很小。

### 1、开启缓存

```java
@EnableCaching
@SpringBootApplication
public class RedisDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(RedisDemoApplication.class, args);
    }
}
```

### 2、核心注解

```java
@Service
public class ArticleCacheService {

    private int dbQueryCount = 0;

    @Cacheable(value = "article", key = "#id", unless = "#result == null")
    public Article getById(Long id) {
        dbQueryCount++;
        System.out.println("[DB 查询] 第 " + dbQueryCount + " 次访问数据库, id=" + id);
        return new Article(id, "Redis 入门", "内容", LocalDateTime.now());
    }

    @CacheEvict(value = "article", key = "#id")
    public void update(Long id) {
        System.out.println("[DB 更新] 并清除缓存 id=" + id);
    }
}
```

| 注解 | 作用 |
| --- | --- |
| `@Cacheable` | 先查缓存，命中则直接返回；未命中执行方法并写缓存 |
| `@CachePut` | 总是执行方法，并把结果写入缓存 |
| `@CacheEvict` | 删除缓存（`allEntries=true` 清空整个缓存区） |
| `@Caching` | 组合多个缓存操作 |

**`@Cacheable` 的关键属性**：

- `value`/`cacheNames`：缓存区名称。
- `key`：缓存的 key，用 SpEL 表达式，`#id` 表示方法参数。
- `condition`：满足条件才**查缓存**。
- `unless`：满足条件**不写缓存**（常用于排除 null）。

### 3、验证缓存是否生效

运行应用，观察日志：

```text
=== Spring Cache 验证 ===
[DB 查询] 第 1 次访问数据库, id=1
第一次: Redis 入门
第二次（应命中缓存）: Redis 入门
数据库查询次数: 1
```

![Spring Cache 命中效果](assets/image-2026101622014568.png)


**调用两次 `getById(1L)`，数据库只查了一次**——第二次命中了缓存。清除缓存后再查，次数变成 2：

```text
=== 清除缓存 ===
[DB 更新] 并清除缓存 id=1
[DB 查询] 第 2 次访问数据库, id=1
清除后再查，数据库查询次数: 2
```

在 Redis 里也能看到缓存内容：

```bash
127.0.0.1:6379> keys "cache*"
1) "cache:article::1"
127.0.0.1:6379> ttl "cache:article::1"
(integer) 1776
127.0.0.1:6379> get "cache:article::1"
"[\"com.example.redisdemo.model.Article\",{\"id\":1,\"title\":\"Redis 入门\",\"content\":\"内容\",\"createTime\":[2026,10,16,23,33,18,543594858]}]"
```

![缓存 key 与 JSON 值](assets/image-2026101622024568.png)


**注意 key 的格式是 `cache:article::1`——中间有两个冒号**。这是因为 `prefixCacheNameWith("cache:")` 加了前缀，Spring Cache 默认又用 `::` 拼接缓存名和 key。**这个格式要在配置里统一，否则排查时很容易困惑。**

### 4、缓存管理器配置

```yaml
spring:
  cache:
    type: redis
    redis:
      time-to-live: 30m
      cache-null-values: false
      key-prefix: "cache:"
      use-key-prefix: true
```

- `time-to-live`：**默认 TTL，建议必设**，否则缓存永不过期。
- `cache-null-values`：是否缓存 null。设成 `false` 可以避免空值占内存，但会失去防穿透能力。
- `key-prefix`：所有缓存 key 的前缀，便于识别和批量清理。

**自己配置 CacheManager**（想用 JSON 序列化时必须）：

```java
@Configuration
public class CacheConfig {

    private GenericJackson2JsonRedisSerializer jsonSerializer() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.registerModule(new JavaTimeModule());
        mapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
        mapper.activateDefaultTyping(
                LaissezFaireSubTypeValidator.instance,
                ObjectMapper.DefaultTyping.NON_FINAL);
        return new GenericJackson2JsonRedisSerializer(mapper);
    }

    @Bean
    public CacheManager redisCacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(30))
                .prefixCacheNameWith("cache:")
                .serializeKeysWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(new StringRedisSerializer()))
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(jsonSerializer()));
        return RedisCacheManager.builder(factory).cacheDefaults(config).build();
    }
}
```

**这里有个真实踩过的坑**：Spring Cache 默认的 JSON 序列化器**不注册 `JavaTimeModule`**，所以缓存带 `LocalDateTime` 的对象时会直接启动失败：

```text
org.springframework.data.redis.serializer.SerializationException:
Could not write JSON: Java 8 date/time type `java.time.LocalDateTime` not supported by default:
add Module "com.fasterxml.jackson.datatype:jackson-datatype-jsr310" to enable handling
```

**解决办法就是像上面那样自定义序列化器并注册时间模块。** 这个问题在第一次用 Spring Cache 缓存实体时几乎必然会遇到。

## 七、Redis + Caffeine 两级缓存

**两级缓存**在本地加一层 Caffeine，减少对 Redis 的访问。

```java
@Configuration
public class CacheConfig {

    // L1：本地 Caffeine 缓存，容量 1000，写入后 5 分钟过期
    @Bean("caffeineCacheManager")
    public CacheManager caffeineCacheManager() {
        CaffeineCacheManager manager = new CaffeineCacheManager();
        manager.setCaffeine(Caffeine.newBuilder()
                .maximumSize(1000)
                .expireAfterWrite(5, TimeUnit.MINUTES));
        return manager;
    }

    // L2：Redis 缓存，标为 @Primary 作为默认 CacheManager
    @Primary
    @Bean("redisCacheManager")
    public CacheManager redisCacheManager(RedisConnectionFactory factory) {
        // ... 同上
    }
}
```

**为什么 L2 要加 `@Primary`？** 因为容器里出现了两个 `CacheManager` Bean，Spring 不知道该用哪个，会启动失败：

```text
A component required a single bean, but 2 were found:
	- caffeineCacheManager
	- redisCacheManager
```

**这是多级缓存配置时的一个必踩坑**，加 `@Primary` 指定默认的，再用 `@Qualifier` 显式引用另一个。

**两级缓存的访问流程**：

```text
请求 → L1 Caffeine → 命中返回
       ↓ 未命中
      L2 Redis → 命中返回（并回填 L1）
       ↓ 未命中
      MySQL → 回填 L1 和 L2
```

**两级缓存的注意事项**：

- **一致性更难保证**。更新时要同时失效 L1 和 L2，而 L1 分布在多个实例上，需要广播通知。
- **L1 的 TTL 应该比 L2 短**，减少不一致窗口。
- **不是所有数据都适合进 L1**。只有真正的热点数据才值得，否则会挤占本地内存且命中率低。

## 八、缓存 Key 规范与版本管理

**Key 规范**在第一篇讲过，这里补充**版本管理**——这是缓存演进时的重要实践。

**为什么需要版本号**？

当对象结构发生变化时（比如 `Article` 新增了字段、字段类型改了），**旧的缓存数据反序列化会失败**。直接上线会导致大量报错。

**解决方案是在 key 里加版本号**：

```text
v1:article:1001
v2:article:1001
```

结构变更时把版本号从 `v1` 升到 `v2`，旧缓存自然失效（因为 key 变了），不用手动清理。

**实现方式**：

```java
public class CacheKeys {
    // 集中管理版本号和前缀
    private static final String VERSION = "v1";

    public static String article(Long id) {
        return VERSION + ":article:" + id;
    }

    public static String user(Long id) {
        return VERSION + ":user:" + id;
    }
}
```

**用 Spring Cache 时**，可以利用 `cacheNames` 区分版本：

```java
@Cacheable(value = "v2:article", key = "#id")
public Article getById(Long id) { ... }
```

**版本管理的好处**：

- **平滑升级**。新老缓存共存，不用停机清理。
- **快速回滚**。出问题时切回旧版本号即可。
- **明确的生命周期**。旧版本的 key 可以按前缀批量清理。

**其他 Key 规范要点**：

- **集中定义**，不要在各处散落字符串拼接。
- **包含业务标识**，如 `blog:`、`order:`。
- **避免过长**，但也不要过分精简到看不懂。

## 九、单元测试与集成测试建议

**测试策略分三层**。

**第一层：单元测试 Mock 掉 Redis**。用 Mockito 模拟 `RedisTemplate`，只测业务逻辑：

```java
@Test
void testGetView() {
    StringRedisTemplate redis = mock(StringRedisTemplate.class);
    ValueOperations<String, String> ops = mock(ValueOperations.class);
    when(redis.opsForValue()).thenReturn(ops);
    when(ops.get("blog:article:view:1001")).thenReturn("42");

    ArticleService service = new ArticleService(redis);
    assertEquals(42L, service.getView(1001L));
}
```

好处是**快、不依赖环境**，适合放 CI 里高频跑。

**第二层：集成测试用嵌入式或容器化 Redis**。用 Testcontainers 起一个真实的 Redis：

```java
@Testcontainers
@SpringBootTest
class RedisIntegrationTest {

    @Container
    static GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine")
            .withExposedPorts(6379);

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry registry) {
        registry.add("spring.data.redis.host", redis::getHost);
        registry.add("spring.data.redis.port", () -> redis.getMappedPort(6379));
    }
}
```

**注意：测试要用独立的 Redis 实例或独立的数据库编号**，绝不能在开发/生产实例上跑，否则 `FLUSHALL` 之类的操作会造成数据丢失。

**第三层：关键路径的端到端验证**。比如验证"缓存命中"这个行为本身：

```java
@Test
void testCacheHit() {
    ArticleCacheService service = ...;
    service.getById(1L);
    service.getById(1L);
    // 验证数据库只查了一次
    assertEquals(1, service.getDbQueryCount());
}
```

**测试时的几个注意点**：

- **测试之间要清理数据**。用 `@DirtiesContext` 或者手动删除测试用的 key。
- **不要依赖 key 的遍历顺序**。Set、Hash 的返回顺序是不确定的。
- **TTL 相关的测试要控制时间**。不要把测试写成 sleep 几秒。
- **并发测试要谨慎**。Lua 脚本、分布式锁的测试要注意线程数和超时。

## 十、Redis 消息队列：List、Pub/Sub、Stream 的区别

这是大纲里第一个进阶专题。**Redis 有三种做消息队列的方式**，能力和可靠性依次递增。

| 对比项 | List | Pub/Sub | Stream |
| --- | --- | --- | --- |
| 消息模型 | 队列 | 广播 | 消息流 |
| 是否持久化 | 是（在内存中） | **否** | 是 |
| 多消费者 | 抢占（一条只被一个消费者拿走） | 广播（所有订阅者都收到） | **消费组，可分工可广播** |
| ACK 机制 | **无** | 无 | **有** |
| 消息回溯 | 不支持 | 不支持 | **支持**（按 ID 重读） |
| 消费进度 | 无 | 无 | **有**（`XINFO GROUPS`） |
| 典型命令 | `LPUSH`/`BRPOP` | `PUBLISH`/`SUBSCRIBE` | `XADD`/`XREADGROUP`/`XACK` |

### 1、List：最简单，但不安全

```bash
127.0.0.1:6379> rpush mq:tasks task1 task2
(integer) 2
127.0.0.1:6379> blpop mq:tasks 1
1) "mq:tasks"
2) "task1"
```

**问题**：`BLPOP` 一拿走消息，消息就从队列里消失了。如果消费者在处理过程中崩溃，**这条消息就永久丢失**，没有任何重试机制。

**适用**：容忍丢消息的轻量异步任务。

### 2、Pub/Sub：实时广播，不保证送达

```bash
# 订阅端
127.0.0.1:6379> subscribe news:channel
# 发布端
127.0.0.1:6379> publish news:channel "hello"
(integer) 1
```

**问题**：消息不存储，订阅者离线期间的**消息全部丢失**；没有任何确认机制。

**适用**：配置变更通知、缓存失效广播、实时消息推送。

### 3、Stream：有 ACK 和消费组

```bash
127.0.0.1:6379> xadd stream:orders "*" orderId 1001
"1792164470839-0"
127.0.0.1:6379> xadd stream:orders "*" orderId 1002
"1792164470844-0"
127.0.0.1:6379> xadd stream:orders "*" orderId 1003
"1792164470851-0"
```

创建消费组并消费：

```bash
127.0.0.1:6379> xgroup create stream:orders g1 0
OK
127.0.0.1:6379> xreadgroup GROUP g1 c1 COUNT 2 STREAMS stream:orders >
```

查看消费组状态：

```bash
127.0.0.1:6379> xinfo groups stream:orders
1) 1) "name"
   2) "g1"
   3) "consumers"
   4) (integer) 1
   5) "pending"
   6) (integer) 2
   7) "last-delivered-id"
   8) "1792164470844-0"
   9) "entries-read"
  10) (integer) 2
  11) "lag"
  12) (integer) 1
```

![Lua 滑动窗口限流结果](assets/image-2026101622034568.png)


**关键字段解读**：

| 字段 | 含义 |
| --- | --- |
| `pending` | **已投递但未 ACK 的消息数** |
| `last-delivered-id` | 最后投递的消息 ID |
| `entries-read` | 已读数量 |
| `lag` | **还有多少消息没被消费**（积压量） |

**`pending` 就是 Stream 相对于 List 的核心优势**——未被确认的消息会一直留在待确认列表里，可以重投。

## 十一、消费组、ACK、消息积压

### 1、消息积压监控

**`lag` 和 `pending` 是两个关键指标**：

```bash
127.0.0.1:6379> xinfo groups stream:orders | grep -A1 lag
lag
1
```

- **`lag` 持续增长** → 生产速度超过消费速度，需要加消费者或优化处理逻辑。
- **`pending` 持续增长** → 消费者拿了消息但不 ACK，可能是处理失败或者忘了 ACK。

**查看具体的待确认消息**：

```bash
127.0.0.1:6379> xpending stream:orders g1
1) (integer) 2
2) "1792164470839-0"
3) "1792164470844-0"
4) 1) 1) "c1"
      2) "2"
```

返回的信息包括：待确认总数、最小 ID、最大 ID、以及各消费者的待确认数。

**看详细信息**：

```bash
127.0.0.1:6379> xpending stream:orders g1 - + 10
1) 1) "1792164470839-0"
   2) "c1"
   3) (integer) 15
   4) (integer) 1
```

每行的含义是：消息 ID、所属消费者、**空闲时间（毫秒）**、投递次数。

**空闲时间很长说明消费者可能已经挂了**，这是发现"卡住的消费者"的关键线索。

### 2、处理超时消息

如果消费者崩溃，它有未确认的消息，需要用 `XAUTOCLAIM` 转给其他消费者：

```bash
127.0.0.1:6379> xautoclaim stream:orders g1 consumer2 60000 0
```

参数含义：消费组、新消费者、**最小空闲时间（60 秒）**、起始 ID。它会认领那些闲置超过 60 秒的消息。

### 3、限制 Stream 长度

Stream 会一直增长，必须限制长度：

```bash
# 保留最近 1000 条
127.0.0.1:6379> xtrim stream:orders MAXLEN 1000
```

或者在写入时直接指定：

```bash
127.0.0.1:6379> xadd stream:orders MAXLEN ~ 1000 "*" orderId 1004
```

**`~` 表示近似裁剪**，性能更好（不用精确计算）。生产环境通常用近似值。

**也可以用时间裁剪**：

```bash
127.0.0.1:6379> xtrim stream:orders MINID <七天前的时间戳ID>
```

## 十二、Redis 限流与计数

这是第二个进阶专题。

### 1、固定窗口计数

最简单的限流：用一个计数器加过期时间。

```bash
127.0.0.1:6379> set rate:ip:1 0 EX 60 NX
OK
127.0.0.1:6379> incr rate:ip:1
(integer) 1
```

用 Lua 把"计数 + 判限"做成原子操作：

```lua
local c = redis.call('incr', KEYS[1])
if c == 1 then
    redis.call('expire', KEYS[1], ARGV[1])
end
if c > tonumber(ARGV[2]) then
    return 0
else
    return 1
end
```

执行效果（60 秒窗口，上限 3 次）：

```bash
127.0.0.1:6379> eval "..." 1 rate:ip:2 60 3
(integer) 1
127.0.0.1:6379> eval "..." 1 rate:ip:2 60 3
(integer) 1
127.0.0.1:6379> eval "..." 1 rate:ip:2 60 3
(integer) 1
127.0.0.1:6379> eval "..." 1 rate:ip:2 60 3
(integer) 0    ← 第 4 次被限流
```

**固定窗口的缺陷是"临界问题"**：如果限流是"每分钟 3 次"，那么在 12:00:59 请求 3 次（第 1 个窗口）、12:01:00 再请求 3 次（第 2 个窗口），**1 秒内实际通过了 6 次请求**。

### 2、滑动窗口

用 ZSet 把"每次请求的时间戳"记下来，统计**最近 N 秒内**的请求数：

```lua
local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])

-- 移除窗口外的记录
redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
-- 统计窗口内的请求数
local count = redis.call('ZCARD', key)
if count < limit then
    redis.call('ZADD', key, now, ARGV[4])
    redis.call('EXPIRE', key, window)
    return 1
else
    return 0
end
```

```bash
127.0.0.1:6379> eval "..." 1 rate:sliding 1000 60 3
(integer) 1
127.0.0.1:6379> zcard rate:sliding
(integer) 1
```

**滑动窗口的准确度更高，代价是内存**——每个请求都要在 ZSet 里存一条记录。请求量很大时，**内存开销不可忽视**。

### 3、令牌桶

令牌桶允许一定的突发流量：

```lua
local key = KEYS[1]
local rate = tonumber(ARGV[1])      -- 每秒产生的令牌数
local capacity = tonumber(ARGV[2])  -- 桶容量
local now = tonumber(ARGV[3])

local t = redis.call('HMGET', key, 'tokens', 'ts')
local tokens = tonumber(t[1])
local ts = tonumber(t[2])
if not tokens then
    tokens = capacity
    ts = now
end

-- 按经过的时间补充令牌
local delta = math.max(0, now - ts)
tokens = math.min(capacity, tokens + delta * rate)

if tokens < 1 then
    redis.call('HMSET', key, 'tokens', tokens, 'ts', now)
    return 0
end

tokens = tokens - 1
redis.call('HMSET', key, 'tokens', tokens, 'ts', now)
redis.call('EXPIRE', key, math.ceil(capacity / rate) * 2)
return 1
```

实测效果（速率 0.1/s，容量 5）：

```bash
127.0.0.1:6379> eval "..." 1 token:user:1 0.1 5 1000
(integer) 1
127.0.0.1:6379> eval "..." 1 token:user:1 0.1 5 1000
(integer) 1
127.0.0.1:6379> hgetall token:user:1
1) "tokens"
2) "2"      ← 5 个令牌用掉 3 个，剩 2 个
3) "ts"
4) "1000"
```

### 4、三种算法对比

| 算法 | 精度 | 内存 | 突发流量 | 实现复杂度 |
| --- | --- | --- | --- | --- |
| 固定窗口 | 低（有临界问题） | 极低（1 个计数） | 可突增 | 简单 |
| 滑动窗口 | 高 | 高（每请求一条） | 不允许 | 中等 |
| 令牌桶 | 高 | 低（2 个字段） | 允许受控突发 | 中等 |

**选择建议**：精度要求不高就用固定窗口；要求精确且量不大用滑动窗口；需要支持突发流量用令牌桶。

## 十三、Redis Lua 脚本

第三个进阶专题。

### 1、为什么需要 Lua

前面反复出现一个问题：**多条命令之间可能被其他客户端的命令插入**。Lua 脚本提供的能力是：**整个脚本作为一个整体执行，期间不会执行其他命令**。

这带来的三个好处：

- **原子性**：脚本内的所有命令要么都执行，要么都不执行（如果出错则在出错点中断）。
- **减少网络往返**：原本要多次 RTT 的操作，一次脚本就完成。
- **复杂逻辑**：可以在服务端做判断，避免"读-判断-写"的竞态。

### 2、基本用法

**直接执行**：

```bash
127.0.0.1:6379> eval "return redis.call('get', KEYS[1])" 1 stock:1001
```

格式是 `EVAL script numkeys key1 key2 ... arg1 arg2 ...`。

**库存扣减**（原子判断 + 扣减）：

```lua
local stock = tonumber(redis.call('get', KEYS[1]))
if not stock then return -1 end
if stock <= 0 then return 0 end
redis.call('decr', KEYS[1])
return 1
```

实测：

```bash
127.0.0.1:6379> set stock:1001 10
OK
127.0.0.1:6379> eval "..." 1 stock:1001
(integer) 1
127.0.0.1:6379> get stock:1001
"9"
# 库存为 1 时
127.0.0.1:6379> eval "..." 1 stock:1002
(integer) 1
127.0.0.1:6379> eval "..." 1 stock:1002
(integer) 0     ← 已售罄
```

**这个逻辑如果用 `GET` + `DECR` 两条命令，并发下就会超卖。**

### 3、脚本缓存与 EVALSHA

脚本本身可能很长，每次都传输浪费带宽。Redis 会把脚本缓存起来，用 SHA1 值引用：

```bash
127.0.0.1:6379> script load "return redis.call('incr', KEYS[1])"
"024f02195a7e52e1776d26af209f8a79d0470e0f"
127.0.0.1:6379> evalsha 024f02195a7e52e1776d26af209f8a79d0470e0f 1 counter:lua
(integer) 1
127.0.0.1:6379> evalsha 024f02195a7e52e1776d26af209f8a79d0470e0f 1 counter:lua
(integer) 2
```

![EVALSHA 执行脚本](assets/image-2026101622044568.png)


**如果脚本没被缓存过，`EVALSHA` 会返回错误**：

```bash
127.0.0.1:6379> evalsha 0000000000000000000000000000000000000000 1 counter:lua
(error) NOSCRIPT No matching script. Please use EVAL.
```

**客户端应该处理这个错误**：捕获 `NOSCRIPT` 后用 `EVAL` 重试一次。Spring Data Redis 的 `DefaultRedisScript` 会自动处理。

**脚本缓存会随重启丢失**：

```bash
127.0.0.1:6379> info memory | grep -E "script"
used_memory_scripts_eval:0
number_of_cached_scripts:0
```

重启后 `number_of_cached_scripts` 归零，所以**不能假设脚本一定在缓存里**。

`SCRIPT FLUSH` 可以手动清空缓存：

```bash
127.0.0.1:6379> script flush
OK
```

### 4、脚本的执行边界

Lua 脚本有几个必须遵守的约束。

**边界一：必须声明所有 key**。key 要通过 `KEYS` 数组传入，不能硬编码：

```bash
127.0.0.1:6379> eval "return redis.call('get', KEYS[1])" 1 declared:key
```

在 Cluster 下，Redis 会**根据 `KEYS` 里的 key 计算槽位**。如果脚本访问了没在 `KEYS` 里声明的 key，Cluster 会报错。**这是 Cluster 下使用 Lua 的关键约束。**

**边界二：不能修改全局变量**。

```bash
127.0.0.1:6379> eval "myvar = 1 return 1" 0
(error) ERR user_script:1: Attempt to modify a readonly table
```

必须用 `local`：

```bash
127.0.0.1:6379> eval "local x = 1 return x" 0
(integer) 1
```

**边界三：部分命令被禁止**。阻塞命令和事务命令不能在脚本里用：

```bash
127.0.0.1:6379> eval "return redis.call('subscribe', 'ch')" 0
(error) ERR This Redis command is not allowed from script
127.0.0.1:6379> eval "return redis.call('multi')" 0
(error) ERR This Redis command is not allowed from script
```

注意 **`BLPOP` 这类命令在脚本里不会阻塞**，而是立即返回：

```bash
127.0.0.1:6379> eval "return redis.call('blpop', KEYS[1], 0)" 1 empty:list
(nil)     ← 秒回，不会等
```

**边界四：脚本不能太慢**。脚本执行期间**整个实例被阻塞**，前面实测过：一个跑 3 秒的脚本会让其他客户端的请求全部等待。

```text
BUSY Redis is busy running a script. You can only call SCRIPT KILL or SHUTDOWN NOSAVE.
```

**所以脚本必须保持简短，绝不能在里面做循环遍历大数据。**

**边界五：脚本是"执行一次，复制传播"**。Redis 5 之后默认 `redis.replicate_commands()` 开启，会**把脚本产生的写命令传播给从库**。这意味着脚本里的**非确定性写入要小心**——比如用 `RANDOMKEY` 或 `TIME` 得到的值直接写入，主从可能不一致。

实测验证：

```bash
# 先写再取随机值 —— 可以执行
127.0.0.1:6379> eval "redis.call('set', KEYS[1], 'x') return redis.call('time')" 1 luaorder
1) "1792164850"
2) "898190"
```

**Spring Data Redis 里执行 Lua**：

```java
private static final String LUA =
        "local key = KEYS[1] " +
        "local limit = tonumber(ARGV[1]) " +
        "local window = tonumber(ARGV[2]) " +
        "local now = tonumber(ARGV[3]) " +
        "redis.call('ZREMRANGEBYSCORE', key, 0, now - window) " +
        "local count = redis.call('ZCARD', key) " +
        "if count < limit then " +
        "  redis.call('ZADD', key, now, ARGV[4]) " +
        "  redis.call('EXPIRE', key, window) " +
        "  return 1 " +
        "else " +
        "  return 0 " +
        "end";

private final DefaultRedisScript<Long> script =
        new DefaultRedisScript<>(LUA, Long.class);

public boolean allow(String userId, int limit, int windowSeconds) {
    long now = System.currentTimeMillis();
    Long result = redis.execute(
            script,
            Collections.singletonList("rate:limit:" + userId),
            String.valueOf(limit),
            String.valueOf(windowSeconds * 1000L),
            String.valueOf(now),
            now + "-" + UUID.randomUUID());
    return result != null && result == 1L;
}
```

实测输出（窗口 60 秒、上限 5 次）：

```text
=== 滑动窗口限流：窗口 60s，上限 5 次 ===
第 1 次请求: 放行
第 2 次请求: 放行
第 3 次请求: 放行
第 4 次请求: 放行
第 5 次请求: 放行
第 6 次请求: 限流
第 7 次请求: 限流
窗口内记录数: 5
```

![xinfo groups 查看积压](assets/image-2026101622054568.png)


**几个实践要点**：

- **脚本要预加载**。用 `DefaultRedisScript` 会在启动时上传，避免每次 `EVALSHA` 失败重试。
- **key 一定要通过 `KEYS` 传**，尤其在 Cluster 下。
- **脚本要短**。复杂的逻辑放到应用层。
- **给脚本设超时**。`lua-time-limit`（默认 5 秒）之后 Redis 会开始拒绝其他命令，此时可以用 `SCRIPT KILL` 终止（如果脚本还没写入过）或 `SHUTDOWN NOSAVE`。

## 十四、Redis 与消息可靠性

第四个进阶专题。

### 1、消息可能在哪里丢

用 Redis 做消息队列（主要指 List 和 Stream），消息可能在三个环节出问题：

| 环节 | 问题 | 应对 |
| --- | --- | --- |
| 生产端 | 发送失败但以为成功 | 检查返回值、重试 |
| 存储端 | Redis 故障导致数据丢失 | 持久化、主从、集群 |
| 消费端 | 消费失败或消费后崩溃 | ACK 机制、重试、死信 |

### 2、生产端：确认发送成功

**用 List 时**，`LPUSH` 返回队列长度，可以据此确认：

```bash
127.0.0.1:6379> lpush mq:tasks task1
(integer) 1
```

**用 Stream 时**，`XADD` 返回消息 ID，可以确认：

```bash
127.0.0.1:6379> xadd stream:orders "*" orderId 1001
"1792164470839-0"
```

**要点**：**必须检查返回值**，不能发出去就当成功了。如果 Redis 不可用或者内存满（`noeviction` 策略下），写入会失败。

### 3、存储端：持久化与高可用

- **开启 AOF**，保证重启后消息还在。
- **配置主从/Sentinel**，避免单点故障。
- **注意复制的异步性**：主库写了就返回，但从库可能还没同步。如果主库立刻宕机，这条消息就丢了。

### 4、消费端：ACK 与幂等

**这是最关键的环节**。

**用 Stream 时，必须显式 ACK**：

```bash
127.0.0.1:6379> xack stream:orders g1 1792164470839-0
(integer) 1
```

**"先处理业务，后 ACK"**——这样如果处理过程中崩溃，消息还在 PEL 里，可以被重新认领：

```text
1. XREADGROUP 读取消息
2. 执行业务逻辑
3. 业务成功 → XACK
4. 业务失败 → 不 ACK，等待 XAUTOCLAIM 重投
```

**这就引入了"至少一次"语义**——消息可能被处理多次，所以**业务必须幂等**。

### 5、幂等处理

**用 Redis 做去重**：

```bash
127.0.0.1:6379> set idem:msg:1001 1 NX PX 60000
OK
127.0.0.1:6379> set idem:msg:1001 1 NX PX 60000
(nil)     ← 第二次返回 nil，说明已处理
```

**`SET NX` 返回 OK 表示第一次处理，返回 nil 表示重复**。

**在 Spring Boot 里**：

```java
public boolean tryProcess(String messageId) {
    Boolean success = redis.opsForValue()
            .setIfAbsent("idem:msg:" + messageId, "1", Duration.ofMinutes(10));
    return Boolean.TRUE.equals(success);
}
```

**去重的三个要点**：

- **必须有 TTL**，否则去重记录会无限增长。
- **TTL 要覆盖"消息可能被重复投递的最大时间窗口"**。设太短会漏掉重复，设太长会占内存。
- **去重和业务最好在同一事务里**。如果先去重成功、业务失败，消息就永远被"去重"掉了。稳妥的做法是"业务成功后再写入去重标记"，或者用数据库唯一约束兜底。

### 6、重试与死信

**Stream 没有内置的重试和死信机制**，需要自己实现：

```text
消费消息
  |
  ├─ 成功 → XACK
  └─ 失败 → 增加重试计数
             |
             ├─ 未超过上限 → 等待后重试
             └─ 超过上限 → 转入死信 Stream，XACK 原消息
```

**用 `XPENDING` 的投递次数可以判断重试情况**：

```bash
127.0.0.1:6379> xpending stream:orders g1 - + 10
1) 1) "1792164470839-0"
   2) "c1"
   3) (integer) 15      ← 空闲时间
   4) (integer) 1       ← 投递次数
```

**投递次数达到阈值时**，就应该把它移到死信队列并人工介入。

## 十五、Redis 源码分析（关键流程）

第五个进阶专题。这里不逐行分析源码，而是给出**几个关键流程的骨架**，以及自己去读源码的切入点。

### 1、命令执行流程

```text
main()                       启动，初始化配置、事件循环
  |
aeMain()                    进入事件循环
  |
aeProcessEvents()           epoll 等待就绪事件
  |
readQueryFromClient()       读取客户端请求，解析成命令
  |
processCommand()            命令查找、权限检查、内存检查
  |
call()                      真正执行命令
  |
  ├─ 执行命令实现（t_string.c / t_hash.c / ...）
  └─ propagate() 传播给 AOF 和从库
```

**关键文件**：

| 文件 | 内容 |
| --- | --- |
| `server.c` | 主流程、事件循环、命令表 |
| `networking.c` | 客户端连接、协议解析 |
| `t_string.c` / `t_hash.c` / `t_zset.c` | 各类型的命令实现 |
| `dict.c` | 哈希表与渐进式 rehash |
| `t_zset.c` | 跳表实现 |
| `sds.c` | SDS |
| `rdb.c` / `aof.c` | 持久化 |
| `replication.c` | 主从复制 |

### 2、渐进式 rehash 的源码位置

`dict.c` 里的两个核心函数：

- `_dictRehashStep()`：每次操作时迁移一部分。
- `dictRehash()`：实际迁移逻辑。

**`dict` 结构里有两个哈希表** `ht[0]` 和 `ht[1]`，`rehashidx` 记录当前迁移到哪：

```text
typedef struct dict {
    dictEntry **table;      // 哈希表数组
    unsigned long size;
    unsigned long sizemask;
    unsigned long used;
} dictht;

typedef struct dict {
    dictht ht[2];           // 两张表，rehash 时同时用
    long rehashidx;         // -1 表示没有在进行 rehash
} dict;
```

### 3、跳表的源码位置

`t_zset.c` 里的 `zslInsert`、`zslDelete`、`zslGetRank` 是跳表的核心操作。`t_zset.c` 里还定义了 `zset` 结构——**同时包含 `dict` 和 `zskiplist`**：

```text
typedef struct zset {
    dict *dict;           // member → score
    zskiplist *zsl;       // 按 score 排序
} zset;
```

### 4、复制流程的源码位置

`replication.c` 里的关键函数：

- `syncCommand()`：处理 `PSYNC`。
- `replicationFeedSlaves()`：把写命令传播给从库。
- `masterTryPartialResynchronization()`：判断能否部分重同步。

**读源码的建议**：**不要从头读到尾**。选一个具体问题（比如"为什么要维护 `repl_backlog`"），然后带着问题去找相关函数，效率高得多。

## 十六、Redis 面试专题

最后一个专题。把高频问题按主题整理，每个都指向前面讲过的内容。

### 1、缓存问题

**Q：缓存穿透、击穿、雪崩的区别？**

- **穿透**：查不存在的数据，缓存永远不命中。
- **击穿**：单个热点 key 过期，大量请求同时回源。
- **雪崩**：大批 key 同时过期，或缓存整体不可用。

**Q：怎么保证缓存与数据库一致？**
只能做到最终一致。主流方案是"先更新数据库，再删除缓存"，配合 TTL 兜底。要求更高时可以用延迟双删、binlog 订阅。**强一致就无法用缓存。**

**Q：为什么是删除缓存而不是更新缓存？**
避免并发写产生脏数据，也避免写多读少时的无效更新。删除后由下次读取触发重建。

### 2、数据结构

**Q：ZSet 的底层实现？为什么用跳表不用红黑树？**
小数据量用 `listpack`，超过 128 个元素用 `skiplist`。ZSet 同时维护字典和跳表——字典保证 O(1) 查分数，跳表保证有序和范围查询。跳表实现简单，范围查询更自然，插入删除不需要旋转。

**Q：Redis 的数据类型有哪些？**
五大基础类型 String、Hash、List、Set、ZSet；进阶结构 Bitmap、HyperLogLog、GEO、Stream、Pub/Sub。

**Q：`SCAN` 和 `KEYS` 的区别？**
`KEYS` 是 O(N) 且阻塞，生产禁用；`SCAN` 用游标分批遍历，不阻塞，但可能重复、不保证完整。

**Q：Hash 和 String 存对象怎么选？**
需要频繁局部更新、字段较多 → Hash；整体读写、对象较小 → String 存 JSON。

### 3、持久化

**Q：RDB 和 AOF 的区别？**
RDB 是数据快照，文件小、恢复快、可能丢几分钟数据；AOF 是命令日志，文件大、恢复慢、最多丢 1 秒（`everysec`）。

**Q：混合持久化是什么？**
AOF 重写时生成"RDB 快照 + AOF 增量"的文件，兼顾恢复速度和数据完整性。Redis 5.0 之后默认开启。

**Q：fork 期间内存为什么会涨？**
写时复制。子进程和主进程共享内存页，主进程写入时复制该页，产生额外内存开销。`rdb_last_cow_size` 是度量。

### 4、内存与淘汰

**Q：过期删除和内存淘汰的区别？**
过期删除是 TTL 到期（看 `expired_keys`）；内存淘汰是内存超过 `maxmemory`（看 `evicted_keys`）。

**Q：Redis 的过期删除策略？**
惰性删除（访问时检查）+ 定期删除（随机抽查）。前者不浪费 CPU 但可能长期占用内存，后者弥补这一点。

**Q：LRU 和 LFU 的区别？**
LRU 淘汰最久未使用的；LFU 淘汰访问频率最低的。有明显冷热分化时 LFU 更合适。

### 5、分布式锁

**Q：怎么用 Redis 实现分布式锁？**
`SET key value NX PX timeout`。value 必须是唯一标识，释放时用 Lua 校验后再删。

**Q：为什么不先 `SETNX` 再 `EXPIRE`？**
两条命令之间如果崩溃，锁会永久存在。必须用 `SET NX PX` 一条命令完成。

**Q：Redisson 的看门狗是什么？**
后台线程定期给锁续期，防止业务没执行完锁就过期。只在未指定 `leaseTime` 时生效，默认每 10 秒续一次。

**Q：主从切换会有什么锁安全问题？**
复制是异步的，主库写了锁还没同步就故障转移，新主库上锁"丢失"，两个客户端可能同时持锁。应对包括 Redlock（有争议）和 **fencing token**（资源端校验单调递增的编号）。

### 6、集群与高可用

**Q：Redis 怎么实现高可用？**
主从复制 + Sentinel（自动故障转移）；数据量超过单机内存时用 Cluster（分片）。

**Q：一共多少个哈希槽？**
16384 个。`slot = CRC16(key) mod 16384`。

**Q：`MOVED` 和 `ASK` 的区别？**
`MOVED` 表示槽已永久迁移，客户端要更新本地缓存；`ASK` 表示迁移进行中，只对本次请求临时重定向。

**Q：Cluster 下多 key 操作有什么限制？**
所有 key 必须在同一个槽。用 Hash Tag（`{tag}`）可以让相关 key 落到同一槽。

**Q：为什么 Redis 是单线程还这么快？**
纯内存操作、避免了锁和上下文切换、`epoll` 多路复用、高效的数据结构。**注意说清楚"命令执行是单线程"，而 I/O 和持久化可以是多线程的。**

### 7、面试答题建议

- **区分"是什么"和"怎么办"**。先说清原理，再说解决方案。
- **主动说边界**。比如"Redlock 提高了安全性但需要多个独立实例，而且它的正确性有争议"。
- **结合数字**。内存大小、时间复杂度、默认配置值，具体数字能体现深度。
- **承认取舍**。没有银弹，说清方案各自的代价比背结论更可信。

## 小结

这一篇是系列的收尾，覆盖了两块内容。

**Spring Boot 集成**：

- **Lettuce 是默认客户端**，线程安全，多个线程共享连接。
- **`RedisTemplate` 必须自定义序列化器**，默认的 JDK 序列化会产生乱码；`StringRedisTemplate` 适合纯字符串场景。
- **`LocalDateTime` 需要注册 `JavaTimeModule`**，这是 Spring Cache 和 RedisTemplate 都会遇到的坑。
- **Spring Cache 用注解简化缓存逻辑**，`@Cacheable` 查、`@CacheEvict` 删，配置 `CacheManager` 时注意 key 前缀格式。
- **多级缓存引入两个 `CacheManager` 时要加 `@Primary`**，否则启动失败。
- **缓存 key 加版本号**，可以在结构变更时平滑升级。

**进阶专题**：

- **List、Pub/Sub、Stream 三种消息方案**：能力依次递增。Stream 有 ACK、消费组和消费进度，是 Redis 里最可靠的选择。
- **积压看 `lag`，卡住的消费者看 `pending` 的空闲时间**，`XAUTOCLAIM` 用来转移超时消息。
- **限流三算法**：固定窗口最简单但有临界问题，滑动窗口精确但费内存，令牌桶能支持受控突发。
- **Lua 脚本提供原子性**，但必须声明所有 key、保持简短，因为它会阻塞整个实例。
- **消息可靠性靠"至少一次 + 消费端幂等"**，去重标记必须设 TTL。
- **源码从具体问题切入**，不要从头读到尾。
- **面试的重点是讲清原理、边界和取舍**，而不是背结论。

到这里，这个 Redis 系列就告一段落了。从安装配置、数据类型、持久化内存，到缓存设计、分布式锁、底层原理和高可用集群，再到 Spring Boot 落地——希望能帮你把 Redis 从"会用"推进到"敢上生产"。
