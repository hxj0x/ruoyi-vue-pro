# HTTP / MQ / Redis / WebSocket：Jackson 跨链路一致性设计

## 一、为什么要做跨链路一致性

很多线上问题不是“接口错了”，而是“链路不一致”：

- HTTP 返回正常，MQ 消费解析失败
- Redis 回读对象字段缺失
- WebSocket 同字段表现与 REST 不一致

根因通常是每条链路用了不同 JSON 规则。

## 二、统一策略应该包含什么

一套可执行的统一策略至少包含：

- 统一 `ObjectMapper` 的基础模块与时间策略
- 统一 Long 精度处理规则
- 统一异常与未知字段处理策略
- 统一工具层入口，避免各处 new mapper

## 三、RuoYi-Vue-Pro 的实现分层

项目里可以看到清晰分层：

- 平台层统一 Jackson module 与工具入口
- MQ 层使用 Jackson 消息转换器
- Redis 层使用 Jackson JSON 序列化
- WebSocket 层复用同一 JSON 工具进行反序列化

这是一种“配置集中、链路复用”的治理方式。

## 四、落地顺序建议

- 先统一 `ObjectMapper` 与工具层
- 再改 MQ 和 Redis 的序列化器
- 最后梳理 WebSocket 与第三方回调链路

不要并行大改，否则回归成本会快速放大。

## 五、关键代码引用

全局配置与工具：

- [YudaoJacksonAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-web/src/main/java/cn/iocoder/yudao/framework/jackson/config/YudaoJacksonAutoConfiguration.java#L27-L50)
- [JsonUtils.java](../yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/util/json/JsonUtils.java#L49-L199)

MQ 与 Redis：

- [YudaoRabbitMQAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-mq/src/main/java/cn/iocoder/yudao/framework/mq/rabbitmq/config/YudaoRabbitMQAutoConfiguration.java#L23-L26)
- [YudaoRedisAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-redis/src/main/java/cn/iocoder/yudao/framework/redis/config/YudaoRedisAutoConfiguration.java#L23-L43)

WebSocket：

- [JsonWebSocketMessageHandler.java](../yudao-framework/yudao-spring-boot-starter-websocket/src/main/java/cn/iocoder/yudao/framework/websocket/core/handler/JsonWebSocketMessageHandler.java#L56-L77)

## 六、下一篇建议（05）

**《Jackson 改造上线清单：从灰度到回滚的完整操作面》**
