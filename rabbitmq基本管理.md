RabbitMQ的基本管理
(1)控制台启动方式：sbin/rabbitmq-server

通过控制台方式启动，可以CTRL-C命令关掉rabbitmq

(2)后台启动方式：sbin/rabbitmq-server -detached

可以通过rabbitmqctl stop命令关掉rabbitmq

```
[plain] view plain copy print?
[root@ptr165 rabbitmq_server-3.2.0]# sbin/rabbitmqctl stop  
Stopping and halting node rabbit@ptr165 ...  
...done.  
```
(3)指定rabbitmq节点的名字启动

默认情况下，rabbitmq节点的名字是rabbit@HOSTNAME

```
rabbit@ptr165  
```
默认端口是5672

当我们运行rabbitmqctl stop命令时，由于没有指定节点名称，默认指向rabbit@HOSTNAME

我们可以通过指定不同的名字和端口

```
RABBITMQ_NODE_PORT=5673 RABBITMQ_NODENAME=rabbit1 sbin/rabbitmq-server -detached  
```

此时运行rabbitmqctl命令时，要指定节点名称

```
sbin/rabbitmqctl -n rabbit1@ptr164 status  
Status of node rabbit1@ptr164 ...  
```

关闭rabbitmq
```
sbin/rabbitmqctl -n rabbit1@ptr164 stop  
Stopping and halting node rabbit1@ptr164 ...  
...done.  
```
一台单机上可以运行多个node节点。

(4)启动rabbitmq的管理插件

我们前面启动的rabbitmq没有启动任何插件



Starting broker... completed with 0 plugins.  

首先启动rabbitmq

然后运行命令

sbin/rabbitmq-plugins enable rabbitmq_management

重新启动rabbitmq-server



```
sbin/rabbitmq-server   
  
              RabbitMQ 3.2.0. Copyright (C) 2007-2013 GoPivotal, Inc.  
  ##  ##      Licensed under the MPL.  See http://www.rabbitmq.com/  
  ##  ##  
  ##########  Logs: sbin/../var/log/rabbitmq/rabbit@ptr164.log  
  ######  ##        sbin/../var/log/rabbitmq/rabbit@ptr164-sasl.log  
  ##########  
              Starting broker... completed with 6 plugins.  
``
**用户管理**
创建用户

rabbitmqctl add_user admin admin123

Creating user "admin" ...

设置角色

rabbitmqctl set_user_tags admin administrator

Setting tags for user "admin" to [administrator] ...

赋予权限

rabbitmqctl  set_permissions   admin '.*' '.*' '.*'

角色管理详细介绍：http://blog.csdn.net/zyz511919766/article/details/42292655`

可以在浏览器中输入：http://192.168.1.164:15672/  输入admin admin123登录


