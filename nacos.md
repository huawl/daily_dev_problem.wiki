## 1.服务注册与发现nacos-discovery

## 1.1 starter无法正常生效

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>2.0.3.RELEASE</version>
</dependency>
<dependency>
    <groupId>com.alibaba.boot</groupId>
    <artifactId>nacos-discovery-spring-boot-actuator</artifactId>
    <version>0.2.10</version>
</dependency>
```

1.1.1 项目添加以下依赖与配置

```xml
<dependency>
    <groupId>com.alibaba.boot</groupId>
    <artifactId>nacos-discovery-spring-boot-starter</artifactId>
    <version>0.2.10</version>
</dependency>
<dependency>
    <groupId>com.alibaba.boot</groupId>
    <artifactId>nacos-discovery-spring-boot-actuator</artifactId>
    <version>0.2.10</version>
</dependency>
```

   ```properties
management.endpoints.web.exposure.include=*
management.endpoint.health.show-details=always
   ```

1.1.2

访问[127.0.0.1:9091/actuator/conditions](http://127.0.0.1:9091/actuator/conditions) 搜索nacos-discovery-spring-boot-starter配置的NacosDiscoveryAutoConfiguration，查看到如下内容![image-20210923160108924](C:\Users\Luther\AppData\Roaming\Typora\typora-user-images\image-20210923160108924.png)

然后查看到NacosDiscoveryAutoConfiguration的源代码如下指示有globalNacosProperties$discovery这个bean就不自动配置

```java
@ConditionalOnProperty(
    name = {"nacos.discovery.enabled"},
    matchIfMissing = true
)
@ConditionalOnMissingBean(
    name = {"globalNacosProperties$discovery"}
)
@EnableNacosDiscovery
@EnableConfigurationProperties({NacosDiscoveryProperties.class})
@ConditionalOnClass(
    name = {"org.springframework.boot.context.properties.bind.Binder"}
)
public class NacosDiscoveryAutoConfiguration {
    public NacosDiscoveryAutoConfiguration() {
    }

    @Bean
    public NacosDiscoveryAutoRegister discoveryAutoRegister() {
        return new NacosDiscoveryAutoRegister();
    }
}
```

根据以上类分析查看到有个@EnableNacosDiscovery的注解，该注解是导入一个bean定义信息，跟踪查看到导入了如下的ImportBeanDefinitionRegistrar

```java
public class NacosDiscoveryBeanDefinitionRegistrar implements ImportBeanDefinitionRegistrar, EnvironmentAware {
    private Environment environment;

    public NacosDiscoveryBeanDefinitionRegistrar() {
    }

    public void registerBeanDefinitions(AnnotationMetadata importingClassMetadata, BeanDefinitionRegistry registry) {
        AnnotationAttributes attributes = AnnotationAttributes.fromMap(importingClassMetadata.getAnnotationAttributes(EnableNacosDiscovery.class.getName()));
        NacosBeanUtils.registerGlobalNacosProperties(attributes, registry, this.environment, "globalNacosProperties$discovery");
        NacosBeanUtils.registerGlobalNacosProperties(attributes, registry, this.environment, "globalNacosProperties$maintain");
        NacosBeanUtils.registerNacosCommonBeans(registry);
        NacosBeanUtils.registerNacosDiscoveryBeans(registry);
    }

    public void setEnvironment(Environment environment) {
        this.environment = environment;
    }
}
```

到此得出结论@EnableNacosDiscovery的注解会注入globalNacosProperties$discovery的bean定义生成bean导致discovery-starter不会生效，故不能在@SpringBootApplication上加这个注解

### 1.2 nacos 客户端与服务端都使用2.0.x版本后启动报错



********************************

启动报错：server error: such as timeout. Request nacos server failed: 
根据报错位置com.alibaba.boot.nacos.discovery.autoconfigure.NacosDiscoveryAutoRegister#onApplicationEvent
找到调用位置
com.alibaba.nacos.api.naming.NamingService#registerInstance(java.lang.String, java.lang.String, com.alibaba.nacos.api.naming.pojo.Instance)
根据nacos2.0后使用grpc的方式（之前使用http）故追踪到com.alibaba.nacos.client.naming.remote.gprc.NamingGrpcClientProxy#registerService
com.alibaba.nacos.common.remote.client.RpcClient#request(com.alibaba.nacos.api.remote.request.Request, long)
追踪到这里发现是提示如下错误
ErrCode:-401, ErrMsg:Client not connected,current status:STARTING
分析大致是因为无权限访问服务端，根据如下[官方文档](https://nacos.io/zh-cn/docs/2.0.0-compatibility.html)得知2.0默认使用grpc连接服务端，以前的8848用于http,2.0后根据偏移量1000客户端需要使用9848与服务端对接，故打开nacos服务端的9848端口

***************

