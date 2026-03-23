# 从 @JsonTypeInfo 到 @JsonSubTypes：多态 JSON 设计实战

## 一、这篇文章解决什么问题

当一个字段在业务上“可能是多种结构”时，普通 JSON 映射会失效。常见表现是：

- 入参能反序列化，但丢字段
- 出参能序列化，但回读类型错误
- 新增一种子类型后，老数据无法兼容

这篇文章的目标是给你一套可迁移的多态 JSON 设计方法，让你在不依赖具体项目代码的情况下，也能稳定落地。

## 二、先建立心智模型：多态 JSON 到底在解决什么

先看一个抽象场景：

- 设备属性的 `dataType` 可能是 `int / text / enum / struct`
- 支付配置的 `config` 可能是 `wechat / alipay / wallet`
- 文件存储配置的 `clientConfig` 可能是 `s3 / oss / local`

这些对象有两个共同点：

- 共享一组基础字段
- 每个子类型又有自己独有字段

因此，多态 JSON 的本质是：在 JSON 中携带“类型信息”，让反序列化时能定位到正确子类。

## 三、两种主流路线：Id.CLASS 与 Id.NAME

## 1）`Id.CLASS`：快速、直接、改造成本低

思路是把 Java 全限定类名写入 JSON，例如 `@class: com.demo.WechatConfig`。

优点：

- 开发快，几乎零额外映射
- 反序列化精确，调试直观

缺点：

- JSON 与 Java 包路径强耦合，重构包名会影响历史数据
- 外部输入场景安全边界更敏感
- 可读性一般，不适合开放 API 契约

适用场景：

- 内部库、内部数据库字段、单体应用内闭环链路

## 2）`Id.NAME`：契约稳定、可演进、对外友好

思路是定义业务类型名，例如 `type: "wechat"`，再映射到子类。

优点：

- JSON 契约稳定，不受 Java 包名变化影响
- 可读性高，前后端协作成本低
- 更适合跨服务、跨语言、对外 API

缺点：

- 需要维护类型名到子类的映射
- 新增子类需要同步注册

适用场景：

- 面向外部输入、长期演进的数据结构

结论很简单：能用 `Id.NAME` 就优先 `Id.NAME`，`Id.CLASS` 只在“内部可控且追求低成本”时使用。

## 四、可直接复用的最小实现

### 1）定义抽象父类

```java
@Data
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, property = "type", visible = true)
@JsonSubTypes({
        @JsonSubTypes.Type(value = WechatPayConfig.class, name = "wechat"),
        @JsonSubTypes.Type(value = AlipayConfig.class, name = "alipay")
})
public abstract class PayConfig {
    private String type;
}
```

### 2）定义子类

```java
@Data
public class WechatPayConfig extends PayConfig {
    private String appId;
    private String mchId;
}
```

```java
@Data
public class AlipayConfig extends PayConfig {
    private String appId;
    private String privateKey;
}
```

### 3）JSON 示例

```json
{
  "type": "wechat",
  "appId": "wx123",
  "mchId": "1900000109"
}
```

### 4）反序列化示例

```java
PayConfig config = objectMapper.readValue(json, PayConfig.class);
if (config instanceof WechatPayConfig) {
    WechatPayConfig wechat = (WechatPayConfig) config;
}
```

## 五、演进设计：避免“今天能跑，半年爆雷”

多态 JSON 最容易在迭代中出问题，建议提前定好规则。

推荐实践：

- 类型名不可随意改动，一旦发布就视为协议
- 父类保留 `version` 字段，支持未来结构升级
- 子类新增字段时保证向后兼容，避免删除旧字段
- 反序列化时对未知类型走降级策略，而不是直接 500

一个可执行的降级策略：

- 未识别 `type` -> 落到 `UnknownConfig`
- 记录告警日志与原始 JSON
- 在管理端提示“配置类型未支持”

## 六、安全边界：多态最容易忽略的一环

多态反序列化的风险不在“能不能跑”，而在“输入是否可信”。

必须做的安全约束：

- 只允许白名单子类型，不做动态任意类加载
- 对外输入统一校验字段长度、枚举值、嵌套层级
- 配置类不承载执行逻辑，避免“数据对象变执行入口”

如果你的输入来自公网或第三方系统，不建议使用 `Id.CLASS` 暴露内部类信息。

## 七、与业务架构结合：如何落地到服务层

多态对象落地后，建议配合策略模式使用：

- Controller 只接收父类 DTO
- Service 按具体子类分发到对应处理器
- 每个处理器只处理自己负责的子类型

这样可以保持服务层单一职责，避免 `if-else` 不断膨胀。

## 八、自检清单：你的多态 JSON 设计是否可上线

上线前逐条确认：

- 是否明确了类型字段（如 `type`）
- 是否限定了可反序列化的子类型白名单
- 是否具备未知类型降级方案
- 是否为协议演进预留了版本机制
- 是否把业务分发收敛为策略处理器

如果这 5 条里有 2 条没做到，建议先补齐再上生产。

## 九、可复用的结尾

这篇文章可以用下面三句话收尾：

- 多态 JSON 的关键不是注解本身，而是契约稳定性
- `Id.NAME` 优先于 `Id.CLASS`，本质是“可演进优先于省事”
- 真正可靠的设计一定包含演进策略与安全边界

## 十、关键代码引用

多态配置接口（`Id.CLASS`）：

- [FileClientConfig.java](../yudao-module-infra/yudao-module-infra-biz/src/main/java/cn/iocoder/yudao/module/infra/framework/file/core/client/FileClientConfig.java#L11-L15)
- [PayClientConfig.java](../yudao-module-pay/yudao-spring-boot-starter-biz-pay/src/main/java/cn/iocoder/yudao/framework/pay/core/client/PayClientConfig.java#L17-L30)

多态模型（`Id.NAME` + `@JsonSubTypes`）：

- [ThingModelDataType.java](../yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/controller/admin/thinkmodelfunction/thingModel/dataType/ThingModelDataType.java#L8-L24)

解析兼容细节：

- [JsonUtils.java](../yudao-framework/yudao-common/src/main/java/cn/iocoder/yudao/framework/common/util/json/JsonUtils.java#L102-L116)

## 十一、下一篇建议（02）

推荐标题：

**《Jackson + XSS：如何把输入安全前置到反序列化链路》**

可写重点：

- 为什么 Controller 手工过滤会失控
- 如何用 `Jackson2ObjectMapperBuilderCustomizer` 全局挂载
- 白名单 URL、字段级例外、性能与审计策略
