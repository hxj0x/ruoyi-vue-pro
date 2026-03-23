# Jackson 注解组合实战：从字段映射到脱敏输出

## 一、为什么注解要“组合使用”

单个注解解决一个点，组合注解解决一条链路。典型链路是：

- 接第三方字段命名不一致
- 时间格式需要协议化
- 输出字段需要脱敏

如果只靠一个注解，后续容易出现格式冲突和维护失控。

## 二、三组高频组合

## 1）`@JsonProperty`：字段映射

用于把第三方字段名映射到内部命名，避免 DTO 字段名被外部协议绑死。

## 2）`@JsonFormat` + `@JsonDeserialize`：时间兼容

当对接方给的是固定日期字符串时，显式声明格式更稳，避免环境时区影响。

## 3）`@JsonSerialize` + 元注解：输出脱敏

把脱敏策略写成注解，再挂统一序列化器，避免每个字段手写工具方法。

## 三、RuoYi-Vue-Pro 的落地点

项目在“第三方物流 DTO”里用 `@JsonProperty` 和 `@JsonFormat` 做协议兼容，在“敏感信息输出”里用自定义注解 + Jackson 序列化器做统一脱敏，属于标准的“协议层 + 安全层”分工。

## 四、实践建议

- 第三方 DTO 单独维护，不复用内部实体
- 时间字段优先确定协议格式，再写注解
- 脱敏要放在序列化层，不放在 Controller 拼装层

## 五、关键代码引用

字段映射与时间格式：

- [KdNiaoExpressQueryRespDTO.java](../yudao-module-mall/yudao-module-trade-biz/src/main/java/cn/iocoder/yudao/module/trade/framework/delivery/core/client/dto/kdniao/KdNiaoExpressQueryRespDTO.java#L28-L95)
- [Kd100ExpressQueryRespDTO.java](../yudao-module-mall/yudao-module-trade-biz/src/main/java/cn/iocoder/yudao/module/trade/framework/delivery/core/client/dto/kd100/Kd100ExpressQueryRespDTO.java#L26-L63)
- [SeckillActivityPageReqVO.java](../yudao-module-mall/yudao-module-promotion-biz/src/main/java/cn/iocoder/yudao/module/promotion/controller/admin/seckill/vo/activity/SeckillActivityPageReqVO.java#L31-L34)

脱敏注解与序列化器：

- [DesensitizeBy.java](../yudao-framework/yudao-spring-boot-starter-web/src/main/java/cn/iocoder/yudao/framework/desensitize/core/base/annotation/DesensitizeBy.java#L19-L31)
- [StringDesensitizeSerializer.java](../yudao-framework/yudao-spring-boot-starter-web/src/main/java/cn/iocoder/yudao/framework/desensitize/core/base/serializer/StringDesensitizeSerializer.java#L41-L77)

## 六、下一篇建议（04）

**《HTTP / MQ / Redis / WebSocket：一套 Jackson 规则如何跨链路保持一致》**
