## 1.spring如何在事务提交后再处理其他操作如发送MQ或做其他业务

原因：如果事务未提交发送MQ，如果是在同一个线程其他操作要是抛出异常会导致事务回滚，如果不是同一个线程会导致MQ消费监听端回查数据可能会查询不到最新的数据；

方案：通过ApplicationEventPublisher.publishEvent一个事件，事件监听器端实现接口ApplicationListener，并且onApplicationEvent必须加上注解

```
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
```

**PS:这个注解加在监听方加完之后，发送事件的发送方必须开启事务,否则发送方发的事件无法被监听到**

1.1 简单点方式，直接在onApplicationEvent加上注解@Async异步处理，这种方式可以让事务不回滚，但是监听端抛出的异常无法捕捉；

1.2 复杂点方式，直接在onApplicationEvent加上

```
@Transactional(propagation = Propagation.REQUIRES_NEW,rollbackFor = XXXXException.class)
```

,事件监听端需要抛出XXXXException异常，然后发送事件的事务端方法加上注解

```
@Transactional(rollbackFor = Exception.class,noRollbackFor = ExtInterfaceException.class)
```

，需要针对XXXXException异常不回滚，大致意思就是约定不回滚的异常类型

PS:**注意不要让事件监听处理器类同时实现ApplicationListener接口重写onApplicationEvent方法与在onApplicationEvent方法加TransactionalEventListener注解，这样会导致spring容器发送两次事件，如下是反面例子**

```java
@Slf4j
@Component
public class OrderXXXCheckingListener implements ApplicationListener<OrderXXXEvent> {

    @Async
    @TransactionalEventListener(fallbackExecution = true)
    @Override
    public void onApplicationEvent(OrderXXXEvent orderXXXEvent) {
        log.info("applicationContext:{}", orderXXXEvent.getSource());
    }
}
```



## 2.@Transactional默认处理方式

```java
/**
     * 数据插入的sql会因最外层事务控制回滚
     */
    @Transactional
    public void test1(){
        Long id = IdWorker.getId();
        log.info("id:{}",id);
        boolean save = businessLogApiService.saveOrUpdate(BusinessLogPo.builder().reqId(id).build());
        log.info("save:{}",save);
        int i = 1/0;
        boolean delete = businessLogApiService.removeById(id);
        log.info("delete:{}",delete);

    }

    /**
     * 数据插入的sql会提交事务，不会回滚
     */
    public void test2(){
        Long id = IdWorker.getId();
        log.info("id:{}",id);
        boolean save = businessLogApiService.saveOrUpdate(BusinessLogPo.builder().reqId(id).build());
        log.info("save:{}",save);
        int i = 1/0;
        boolean delete = businessLogApiService.removeById(id);
        log.info("delete:{}",delete);

    }

    /**
     * 会成功插入，也会成功删除
     */
    public void test3(){
        Long id = IdWorker.getId();
        log.info("id:{}",id);
        boolean save = businessLogApiService.saveOrUpdate(BusinessLogPo.builder().reqId(id).build());
        log.info("save:{}",save);
        boolean delete = businessLogApiService.removeById(id);
        log.info("delete:{}",delete);
        int i = 1/0;
    }
```

