# Jackson + XSS：把输入安全前置到反序列化链路

## 一、为什么要前置

很多项目把 XSS 放在 Controller 或 Service 层“手工过滤”，问题是：

- 新接口容易漏
- 深层嵌套字段容易漏
- 安全策略分散，审计困难

更稳的做法是把过滤挂到 Jackson 反序列化入口，让所有 JSON 字符串在进入业务前统一清洗。

## 二、最小落地方案

核心点只有一个：为 `String.class` 注册反序列化器。

```java
@Bean
public Jackson2ObjectMapperBuilderCustomizer xssJacksonCustomizer(XssCleaner cleaner) {
    return builder -> builder.deserializerByType(String.class, new XssStringDeserializer(cleaner));
}
```

这一步做完后，所有走 Jackson 的请求体字符串都会被处理。

## 三、工程化细节

要真正可上线，至少补齐三件事：

- 白名单：某些 URL 允许富文本，不应强过滤
- 开关：通过配置决定是否启用，方便灰度
- 兜底：非字符串 token、数组、对象 token 的边界处理

## 四、RuoYi-Vue-Pro 的实现思路

项目把这套能力收敛在自动配置中，并提供了路径白名单与开关控制，核心价值是“统一入口 + 条件启用 + 低侵入”。

## 五、上线自检

- 是否只存在一个全局 XSS 反序列化入口
- 是否配置了白名单 URL 并通过评审
- 是否有开关支持灰度与回滚
- 是否记录了异常清洗日志

## 六、关键代码引用

- [YudaoXssAutoConfiguration.java](../yudao-framework/yudao-spring-boot-starter-web/src/main/java/cn/iocoder/yudao/framework/xss/config/YudaoXssAutoConfiguration.java#L43-L60)
- [XssStringJsonDeserializer.java](../yudao-framework/yudao-spring-boot-starter-web/src/main/java/cn/iocoder/yudao/framework/xss/core/json/XssStringJsonDeserializer.java#L38-L79)
- [XssProperties.java](../yudao-framework/yudao-spring-boot-starter-web/src/main/java/cn/iocoder/yudao/framework/xss/config/XssProperties.java)

## 七、下一篇建议（03）

**《Jackson 注解实战：JsonProperty / JsonFormat / JsonSerialize 怎么组合才稳定》**
