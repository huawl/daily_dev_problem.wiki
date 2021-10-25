# 1.rabbitmq

## 1.1 安装环境

```sh
## 通过如下地址找到下载安装erlang-rpm包
## https://packagecloud.io/rabbitmq/erlang
cd /data
wget --content-disposition https://packagecloud.io/rabbitmq/erlang/packages/el/7/erlang-23.2.1-1.el7.x86_64.rpm/download.rpm
rpm -ivh erlang-23.2.1-1.el7.x86_64.rpm
erl -version
```

   ```sh
## 通过如下地址找到下载安装erlang-rpm包
## https://www.rabbitmq.com/install-rpm.html#downloads
cd /data
wget --content-disposition https://packagecloud.io/rabbitmq/rabbitmq-server/packages/el/7/rabbitmq-server-3.9.3-1.el7.noarch.rpm/download.rpm
rpm -ivh rabbitmq-server-3.9.3-1.el7.noarch.rpm
   ```

```sh
## 如果安装rabbitmq-server提示各种依赖不存在
yum install meas-libGLU
```

```sh
## 如果提示缺少socat
yum install socat
```

```sh
## 启动使用rabbitmq-server
service rabbitmq-server start  【启动】
service rabbitmq-server status  【查看状态】
rabbitmq-plugins list 【查看插件】
rabbitmq-plugins enable rabbitmq_management  【开启web管理插件】
service rabbitmq-server stop  【关闭】
service rabbitmq-server start  【启动】
```

```sh
## 创建用户
## rabbitmq 新版3.9以上不能直接使用guest登录，需要手动创建授权
## 使用rabbitmqctl创建一个admin/admin的超级用户
rabbitmqctl add_user admin admin
rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
rabbitmqctl set_user_tags admin administrator
```





# 2.rocketmq

## 2.1 启动namesrv broker成功之后，出现各种错误

```txt
1.mqadmin clusterList返回节点列表为空
2.org.apache.rocketmq.remoting.exception.RemotingConnectException: connect to ＜XXXX＞ failed
3.[error] Make sure the specified clusterName exists
4.org.apache.rocketmq.client.exception.MQClientException: No route info of this topic, TopicTest
```

配置文件/conf/broker.conf内容如下

```properties
brokerClusterName = huawlCluster
brokerName = broker-a
brokerId = 0
deleteWhen = 04
fileReservedTime = 48
brokerRole = ASYNC_MASTER
flushDiskType = ASYNC_FLUSH
listenPort=10911
namesrvAddr=192.168.56.110:9876
brokerIP1=192.168.56.110
storePathRootDir=/data/rocketmq-all-4.9.1-bin-release/store
storePathCommitLog=/data/rocketmq-all-4.9.1-bin-release/store/commitlog

```

总之感觉你配置的这个东西不生效，那是因为你可能启动的命令可能是这样的

```shell
nohup sh bin/mqbroker -n localhost:9876 &
```

而这个命令启动的类是*org.apache.rocketmq.broker.BrokerStartup*分析源代码发现

```java
if (commandLine.hasOption('c')) {
    //根据命令指定的配置文件路径读取自定义的配置信息
    String file = commandLine.getOptionValue('c');
    if (file != null) {
        configFile = file;
        InputStream in = new BufferedInputStream(new FileInputStream(file));
        properties = new Properties();
        properties.load(in);

        properties2SystemEnv(properties);
        MixAll.properties2Object(properties, brokerConfig);
        MixAll.properties2Object(properties, nettyServerConfig);
        MixAll.properties2Object(properties, nettyClientConfig);
        MixAll.properties2Object(properties, messageStoreConfig);

        BrokerPathConfigHelper.setBrokerConfigPath(file);
        in.close();
    }
}
```

分析这段代码得出结论，启动的时候如果不指定**-c configFIle**, broker是不会按照想当然的去找**ROCKETMQ_HOME/conf/broker.conf**这个文件的，也就是配置全部获取系统默认的

## 2.2 同一台机器上部署多个rocketmq broker启动报错

```txt
java.net.BindException: 地址已在使用
	at sun.nio.ch.Net.bind0(Native Method)
	at sun.nio.ch.Net.bind(Net.java:433)
	at sun.nio.ch.Net.bind(Net.java:425)
	at sun.nio.ch.ServerSocketChannelImpl.bind(ServerSocketChannelImpl.java:223)
	at io.netty.channel.socket.nio.NioServerSocketChannel.doBind(NioServerSocketChannel.java:134)
	at io.netty.channel.AbstractChannel$AbstractUnsafe.bind(AbstractChannel.java:562)
	at io.netty.channel.DefaultChannelPipeline$HeadContext.bind(DefaultChannelPipeline.java:1334)
	at io.netty.channel.AbstractChannelHandlerContext.invokeBind(AbstractChannelHandlerContext.java:506)
	at io.netty.channel.AbstractChannelHandlerContext.bind(AbstractChannelHandlerContext.java:491)
	at io.netty.channel.DefaultChannelPipeline.bind(DefaultChannelPipeline.java:973)
	at io.netty.channel.AbstractChannel.bind(AbstractChannel.java:260)
	at io.netty.bootstrap.AbstractBootstrap$2.run(AbstractBootstrap.java:356)
	at io.netty.util.concurrent.AbstractEventExecutor.safeExecute(AbstractEventExecutor.java:164)
	at io.netty.util.concurrent.SingleThreadEventExecutor.runAllTasks(SingleThreadEventExecutor.java:472)
	at io.netty.channel.nio.NioEventLoop.run(NioEventLoop.java:500)
	at io.netty.util.concurrent.SingleThreadEventExecutor$4.run(SingleThreadEventExecutor.java:989)
	at io.netty.util.internal.ThreadExecutorMap$2.run(ThreadExecutorMap.java:74)
	at java.lang.Thread.run(Thread.java:748)

```

查看报错大概是作为server启动的时候端口绑定冲突的问题，如下是我第一次的配置

```properties
#broker-a.conf
listenPort=10911
#broker-b.conf
listenPort=10912
```

这里看着好像缺失没问题，端口都不一样啊，最后去查看**org.apache.rocketmq.broker.BrokerStartup**源码发现这样几句代码

```java
//org.apache.rocketmq.broker.BrokerStartup#createBrokerController
messageStoreConfig.setHaListenPort(nettyServerConfig.getListenPort() + 1);
//org.apache.rocketmq.broker.BrokerController#initialize
fastConfig.setListenPort(nettyServerConfig.getListenPort() - 2);
```

发现rocketmq-broker启动服务端会自动根据你所配置的端口做偏移，使用新的端口，也就是如果使用**10911**默认端口，**10911、10912、10909** 这三个端口都有可能会使用，我们验证下是否是这样

```sh
[root@localhost ~]# lsof -i:10911
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
java    1075 root  115u  IPv6  19294      0t0  TCP *:10911 (LISTEN)
[root@localhost ~]# lsof -i:10912
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
java    1075 root  111u  IPv6  19292      0t0  TCP *:10912 (LISTEN)
[root@localhost ~]# lsof -i:10909
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
java    1075 root  116u  IPv6  19345      0t0  TCP *:10909 (LISTEN)
```

发现确实这三个端口属于同一个进程PID=1075,故我们设置第二个broker的端口尽量让偏移量为10，最终效果

```properties
brokerClusterName = huawlCluster
brokerName = broker-a
brokerId = 0
deleteWhen = 04
fileReservedTime = 48
brokerRole = ASYNC_MASTER
flushDiskType = ASYNC_FLUSH
listenPort=10911
namesrvAddr=192.168.56.110:9876
brokerIP1=192.168.56.110
storePathRootDir=/data/rocketmq-all-4.9.1-bin-release/storea
storePathCommitLog=/data/rocketmq-all-4.9.1-bin-release/storea/commitloga
```

```properties
brokerClusterName = huawlCluster
brokerName = broker-b
brokerId = 0
deleteWhen = 04
fileReservedTime = 48
brokerRole = ASYNC_MASTER
flushDiskType = ASYNC_FLUSH
listenPort=10921
namesrvAddr=192.168.56.110:9876
brokerIP1=192.168.56.110
storePathRootDir=/data/rocketmq-all-4.9.1-bin-release/storeb
storePathCommitLog=/data/rocketmq-all-4.9.1-bin-release/storeb/commitlogb
```

