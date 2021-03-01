实际上DAS不依赖于Spring Boot，本文旨在展示DAS在Spring Boot上最佳实践。

其实核心在于如何把`DasClient`实例配置为Spring。`DasClient`是**线程安全**且**无状态**的java实例，因此很适合配置成Spring的单例bean。

我们参照Sample工程，来看一下怎么把`DasClient`实例配置为Spring bean。
# DasConfiguration.java
```java
@Configuration
public class DasConfiguration {
    @Bean(name = "simpleDas")
    public DasClient getDasClient() throws SQLException {
        return DasClientFactory.getClient("MySqlSimple");
    }
}

```
这是一个定义`DasClient` bean的类。你也可以添加多个`DasClient` bean连接不同的逻辑数据库。

# TestComponent.java
```java
 @Qualifier("simpleDas")
 @Autowired
 DasClient simpleDao;
```
这里是把`DasClient`bean注入到`TestComponent`实例。

我们在`TestComponent`里实现了`InitializingBean`接口，用于展示`DasClient` bean被注入之后跑和*main*方法一样的DAS的操作。

当运行启动`ApplicationSample`的时候，你将看控制台同样可以打出如下信息：
>>>
Tom was inserted.

Tomy was updated.

The record was deleted.
>>>

