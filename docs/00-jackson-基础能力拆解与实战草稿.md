# RuoYi-Vue-Pro 中 Jackson 的基础能力拆解与实战

## 一、这篇文章的目标

这篇文章不只做“代码导读”，还要给你一套可以迁移到自己项目里的 Jackson 治理方法。

换句话说，即使你不看源码，也能拿走以下能力：

- 如何做全局统一的 JSON 规则
- 如何处理 Long 精度和时间格式这两个高频坑
- 如何把输入安全放到反序列化链路
- 如何让 HTTP、MQ、Redis、WebSocket 的 JSON 行为一致

## 二、Jackson 在工程里的正确定位

很多团队把 Jackson 当“工具库”，结果是：

- 每个业务模块都写一套格式规则
- 问题暴露后再加注解打补丁
- 链路一多就出现“同一个对象在不同地方表现不一致”

RuoYi-Vue-Pro 的做法是把 Jackson 定位为“治理组件”：

- 统一策略在框架层下沉
- 业务层只做少量场景化覆盖
- 安全、序列化、反序列化统一到一条可管理的链路

## 三、可复用的实现蓝图

你可以直接照着这 4 步在自己的项目落地。

### Step 1：先定义全局默认规则

建议在自动配置中统一注册 `SimpleModule`，至少包含：

- `Long` 序列化策略
- `LocalDate/LocalTime/LocalDateTime` 序列化与反序列化策略
- 忽略未知字段、忽略空 bean 等基础容错策略

最小化示例：

```java
@Configuration
public class JacksonGlobalConfig {

    @Bean
    public Jackson2ObjectMapperBuilderCustomizer jacksonCustomizer() {
        return builder -> {
            SimpleModule module = new SimpleModule();
            module.addSerializer(Long.class, new SafeLongSerializer());
            module.addSerializer(Long.TYPE, new SafeLongSerializer());
            module.addSerializer(LocalDateTime.class, new EpochMillisLdtSerializer());
            module.addDeserializer(LocalDateTime.class, new EpochMillisLdtDeserializer());
            builder.modules(module);
        };
    }
}
```

### Step 2：解决 Long 精度问题

前端 JS 的安全整数上限是 `9007199254740991`。超过这个值后，数字会出现精度丢失。

推荐策略：

- 小于等于上限：输出 number
- 超过上限：输出 string

最小化示例：

```java
public class SafeLongSerializer extends JsonSerializer<Long> {
    private static final long MAX_SAFE = 9007199254740991L;
    private static final long MIN_SAFE = -9007199254740991L;

    @Override
    public void serialize(Long value, JsonGenerator gen, SerializerProvider serializers) throws IOException {
        if (value == null) {
            gen.writeNull();
            return;
        }
        if (value >= MIN_SAFE && value <= MAX_SAFE) {
            gen.writeNumber(value);
        } else {
            gen.writeString(String.valueOf(value));
        }
    }
}
```

### Step 3：统一时间策略，再做局部覆盖

平台默认建议：

- `LocalDateTime` 走时间戳，减少跨语言解析歧义

业务例外建议：

- 对接第三方 API 时，用 `@JsonFormat`、`@JsonDeserialize` 做局部兼容
- 局部覆盖优先级高于全局策略，避免“全局规则绑死外部协议”

### Step 4：把 XSS 过滤放在反序列化入口

这是本文最值得迁移的点。

常见做法是在 Controller 里过滤字符串，这会导致：

- 容易漏掉新接口
- DTO 嵌套层级深时处理不完整
- 安全逻辑分散，难审计

更稳妥的做法是给 `String` 类型挂反序列化器：

```java
@Bean
public Jackson2ObjectMapperBuilderCustomizer xssJacksonCustomizer(XssCleaner cleaner) {
    return builder -> builder.deserializerByType(String.class, new XssStringDeserializer(cleaner));
}
```

这样所有 JSON 入参会在反序列化阶段统一经过清洗流程，控制点更集中。

## 四、RuoYi-Vue-Pro 的落地亮点

结合项目实现，可以提炼出 5 个实战亮点：

- 使用自动配置统一注册 Jackson 模块，默认行为一致
- 对 Long 做前端安全整数兜底，降低“隐性数据错误”
- 对时间类型做统一策略，并允许按对接场景局部覆盖
- 借助 `JsonUtils` 统一工具调用口，减少多套 JSON 实现
- 在 XSS 场景将安全能力前置到反序列化链路

## 五、自检清单：判断你的 Jackson 治理是否达标

发布前可以用这份清单自查：

- 是否存在多个 `ObjectMapper` 且策略不一致
- Long 大数字是否在前端可能丢精度
- 时间字段是否存在“同字段多格式”
- 安全过滤是否仍在 Controller 手工处理
- HTTP、MQ、Redis、WebSocket 是否采用同一套 JSON 策略

如果有 2 条以上命中，说明你的项目还处于“工具化 Jackson”，没有进入“治理化 Jackson”阶段。

## 六、可直接复用的收尾结论

这一篇可以直接用下面三句话收尾：

- Jackson 在中大型项目里应该是“平台治理能力”，而不只是“序列化库”
- 最稳妥的方案是“全局统一 + 局部覆盖”，而不是“全靠注解补丁”
- 安全与协议约束放在序列化链路，收益远大于放在业务层逐点处理

## 七、下一篇博客建议

推荐下一篇标题：

**《从 @JsonTypeInfo 到 @JsonSubTypes：RuoYi-Vue-Pro 的多态 JSON 设计》**

建议结构：

- 场景切入：为什么配置对象和物模型需要多态
- 机制拆解：`Id.CLASS` 与 `Id.NAME` 的设计取舍
- 风险边界：反序列化安全、白名单、输入来源可信度
- 演进实践：如何设计可升级的多态 JSON 存储

备选主题：

- Jackson + XSS：输入安全如何标准化下沉
- HTTP / MQ / Redis / WebSocket 的 JSON 一致性治理

## 八、关键代码引用

核心配置与工具：

- [YudaoJacksonAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-web/src/main/java/cn/iocoder/yudao/framework/jackson/config/YudaoJacksonAutoConfiguration.java#L27-L50)
- [JsonUtils.java](../yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/util/json/JsonUtils.java#L29-L152)
- [NumberSerializer.java](../yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/util/json/databind/NumberSerializer.java#L19-L36)
- [TimestampLocalDateTimeSerializer.java](../yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/util/json/databind/TimestampLocalDateTimeSerializer.java#L16-L24)
- [TimestampLocalDateTimeDeserializer.java](../yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/util/json/databind/TimestampLocalDateTimeDeserializer.java#L17-L25)

安全链路：

- [YudaoXssAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-web/src/main/java/cn/iocoder/yudao/framework/xss/config/YudaoXssAutoConfiguration.java#L43-L52)
- [XssStringJsonDeserializer.java](../yudao-framework/yudao-spring-boot-starter-web/src/main/java/cn/iocoder/yudao/framework/xss/core/json/XssStringJsonDeserializer.java#L38-L79)

跨链路 JSON 一致性：

- [YudaoRabbitMQAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-mq/src/main/java/cn/iocoder/yudao/framework/mq/rabbitmq/config/YudaoRabbitMQAutoConfiguration.java#L23-L26)
- [YudaoRedisAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-redis/src/main/java/cn/iocoder/yudao/framework/redis/config/YudaoRedisAutoConfiguration.java#L23-L43)
- [JsonWebSocketMessageHandler.java](../yudao-framework/yudao-spring-boot-starter-websocket/src/main/java/cn/iocoder/yudao/framework/websocket/core/handler/JsonWebSocketMessageHandler.java#L56-L77)

注解落地示例：

- [KdNiaoExpressQueryRespDTO.java](../yudao-module-mall/yudao-module-trade-biz/src/main/java/cn/iocoder/yudao/module/trade/framework/delivery/core/client/dto/kdniao/KdNiaoExpressQueryRespDTO.java#L28-L95)
- [SeckillActivityPageReqVO.java](../yudao-module-mall/yudao-module-promotion-biz/src/main/java/cn/iocoder/yudao/module/promotion/controller/admin/seckill/vo/activity/SeckillActivityPageReqVO.java#L31-L34)

## 九、扩展阅读（当前版）

官方文档方向：

- Jackson Databind：`Serializer`、`Deserializer`、`Module`
- Spring Boot：Jackson 自动配置与 `ObjectMapper` 定制
- Spring AMQP：`Jackson2JsonMessageConverter`

可继续深入的问题：

- 时区是否固定，避免依赖 `ZoneId.systemDefault()`
- `@JsonTypeInfo(use = Id.CLASS)` 在外部输入场景的安全收敛
- 是否引入契约测试保证 JSON 输出长期兼容
