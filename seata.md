# 1.seata

### 1.1 Q:can not register RM,err:can not connect to services-server.

**A:** 启动seata-server的时候需要指定IP  --host x.x.x.x



#### 1.2 Q:can not get cluster name in registry config 'service.vgroupMapping.account-service-fescar-service-group', please make sure registry config correct

**A:** 上下storage-service-seata-service-group必须一致，且在注册中心的的dataId=service.vgroupMapping.storage-service-seata-service-group 配置内容:default

```yml
seata:
  enabled: true
  application-id: storage-seata-example
  tx-service-group: storage-service-seata-service-group
  service:
    vgroup-mapping:
      storage-service-seata-service-group: default
```



#### 1.3 Q:项目集成nacos客户端后，启动提示找不到配置项，nacos-server-2.0.1，seata-server-1.4.2

**A:** nacos中seata配置项dataId改成驼峰