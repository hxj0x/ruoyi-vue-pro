# Jackson 改造上线清单：从灰度到回滚

## 一、改造目标

这篇不讲概念，只讲“上线前必须做完什么”，用于你在真实项目执行 Jackson 治理改造。

## 二、改造前清单

- 盘点现有 `ObjectMapper` 来源，标记重复配置点
- 盘点 Long、时间字段在前后端的表现差异
- 盘点 MQ、Redis、WebSocket 的序列化组件
- 识别外部输入入口，标记是否需要 XSS 反序列化治理

## 三、改造中清单

- 全局规则先落地，再做局部注解覆盖
- 多态优先 `Id.NAME`，仅内网可控场景考虑 `Id.CLASS`
- 输入安全统一前置到反序列化链路
- 序列化工具统一入口，禁止业务层自建 mapper

## 四、灰度清单

- 按链路灰度：HTTP -> MQ -> Redis -> WebSocket
- 打开结构化日志，关注反序列化失败与未知类型
- 对核心接口做快照比对，确认字段兼容性
- 预置回滚开关，确保故障可快速降级

## 五、回滚清单

- 保留旧序列化配置的可切换能力
- 保留旧版消费者兼容窗口，避免消息堆积
- 回滚后补充失败样本，形成用例库

## 六、关键代码引用

全局与时间/Long：

- [YudaoJacksonAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-web/src/main/java/cn/iocoder/yudao/framework/jackson/config/YudaoJacksonAutoConfiguration.java#L30-L44)
- [NumberSerializer.java](../yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/util/json/databind/NumberSerializer.java#L29-L35)
- [TimestampLocalDateTimeSerializer.java](../yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/util/json/databind/TimestampLocalDateTimeSerializer.java#L21-L24)

输入安全与多态：

- [YudaoXssAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-web/src/main/java/cn/iocoder/yudao/framework/xss/config/YudaoXssAutoConfiguration.java#L43-L52)
- [ThingModelDataType.java](../yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/controller/admin/thinkmodelfunction/thingModel/dataType/ThingModelDataType.java#L8-L19)

跨链路：

- [YudaoRabbitMQAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-mq/src/main/java/cn/iocoder/yudao/framework/mq/rabbitmq/config/YudaoRabbitMQAutoConfiguration.java#L23-L26)
- [YudaoRedisAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-redis/src/main/java/cn/iocoder/yudao/framework/redis/config/YudaoRedisAutoConfiguration.java#L37-L43)
- [JsonWebSocketMessageHandler.java](../yudao-framework/yudao-spring-boot-starter-websocket/src/main/java/cn/iocoder/yudao/framework/websocket/core/handler/JsonWebSocketMessageHandler.java#L58-L77)

## 七、系列收口建议

到这篇为止，Jackson 系列可形成完整闭环：

- 00：基础治理框架
- 01：多态设计
- 02：XSS 前置治理
- 03：注解组合实战
- 04：跨链路一致性
- 05：改造上线清单
