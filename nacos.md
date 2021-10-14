## 1.服务注册与发现nacos-discovery

### 1.1 starter无法正常生效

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



### 1.3 Nacos-Spring服务注册流程

***************************************

通过discovery-starter找到spring.factories发现

```properties
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
  com.alibaba.boot.nacos.discovery.autoconfigure.NacosDiscoveryAutoConfiguration
```

进入NacosDiscoveryAutoConfiguration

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

这里面有两个需要特别核心的点（其他点一眼看过去就知道是啥），一个注解EnableNacosDiscovery，一个NacosDiscoveryAutoRegister；

先说EnableNacosDiscovery注解**@Import({NacosDiscoveryBeanDefinitionRegistrar.class})**
这里导入一个**NacosDiscoveryBeanDefinitionRegistrar**,看看**NacosDiscoveryBeanDefinitionRegistrar**干了啥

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

这里我们发现其实现了**ImportBeanDefinitionRegistrar**也就是相当于让spring在bean定义周期阶段可以执行的类去注册bean的定义信息，具体可看每个register方法，发现主要调用以下两个底层方法

```properties
## 注册全局配置
com.alibaba.nacos.spring.util.NacosBeanUtils#registerSingleton
## 提前注册好后续需要的bean定义信息如一些ApplicationListener，BeanPostProcessor（AnnotationNacosInjectedBeanPostProcessor）
com.alibaba.nacos.spring.util.NacosBeanUtils#registerInfrastructureBeanIfAbsent
```

以上准备工作做好，剩下交给spring容器根据这些bean定义信息初始化好一些bean供后续使用，然后我们再看**NacosDiscoveryAutoRegister**做了什么

```java
public class NacosDiscoveryAutoRegister implements ApplicationListener<WebServerInitializedEvent> {
    @NacosInjected
    private NamingService namingService;
    @Autowired
    private NacosDiscoveryProperties discoveryProperties;
    @Value("${spring.application.name:}")
    private String applicationName;

    public NacosDiscoveryAutoRegister() {
    }

    public void onApplicationEvent(WebServerInitializedEvent event) {
        if (this.discoveryProperties.isAutoRegister()) {
            this.namingService.registerInstance(serviceName, register.getGroupName(), register);
        }
    }
}
```

在这个类我们看见调用服务注册**namingService.registerInstance**的地方实现了ApplicationListener并监听WebServerInitializedEvent这个事件了，那么问题来了**WebServerInitializedEvent**在哪里触发了，这个就涉及到springboot源码,webserver启动成功之后会发布一个**ServletWebServerInitializedEvent**,如下

```java
class WebServerStartStopLifecycle implements SmartLifecycle {

	@Override
	public void start() {
		this.webServer.start();
		this.running = true;
		this.applicationContext
				.publishEvent(new ServletWebServerInitializedEvent(this.webServer, this.applicationContext));
	}
}
```

也就是容器初始化启动后会触发到nacos的注册服务实例，我们再回过头看**NacosDiscoveryAutoRegister**发现其注册实例需要使用到一个**NamingService**的实例，但是它加的注解叫**NacosInjected**，这个不是Autowired怎么就注入成功了呢？这个就使用到前面注册bean定义的时候我们注册过一个叫**AnnotationNacosInjectedBeanPostProcessor**，这个类其实是一个**InstantiationAwareBeanPostProcessor**(属于**BeanPostProcessor**)也就是它在bean的生命周期会使用，填充属性的时候就可以自定义注解注入了,看看调用链路

```properties
org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory#populateBean
org.springframework.beans.factory.config.InstantiationAwareBeanPostProcessor#postProcessPropertyValues
com.alibaba.spring.beans.factory.annotation.AnnotationInjectedBeanPostProcessor#postProcessPropertyValues
org.springframework.beans.factory.annotation.InjectionMetadata#inject
com.alibaba.spring.beans.factory.annotation.AnnotationInjectedBeanPostProcessor.AnnotatedFieldElement#inject
com.alibaba.spring.beans.factory.annotation.AnnotationInjectedBeanPostProcessor#getInjectedObject
com.alibaba.nacos.spring.beans.factory.annotation.AnnotationNacosInjectedBeanPostProcessor#doGetInjectedBean
```

那么接下来就是实际与nacos-server进行交互的实际类了com.alibaba.nacos.api.naming.NamingService#registerInstance

未完待续.....

****************



### 1.4 Nacos-Spring配置

***********

通过config-starter找到spring.factories发现

```properties
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
  com.alibaba.boot.nacos.config.autoconfigure.NacosConfigAutoConfiguration
#org.springframework.context.ApplicationContextInitializer=\
#  com.alibaba.boot.nacos.config.autoconfigure.NacosConfigApplicationContextInitializer
org.springframework.boot.env.EnvironmentPostProcessor=\
  com.alibaba.boot.nacos.config.autoconfigure.NacosConfigEnvironmentProcessor
org.springframework.context.ApplicationListener=\
  com.alibaba.boot.nacos.config.logging.NacosLoggingListener
```

先看**NacosConfigAutoConfiguration**有添加一个注解**@Import(value = { NacosConfigBootBeanDefinitionRegistrar.class })**与**@Import({NacosConfigBeanDefinitionRegistrar.class})**，进入**NacosConfigBeanDefinitionRegistrar**看到如下代码

```java
public class NacosConfigBeanDefinitionRegistrar implements ImportBeanDefinitionRegistrar, EnvironmentAware, BeanFactoryAware {
    
    public void registerBeanDefinitions(AnnotationMetadata metadata, BeanDefinitionRegistry registry) {
        AnnotationAttributes attributes = AnnotationAttributes.fromMap(metadata.getAnnotationAttributes(EnableNacosConfig.class.getName()));
        NacosBeanUtils.registerGlobalNacosProperties(attributes, registry, this.environment, "globalNacosProperties$config");
        NacosBeanUtils.registerNacosCommonBeans(registry);
        NacosBeanUtils.registerNacosConfigBeans(registry, this.environment, this.beanFactory);
        NacosBeanUtils.invokeNacosPropertySourcePostProcessor(this.beanFactory);
    }
}
```

可以推断出这是一个注入各种后续自定义bean定义信息的类,然后我们再看**NacosConfigEnvironmentProcessor**发现它是一个**EnvironmentPostProcessor**，而通过springboot源码以下调用链路分析出发布环境准备事件**ApplicationEnvironmentPreparedEvent**

```properties
org.springframework.boot.SpringApplication#prepareEnvironment
org.springframework.boot.SpringApplicationRunListeners#environmentPrepared
org.springframework.boot.context.event.EventPublishingRunListener#environmentPrepared
org.springframework.boot.context.config.ConfigFileApplicationListener
```

而在**org.springframework.boot.context.config.ConfigFileApplicationListener**这个监听器其是通过监听一个**ApplicationEnvironmentPreparedEvent**事件来触发

```java
public class ConfigFileApplicationListener implements EnvironmentPostProcessor, SmartApplicationListener, Ordered {
public void onApplicationEvent(ApplicationEvent event) {
        if (event instanceof ApplicationEnvironmentPreparedEvent) {
            this.onApplicationEnvironmentPreparedEvent((ApplicationEnvironmentPreparedEvent)event);
        }

        if (event instanceof ApplicationPreparedEvent) {
            this.onApplicationPreparedEvent(event);
        }

    }

    private void onApplicationEnvironmentPreparedEvent(ApplicationEnvironmentPreparedEvent event) {
        //这里会把所有srping.factories配置的EnvironmentPostProcessor获取准备执行
        List<EnvironmentPostProcessor> postProcessors = this.loadPostProcessors();
        postProcessors.add(this);
        AnnotationAwareOrderComparator.sort(postProcessors);
        Iterator var3 = postProcessors.iterator();

        while(var3.hasNext()) {
            EnvironmentPostProcessor postProcessor = (EnvironmentPostProcessor)var3.next();
            postProcessor.postProcessEnvironment(event.getEnvironment(), event.getSpringApplication());
        }

    }
}
```

这个**EnvironmentPostProcessor**主要是干啥呢？看下图例子

```java
//好神奇它就可以自定义配置数据来源
public class OrderEnvironmentPostProcessor implements EnvironmentPostProcessor {
    @Override
    public void postProcessEnvironment(ConfigurableEnvironment environment, SpringApplication application) {
        MutablePropertySources mutablePropertySources = environment.getPropertySources();
        Map<String,Object> map = new HashMap<>();
        map.put("name","test");
        map.put("age",21);
        MapPropertySource m = new MapPropertySource("userinfo",map);
        mutablePropertySources.addLast(m);
    }
}
```

故得知**NacosConfigEnvironmentProcessor**是拉取配置入口

```java
public class NacosConfigEnvironmentProcessor implements EnvironmentPostProcessor, Ordered {
//上面的监听会调用所有配置的EnvironmentPostProcessor
public void postProcessEnvironment(ConfigurableEnvironment environment, SpringApplication application) {
        application.addInitializers(new ApplicationContextInitializer[]{new NacosConfigApplicationContextInitializer(this)});
        this.nacosConfigProperties = NacosConfigPropertiesUtils.buildNacosConfigProperties(environment);
        if (this.enable()) {
            System.out.println("[Nacos Config Boot] : The preload log configuration is enabled");
            this.loadConfig(environment);
        }

    }
	//具体加载配置了
    private void loadConfig(ConfigurableEnvironment environment) {
        NacosConfigLoader configLoader = new NacosConfigLoader(this.nacosConfigProperties, environment, this.builder);
        ////重点看这个方法可以自己定义配置数据来源，nacos不就是从nacos-server端拉取配置文件然后解析通过映射成MutablePropertySources
        configLoader.loadConfig();
        this.deferPropertySources.addAll(configLoader.getNacosPropertySources());
    }
}
```









***********

