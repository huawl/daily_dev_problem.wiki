## 1.rabbitmq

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

