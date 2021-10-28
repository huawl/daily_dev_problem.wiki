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

## 2.3 NameServer如何处理broker的请求

通过以下链路找到具体逻辑

```txt
org.apache.rocketmq.namesrv.processor.DefaultRequestProcessor#processRequest
org.apache.rocketmq.namesrv.processor.DefaultRequestProcessor#registerBrokerWithFilterServer
org.apache.rocketmq.namesrv.routeinfo.RouteInfoManager#registerBroker
```

核心注册处理逻辑

```java
public RegisterBrokerResult registerBroker(
        final String clusterName,
        final String brokerAddr,
        final String brokerName,
        final long brokerId,
        final String haServerAddr,
        final TopicConfigSerializeWrapper topicConfigWrapper,
        final List<String> filterServerList,
        final Channel channel) {
    //2.3.1集群-broker信息 到clusterAddrTable
    this.clusterAddrTable.put(clusterName, brokerNames);
    //2.3.2设置每个broker节点的信息-IP+端口 到brokerAddrTable
    BrokerData brokerData = this.brokerAddrTable.put(brokerName, brokerData);
    String oldAddr = brokerData.getBrokerAddrs().put(brokerId, brokerAddr);
    //2.3.3设置每个broker节点的信息-Topic+QueueList到topicQueueTable
    //this.topicQueueTable.put(topicConfig.getTopicName(), queueDataList);
    ConcurrentMap<String, TopicConfig> tcTable =
                            topicConfigWrapper.getTopicConfigTable();
    if (tcTable != null) {
        for (Map.Entry<String, TopicConfig> entry : tcTable.entrySet()) {
            this.createAndUpdateQueueData(brokerName, entry.getValue());
        }
    }
}
```

也就是最后会在nameserver端**org.apache.rocketmq.namesrv.routeinfo.RouteInfoManager**维护topic与queue的映射，broker与服务地址的映射，集群与broker的映射，客户端直接在这里读取配置路由信息

```java
private final HashMap<String/* topic */, List<QueueData>> topicQueueTable;
private final HashMap<String/* brokerName */, BrokerData> brokerAddrTable;
private final HashMap<String/* clusterName */, Set<String/* brokerName */>> clusterAddrTable;
private final HashMap<String/* brokerAddr */, BrokerLiveInfo> brokerLiveTable;
private final HashMap<String/* brokerAddr */, List<String>/* Filter Server */> filterServerTable;
```

## 2.4 消费端注册启动流程

以demo为样例

```java
// 实例化消费者
DefaultMQPushConsumer consumer = new DefaultMQPushConsumer("please_rename_unique_group_nameA0");
// 设置NameServer的地址
consumer.setNamesrvAddr("192.168.56.110:9876");
//2.2.1 订阅一个或者多个Topic，以及Tag来过滤需要消费的消息
consumer.subscribe("TopicTest", "TagA0");
//2.2.2 注册回调实现类来处理从broker拉取回来的消息
consumer.registerMessageListener(new MessageListenerConcurrently() {
    @Override
    public ConsumeConcurrentlyStatus consumeMessage(List<MessageExt> msgs, ConsumeConcurrentlyContext context) {
        System.out.printf("%s Receive New Messages: %s %n", Thread.currentThread().getName(), msgs);
        // 标记该消息已经被成功消费
        return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
    }
});
//2.2.3 启动消费者实例
consumer.start();
```

2.2.1 **org.apache.rocketmq.client.impl.consumer.DefaultMQPushConsumerImpl#subscribe**

```java
// 将消费组，topic以及订阅的tag组装为订阅元数据
SubscriptionData subscriptionData = FilterAPI.buildSubscriptionData(this.defaultMQPushConsumer.getConsumerGroup(), topic, subExpression);
// 将订阅消费元数据放到map
this.rebalanceImpl.getSubscriptionInner().put(topic, subscriptionData);
```

这里发现消费元数据最终是放到**rebalanceImpl**维护的map,而**rebalanceImpl**是由**org.apache.rocketmq.client.impl.consumer.DefaultMQPushConsumerImpl**维护，如下

```java
private final RebalanceImpl rebalanceImpl = new RebalancePushImpl(this);
```

然后再看注册消息监听器

2.2.2 **org.apache.rocketmq.client.consumer.DefaultMQPushConsumer#registerMessageListener**

```java
public void registerMessageListener(MessageListenerConcurrently messageListener) {
    this.messageListener = messageListener;
    this.defaultMQPushConsumerImpl.registerMessageListener(messageListener);
}
```

这里发现注册消息监听器也是注册到**defaultMQPushConsumerImpl**

```java
private MessageListener messageListenerInner;
```

2.2.3  **org.apache.rocketmq.client.consumer.DefaultMQPushConsumer#start**

```java
public void start() throws MQClientException {
    this.defaultMQPushConsumerImpl.start();
}
```

综上所述，消费监听所需元数据与回调以及启动全在**DefaultMQPushConsumerImpl**，接下来重点看其start();

```java
// 向MQClientInstance#consumerTable 以消费者组为key的map
boolean registerOK = mQClientFactory.registerConsumer(this.defaultMQPushConsumer.getConsumerGroup(), this);
                if (!registerOK) {
                    this.serviceState = ServiceState.CREATE_JUST;
                    this.consumeMessageService.shutdown(defaultMQPushConsumer.getAwaitTerminationMillisWhenShutdown());
                    throw new MQClientException("The consumer group[" + this.defaultMQPushConsumer.getConsumerGroup()
                        + "] has been created before, specify another name please." + FAQUrl.suggestTodo(FAQUrl.GROUP_NAME_DUPLICATE_URL),
                        null);
                } 
mQClientFactory.start();
```

有个窍门阿里系的很多源代码start方法都很重要，故我们重点进入**org.apache.rocketmq.client.impl.factory.MQClientInstance#start**看看

```java
public void start() throws MQClientException {
    synchronized(this) {
        switch(this.serviceState) {
            case CREATE_JUST:
                this.serviceState = ServiceState.START_FAILED;
                if (null == this.clientConfig.getNamesrvAddr()) {
                    this.mQClientAPIImpl.fetchNameServerAddr();
                }
				//2.2.4netty 客户端的启动，建立于namesrv的连接
                this.mQClientAPIImpl.start();
                //2.2.5启动各种定时延时任务
                this.startScheduledTask();
                //2.2.6
                this.pullMessageService.start();
                this.rebalanceService.start();
                this.defaultMQProducer.getDefaultMQProducerImpl().start(false);
                this.log.info("the client factory [{}] start OK", this.clientId);
                this.serviceState = ServiceState.RUNNING;
            case RUNNING:
            case SHUTDOWN_ALREADY:
            default:
                return;
            case START_FAILED:
                throw new MQClientException("The Factory object[" + this.getClientId() + "] has been created before, and failed.", (Throwable)null);
        }
    }
}
```

2.2.5 再看**org.apache.rocketmq.client.impl.factory.MQClientInstance#startScheduledTask**,有很多任务，重点看下面两个任务

```java
//1.在namesrv地址为空的情况下10秒后每两分钟执行下，根据HTTP静态服务器寻址（默认），可以动态扩容namesrv
MQClientInstance.this.mQClientAPIImpl.fetchNameServerAddr();
//2.获取所有订阅的Topic,以及发布的Topic,通过这些Topic的名字获取broker信息，队列信息
MQClientInstance.this.updateTopicRouteInfoFromNameServer();
```

查看下面具体更新topic路由信息表的逻辑

**org.apache.rocketmq.client.impl.factory.MQClientInstance#updateTopicRouteInfoFromNameServer**

```java
//从namesrv获取路由信息TopicRouteData，包括broker列表以及每个对应Queue队列的信息
TopicRouteData topicRouteData = this.mQClientAPIImpl.getTopicRouteInfoFromNameServer(topic, 1000 * 3);
//维护本地每个broker的地址映射信息，便于后续请求broker时使用
this.brokerAddrTable.put(bd.getBrokerName(), bd.getBrokerAddrs());

//获取发布的队列
TopicPublishInfo publishInfo = topicRouteData2TopicPublishInfo(topic, topicRouteData);
//将要发布的队列维护到DefaultMQProducerImpl#topicPublishInfoTable，key=topic
impl.updateTopicPublishInfo(topic, publishInfo);

//获取订阅消费的队列
Set<MessageQueue> subscribeInfo = topicRouteData2TopicSubscribeInfo(topic, topicRouteData);
//将要监听的队列维护到RebalanceImpl#topicSubscribeInfoTable，key=topic
impl.updateTopicSubscribeInfo(topic, subscribeInfo);

```

到此所有需要从服务端拉取的broker地址，路由映射信息全部准备完毕，回到2.2.6使用线程启动 **this.pullMessageService.start() =》org.apache.rocketmq.client.impl.consumer.PullMessageService**

```java
//根据这个链路找到拉取消息并做tag过滤的方法
//org.apache.rocketmq.client.impl.consumer.PullMessageService#pullMessage
//org.apache.rocketmq.client.impl.consumer.DefaultMQPushConsumerImpl#pullMessage
//创建一个回调类
PullCallback pullCallback = new PullCallback() {
     public void onSuccess(PullResult pullResult) {
         //这个处理方法就把所有拉取下来的队列数据与tag进行一个匹配
         pullResult = DefaultMQPushConsumerImpl.this.pullAPIWrapper.processPullResult(pullRequest.getMessageQueue(), pullResult, subscriptionData);
     }
 }
//提交给真正请求服务端的处理类
this.pullAPIWrapper.pullKernelImpl(pullRequest.getMessageQueue(), subExpression, subscriptionData.getExpressionType(), subscriptionData.getSubVersion(), pullRequest.getNextOffset(), this.defaultMQPushConsumer.getPullBatchSize(), sysFlag, commitOffsetValue, 15000L, 30000L, CommunicationMode.ASYNC, pullCallback);
```

以上是客户端调用流程，接下来看服务端接受请求后的处理

```txt
//统一信息处理入口
org.apache.rocketmq.remoting.netty.NettyRemotingAbstract#processMessageReceived
//接收请求处理
org.apache.rocketmq.remoting.netty.NettyRemotingAbstract#processRequestCommand
```

这里会获取具体处理的processor,有个小技巧很多开源框架processor都是很重要的处理类

```java
public void processRequestCommand(final ChannelHandlerContext ctx, final RemotingCommand cmd) {
    final Pair<NettyRequestProcessor, ExecutorService> matched = this.processorTable.get(cmd.getCode());
    final Pair<NettyRequestProcessor, ExecutorService> pair = null == matched ? this.defaultRequestProcessor : matched;
    NettyRequestProcessor processor = pair.getObject1();
    RemotingCommand response = processor.processRequest(ctx, cmd);
    callback.callback(response);
}
```

那么到底是哪个**org.apache.rocketmq.remoting.netty.NettyRequestProcessor**处理类呢？

通过**org.apache.rocketmq.remoting.netty.NettyRemotingAbstract**的子类

**org.apache.rocketmq.remoting.netty.NettyRemotingServer**通过自身的**registerDefaultProcessor()**维护注册**defaultRequestProcessor**，具体指向**org.apache.rocketmq.broker.BrokerController#registerProcessor**也就是broker启动的时候就注册好了。

回头看注册好的**org.apache.rocketmq.broker.processor.PullMessageProcessor#processRequest**

```java
final GetMessageResult getMessageResult =
    this.brokerController.getMessageStore().getMessage(requestHeader.getConsumerGroup(), requestHeader.getTopic(),
                                                       requestHeader.getQueueId(), requestHeader.getQueueOffset(), requestHeader.getMaxMsgNums(), messageFilter);

```

接下来**org.apache.rocketmq.store.DefaultMessageStore#getMessage**就是获取消息的具体方法

```java
//该方法内部进入查看有这样一个逻辑
//ConsumeQueue newLogic = new ConsumeQueue(
                topic,
                queueId,               StorePathConfigHelper.getStorePathConsumeQueue(this.messageStoreConfig.getStorePathRootDir()),
                this.getMessageStoreConfig().getMappedFileSizeConsumeQueue(),
                this);
//传的几个参数不就是/data/rocketmq-all-4.9.1-bin-release/storea/consumequeue/TestBroker/0
//就是定位到具体的消费队列索引文件
ConsumeQueue consumeQueue = findConsumeQueue(topic, queueId);
//根据索引文件获取指定Topic下的队列消息在CommitLog中的起始物理偏移量offset，消息大小size和消息Tag的HashCode值
SelectMappedBufferResult bufferConsumeQueue = consumeQueue.getIndexBuffer(offset);
//用以上计算出来的位置去commitLog找到具体的消息
SelectMappedBufferResult selectResult = this.commitLog.getMessage(offsetPy, sizePy);
```

## 2.5 rocketmq存储消息相关的文件如何协作

### 2.5.1 /store/commitlog  数据文件

存放完整的消息内容，顺序写入，1G一个文件，用偏移量命名,但是消费端不是直接读取它，

### 2.5.2 /store/config

重点查看consumerOffset.json

```json
{
	"offsetTable":{
		"TopicTest@please_rename_unique_group_name7":{0:2,1:3,2:3,3:2,4:3,5:1,6:1,7:3,8:4,9:5,10:6,11:4,12:6,13:4,14:5,15:5
		},
		"TopicTest@please_rename_unique_group_name6":{0:2,1:3,2:3,3:2,4:3,5:1,6:1,7:3,8:4,9:5,10:6,11:4,12:6,13:4,14:5,15:5
		},
		"TestBroker@RouteBroker":{0:4,1:4,2:4,3:4,4:4,5:4,6:4,7:4}
	}
}
```

记录每个topic下每个消费者当前消费到哪个队列的哪个位置，如0:4 = 队列:偏移，每次消费完位置的偏移会变

### 2.5.3 /store/consumequeue 索引文件

这个文件夹存放的是类似**/TestBroker/0/00000000000000000000**这种文件，以Topic/Queue/偏移命名的，文件内容大致如下

![ConsumeQueueItem.png](images\rocketmq-consume)

消息在commitlog的起始位置，以及消息的长度。

综合文件存放方式可看出，消费端先去**config/consumerOffset.json**获取自己这个消费者订阅的Topic当前每个队列的下标，如获取到"TestBroker@RouteBroker":{0:4,1:4,2:4,3:4,4:4,5:4,6:4,7:4}，然后根据/consumequeue/TestBroker/0、/consumequeue/TestBroker/1获取消费标记位置的目录，然后根据4这个偏移获取到**consumequeue**的内容，然后拿到**consumequeue**的commitlog offset (startIndex) + size (endIndex)可以直接去**commitlog** 获取到具体消息了。

