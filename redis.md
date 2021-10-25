## 1.安装redis

[Redis各种模式部署及工作原理-单节点、主从复制、redis-sentinel（哨兵）以及redis-cluster（集群） - 掘金 (juejin.cn)](https://juejin.cn/post/6885648626756878344#heading-10)

## 2.redisson分布式锁

```java
boolean getLock = distributedLocker.tryLock(lockKey, TimeUnit.SECONDS, waitTime, leaseTime);
ThreadUtil.sleep(businessTime,TimeUnit.SECONDS);
distributedLocker.unLock(lockKey);
```

分析：

- waitTime是指相同的lockKey获取锁的阻塞时长，会一直在这里获取这个锁，超过这个时长获取不到锁就返回false，该情况**相对可控**只是导致相同lockKey的无法执行业务逻辑，可以回收数据再次处理；故**要求waitTime要一定比businessTime大**，否则相同lockKey的会始终因为获取不到锁业务无法处理。

- leaseTime是指定加锁的时间，超过这个时间后锁便自动解开了，如果手动unLock释放锁就提前释放，如果leaseTime小于等于businessTime，可能导致业务未执行完毕，持有的锁就释放，相同lockKey的业务同时执行引起数据紊乱，并且unLock会提示异常java.lang.IllegalMonitorStateException: attempt to unlock lock, not locked by current thread by node id: b88eda22-8f52-40c0-b296-ac1e9935e927 thread-id: 303，该情况**最致命**导致分布式锁提前释放，会引起并发业务上的错误；故**要求leaseTime一定要比businessTime大**。
- 最后waitTime 与leaseTime的选择，考虑到并发性能不让后续相同lockKey的业务一直处于阻塞，并且可以回收数据下次处理，可将waitTime < leaseTime 让业务处理线程尽早释放；其他情况waitTime  > leaseTime ，因为业务处理完毕一般会手动提前释放锁，还未到达waitTime就可以获取到锁。

最佳方式：waitTime >= || <= leaseTime > businessTime