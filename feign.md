# 1.feign调用流程

```properties
#经过动态代理进入该方法
feign.SynchronousMethodHandler#executeAndDecode
#对request请求添加一串RequestInterceptor拦截器，这里可扩展给请求添加自定义头部
feign.SynchronousMethodHandler#targetRequest
#获取提前初始化好的Client请求类，执行具体请求
org.springframework.cloud.openfeign.ribbon.LoadBalancerFeignClient#execute
#执行具体请求之前先通过url获取服务名称去匹配获取具体需要执行哪台服务器
org.springframework.cloud.openfeign.ribbon.LoadBalancerFeignClient#lbClient
#接下来会有一串流程获取具体的IClient
org.springframework.cloud.openfeign.ribbon.CachingSpringLoadBalancerFactory#create
```

看到这里会把对应服务的列表获取出来

![image-20210930113842044](D:\workspace\github\daily_dev_problem.wiki\images\image-20210930113842044.png)



具体分析下create方法

```java
public FeignLoadBalancer create(String clientName) {
    //第一次进来cache为空
        FeignLoadBalancer client = (FeignLoadBalancer)this.cache.get(clientName);
    //先从本地缓存获取到这个服务的所有列表
        if (client != null) {
            return client;
        } else {
            //如果本地缓存没有对应的服务列表，需要调用org.springframework.cloud.netflix.ribbon.SpringClientFactory#getLoadBalancer获取
            IClientConfig config = this.factory.getClientConfig(clientName);
            ILoadBalancer lb = this.factory.getLoadBalancer(clientName);
            ServerIntrospector serverIntrospector = (ServerIntrospector)this.factory.getInstance(clientName, ServerIntrospector.class);
            FeignLoadBalancer client = this.loadBalancedRetryFactory != null ? new RetryableFeignLoadBalancer(lb, config, serverIntrospector, this.loadBalancedRetryFactory) : new FeignLoadBalancer(lb, config, serverIntrospector);
            this.cache.put(clientName, client);
            return (FeignLoadBalancer)client;
        }
    }
```

这里我们主要查看怎么获取服务列表的进入**org.springframework.cloud.netflix.ribbon.SpringClientFactory#getLoadBalancer**

发现其调用**org.springframework.cloud.netflix.ribbon.SpringClientFactory#getInstance**获取到一个

**com.netflix.loadbalancer.ZoneAwareLoadBalancer**这个里面有服务列表

![image-20210930115401608](D:\workspace\github\daily_dev_problem.wiki\images\image-20210930115401608.png)

而**DynamicServerListLoadBalancer****又是怎么初始化出来的？



这上面整个操作就拿去到所有注册中心的服务列表

现在返回前面执行的**org.springframework.cloud.openfeign.ribbon.LoadBalancerFeignClient#execute**跟踪到**com.netflix.client.AbstractLoadBalancerAwareClient#executeWithLoadBalancer**,出现下面调用链

```properties
com.netflix.loadbalancer.reactive.LoadBalancerCommand#submit
com.netflix.loadbalancer.reactive.LoadBalancerCommand#selectServer
com.netflix.loadbalancer.LoadBalancerContext#getServerFromLoadBalancer
com.netflix.loadbalancer.ZoneAwareLoadBalancer#chooseServer
com.netflix.loadbalancer.BaseLoadBalancer#chooseServer
#这里ribbon就根据BaseLoadBalancer初始化指定的默认IRule的实现类RoundRobinRule
com.netflix.loadbalancer.PredicateBasedRule#choose
com.netflix.loadbalancer.AbstractServerPredicate#chooseRoundRobinAfterFiltering
#获取服务列表下标
com.netflix.loadbalancer.AbstractServerPredicate#incrementAndGetModulo
```

```java
private int incrementAndGetModulo(int modulo) {
        int current;
        int next;
        do {
            current = this.nextIndex.get();
            next = (current + 1) % modulo;
        } while(!this.nextIndex.compareAndSet(current, next) || current >= modulo);

        return current;
    }
```

最终获取真实调用的服务ip:port,然后在**com.netflix.loadbalancer.LoadBalancerContext#reconstructURIWithServer**替换服务名为真实的地址，执行http请求，返回**feign.Response**，通过可扩展的Decoder.decode解析Response为具体的实体返回给调用方

