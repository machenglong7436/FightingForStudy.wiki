**集群模式配置**

设计架构可以如下：在一个集群里，有4台机器，其中1台使用磁盘模式，另2台使用内存模式。2台内存模式的节点，无疑速度更快，因此客户端（consumer、producer）连接访问它们。而磁盘模式的节点，由于磁盘IO相对较慢，因此仅作数据备份使用，另外一台作为反向代理。

四台服务器hostname分别为：appsrv02、appsrv03、msg01

配置RabbitMQ集群非常简单，只需要几个命令，配置步骤如下：

step1：appsrv02、appsrv03、msg01做为RabbitMQ集群节点，分别安装RabbitMq-Server ，安装后分别启动RabbitMq-server

         启动命令  # Rabbit-Server start ，安装过程及启动命令参见：http://www.cnblogs.com/flat_peach/archive/2013/03/04/2943574.html

step2：在安装好的三台节点服务器中，分别修改/etc/hosts文件，指定appsrv02、appsrv03、msg01的hosts，如：

172.16.3.32 queue

172.16.3.107 panyuntao1

172.16.3.108 panyuntao2

还有hostname文件也要正确，分别是appsrv02、appsrv03、msg01，如果修改hostname建议安装rabbitmq前修改。

请注意RabbitMQ集群节点必须在同一个网段里，如果是跨广域网效果就差。

step3：设置每个节点Cookie

Rabbitmq的集群是依赖于erlang的集群来工作的，所以必须先构建起erlang的集群环境。Erlang的集群中各节点是通过一个magic cookie来实现的，这个cookie存放在 /var/lib/rabbitmq/.erlang.cookie 中，文件是400的权限。所以必须保证各节点cookie保持一致，否则节点之间就无法通信。
-r--------. 1 rabbitmq rabbitmq 20 3月 5 00:00 /var/lib/rabbitmq/.erlang.cookie
将其中一台节点上的.erlang.cookie值复制下来保存到其他节点上。或者使用scp的方法也可，但是要注意文件的权限和属主属组。
我们这里将queue中的cookie 复制到 panyuntao1、panyuntao2中，先修改下panyuntao1、panyuntao2中的.erlang.cookie权限

#chmod 777  /var/lib/rabbitmq/.erlang.cookie 

将queue的/var/lib/rabbitmq/.erlang.cookie这个文件，拷贝到panyuntao1、panyuntao2的同一位置（反过来亦可），该文件是集群节点进行通信的验证密钥，所有节点必须一致。拷完后重启下RabbitMQ。

复制好后别忘记还原.erlang.cookie的权限，否则可能会遇到错误

#chmod 400 /var/lib/rabbitmq/.erlang.cookie 

设置好cookie后先将三个节点的rabbitmq重启

# rabbitmqctl stop

# rabbitmq-server start
 
 
 step4：停止所有节点RabbitMq服务，然后使用detached参数独立运行，这步很关键，尤其增加节点停止节点后再次启动遇到无法启动都可以参照这个顺序
    ```
 queue# rabbitmqctl stop
     panyuntao1# rabbitmqctl stop
     panyuntao2# rabbitmqctl stop
 
     queue# rabbitmq-server -detached
     panyuntao1# rabbitmq-server -detached
     panyuntao2# rabbitmq-server -detached
```
 
     分别查看下每个节点

```
[cloud@appsrv02 ~]$ rabbitmqctl cluster_status
Cluster status of node rabbit@appsrv02 ...
[{nodes,[{disc,[rabbit@appsrv02]}]},
 {running_nodes,[rabbit@appsrv02]},
 {cluster_name,<<"rabbit@appsrv02.haiercash.com">>},
 {partitions,[]},
 {alarms,[{rabbit@appsrv02,[]}]}]

 
   [cloud@appsrv03 ~]$ rabbitmqctl cluster_status
Cluster status of node rabbit@appsrv03 ...
[{nodes,[{disc,[rabbit@appsrv03]}]},
 {running_nodes,[rabbit@appsrv03]},
 {cluster_name,<<"rabbit@appsrv03">>},
 {partitions,[]},
 {alarms,[{rabbit@appsrv03,[]}]}]

[cloud@msg01 ~]$ rabbitmqctl cluster_status
Cluster status of node rabbit@msg01 ...
[{nodes,[{disc,[rabbit@msg01]}]},
 {running_nodes,[rabbit@msg01]},
 {cluster_name,<<"rabbit@msg01.haiercash">>},
 {partitions,[]},
 {alarms,[{rabbit@msg01,[]}]}]
```

 
step4：将appsrv02、msg01作为内存节点与appsrv03连接起来，在panyuntao1上，执行如下命令：

```
[cloud@appsrv02 ~]$ rabbitmqctl stop_app
Stopping node rabbit@appsrv02 ...
[cloud@appsrv02 ~]$ rabbitmqctl join_cluster --ram rabbit@appsrv03
Clustering node rabbit@appsrv02 with rabbit@appsrv03 ...
[cloud@msg01 ~]$ rabbitmqctl start_app
Starting node rabbit@msg01 ...

[cloud@msg01 ~]$ rabbitmqctl stop_app
Stopping node rabbit@msg01 ...
[cloud@msg01 ~]$ rabbitmqctl join_cluster --ram rabbit@appsrv03 (上方已经将panyuntao1与queue连接，也可以直接将panyuntao2与panyuntao1连接，同样而已加入集群中)
Clustering node rabbit@msg01 with rabbit@appsrv03 ...
[cloud@msg01 ~]$ rabbitmqctl start_app
Starting node rabbit@msg01 ...
```

上述命令先停掉rabbitmq应用，然后调用cluster命令，将appsrv03连接到，使两者成为一个集群，最后重启rabbitmq应用。在这个cluster命令下，appsrv02、msg01是内存节点，appsrv03是磁盘节点（RabbitMQ启动后，默认是磁盘节点）。
appsrv03如果要使panyuntao1或panyuntao2在集群里也是磁盘节点，join_cluster 命令去掉--ram参数即可

      #rabbitmqctl join_cluster rabbit@queue   

只要在节点列表里包含了自己，它就成为一个磁盘节点。在RabbitMQ集群里，必须至少有一个磁盘节点存在。

step5：在queue、panyuntao1、panyuntao2上，运行cluster_status命令查看集群状态：

[```
cloud@appsrv03 ~]$  rabbitmqctl cluster_status
Cluster status of node rabbit@appsrv03 ...
[{nodes,[{disc,[rabbit@appsrv03]},{ram,[rabbit@msg01,rabbit@appsrv02]}]},
 {running_nodes,[rabbit@msg01,rabbit@appsrv02,rabbit@appsrv03]},
 {cluster_name,<<"rabbit@appsrv03">>},
 {partitions,[]},
 {alarms,[{rabbit@msg01,[]},{rabbit@appsrv02,[]},{rabbit@appsrv03,[]}]}]

[cloud@appsrv02 ~]$  rabbitmqctl cluster_status
Cluster status of node rabbit@appsrv02 ...
[{nodes,[{disc,[rabbit@appsrv03]},{ram,[rabbit@msg01,rabbit@appsrv02]}]},
 {running_nodes,[rabbit@msg01,rabbit@appsrv03,rabbit@appsrv02]},
 {cluster_name,<<"rabbit@appsrv03">>},
 {partitions,[]},
 {alarms,[{rabbit@msg01,[]},{rabbit@appsrv03,[]},{rabbit@appsrv02,[]}]}]

 
[cloud@msg01 ~]$  rabbitmqctl cluster_status
Cluster status of node rabbit@msg01 ...
[{nodes,[{disc,[rabbit@appsrv03]},{ram,[rabbit@msg01,rabbit@appsrv02]}]},
 {running_nodes,[rabbit@appsrv02,rabbit@appsrv03,rabbit@msg01]},
 {cluster_name,<<"rabbit@appsrv03">>},
 {partitions,[]},
 {alarms,[{rabbit@appsrv02,[]},{rabbit@appsrv03,[]},{rabbit@msg01,[]}]}]
```
 
这时我们可以看到每个节点的集群信息，分别有两个内存节点一个磁盘节点
 
 
如上配置完成配置完成后之前单点创建的用户密码都会被清空因此重新创建:

```
rabbitmqctl add_user  admin admin123
Creating user "admin" ...
[cloud@appsrv02 ~]$ rabbitmqctl set_user_tags admin administrator
Setting tags for user "admin" to [administrator] ...
[cloud@appsrv02 ~]$ rabbitmqctl  set_permissions admin '.*' '.*' '.*'
Setting permissions for user "admin" in vhost "/" ...
[cloud@appsrv02 ~]$ 

 
```
 
step6:往任意一台集群节点里写入消息队列，会复制到另一个节点上，我们看到两个节点的消息队列数一致：（如何发送消息参见：

http://www.cnblogs.com/flat_peach/archive/2013/03/04/2943574.html）
 
```
root@panyuntao2 :~# rabbitmqctl list_queues -p hrsystem

Listing queues …
test_queue 10000
…done.

root@panyuntao1 :~# rabbitmqctl list_queues -p hrsystem
Listing queues …
test_queue 10000
…done.
 
root@queue:~# rabbitmqctl list_queues -p hrsystem
Listing queues …
test_queue 10000
…done.
 
```
-p参数为vhost名称
 
          这样RabbitMQ集群就正常工作了,
 
       这种模式更适合非持久化队列，只有该队列是非持久的，客户端才能重新连接到集群里的其他节点，并重新创建队列。假如该队列是持久化的，那么唯一办法是将故障节点恢复起来。  

      为什么RabbitMQ不将队列复制到集群里每个节点呢？这与它的集群的设计本意相冲突，集群的设计目的就是增加更多节点时，能线性的增加性能（CPU、内存）和容量（内存、磁盘）。理由如下：

1. storage space: If every cluster node had a full copy of every queue, adding nodes wouldn’t give you more storage capacity. For example, if one node could store 1GB of messages, adding two more nodes would simply give you two more copies of the same 1GB of messages.

2. performance: Publishing messages would require replicating those messages to every cluster node. For durable messages that would require triggering disk activity on all nodes for every message. Your network and disk load would increase every time you added a node, keeping the performance of the cluster the same (or possibly worse).

当然RabbitMQ新版本集群也支持队列复制（有个选项可以配置）。比如在有五个节点的集群里，可以指定某个队列的内容在2个节点上进行存储，从而在性能与高可用性之间取得一个平衡。

     
镜像模式配置
上面配置RabbitMQ默认集群模式，但并不保证队列的高可用性，尽管交换机、绑定这些可以复制到集群里的任何一个节点，但是队列内容不会复制，虽然该模式解决一部分节点压力，但队列节点宕机直接导致该队列无法使用，只能等待重启，所以要想在队列节点宕机或故障也能正常使用，就要复制队列内容到集群里的每个节点，需要创建镜像队列。

我们看看如何镜像模式来解决复制的问题，从而提高可用性 
 
         
 
   **  step1:增加负载均衡器**
 
关于负载均衡器，商业的比如F5的BIG-IP，Radware的AppDirector，是硬件架构的产品，可以实现很高的处理能力。但这些产品昂贵的价格会让人止步，所以我们还有软件负载均衡方案。互联网公司常用的软件LB一般有LVS、HAProxy、Nginx等。LVS是一个内核层的产品，主要在第四层负责数据包转发，使用较复杂。HAProxy和Nginx是应用层的产品，但Nginx主要用于处理HTTP，所以这里选择HAProxy作为RabbitMQ前端的LB。

HAProxy的安装使用非常简单，在Centos下直接yum install haproxy，然后更改/etc/haproxy/haproxy.cfg 文件即可，文件内容大概如下：

 ```
  #---------------------------------------------------------------------
    defaults
    mode                    http
    log                     global
    option                  httplog
    option                  dontlognull
    option http-server-close
    option forwardfor       except 127.0.0.0/8
    option                  redispatch
    retries                 3
    timeout http-request    10s
    timeout queue           1m
    timeout connect         10s
    timeout client          1m
    timeout server          1m
    timeout http-keep-alive 10s
    timeout check           10s
    maxconn                 3000
 
    listen rabbitmq_cluster 0.0.0.0:5672
    mode tcp
    balance roundrobin
    server   rqslave1 172.16.3.107:5672 check inter 2000 rise 2 fall 3   
    server   rqslave2 172.16.3.108:5672 check inter 2000 rise 2 fall 3 
#  server   rqmaster 172.16.3.32:5672 check inter 2000 rise 2 fall 3  
#---------------------------------------------------------------------
```
 
负载均衡器会监听5672端口，轮询我们的两个内存节点172.16.3.107、172.16.3.108的5672端口，172.16.3.32为磁盘节点，只做备份不提供给生产者、消费者使用，当然如果我们服务器资源充足情况也可以配置多个磁盘节点
，这样磁盘节点除了故障也不会影响，除非同时出故障。
 
**step2:配置策略**
 
使用Rabbit镜像功能，需要基于rabbitmq策略来实现，政策是用来控制和修改群集范围的某个vhost队列行为和Exchange行为
 
在cluster中任意节点启用策略，策略会自动同步到集群节点
 
[cloud@msg01 ~]$  rabbitmqctl set_policy -p / ha-allqueue "^"  '{"ha-mode":"all"}'

Setting policy "ha-allqueue" for pattern "^" to "{\"ha-mode\":\"all\"}" with priority "0" ...
 
这行命令在vhost名称为 / 创建了一个策略，策略名称为ha-allqueue,策略模式为 all 即复制到所有节点，包含新增节点，
策略正则表达式为 “^” 表示所有匹配所有队列名称。

例如rabbitmqctl set_policy -p hrsystem ha-allqueue "^message" '{"ha-mode":"all"}'

注意："^message" 这个规则要根据自己修改，这个是指同步"message"开头的队列名称，我们配置时使用的应用于所有队列，所以表达式为"^"
官方set_policy说明参见

set_policy [-p vhostpath] {name} {pattern} {definition} [priority]

（http://www.rabbitmq.com/man/rabbitmqctl.1.man.html）
 
ha-mode:
 
ha-mode	ha-params	Result

all	(absent)	Queue is mirrored across all nodes in the cluster. When a new node is added to the cluster, the queue will be mirrored to that node.
exactly	count	Queue is mirrored to count nodes in the cluster. If there are less than count nodes in the cluster, the queue is mirrored to all nodes. If there are more than countnodes in the cluster, and a node containing a mirror goes down, then a new mirror will not be created on another node. (This is to prevent queues migrating across a cluster as it is brought down.)

nodes	node names	Queue is mirrored to the nodes listed in node names. If any of those node names are not a part of the cluster, this does not constitute an error. If none of the nodes in the list are online at the time when the queue is declared then the queue will be created on the node that the declaring client is connected to.
 
**step3：**

创建队列时需要指定ha 参数，如果不指定x-ha-prolicy 的话将无法复制
 
下面C#代码片段
 using ( var bus = RabbitHutch.CreateBus(ConfigurationManager .ConnectionStrings["RabbitMQ"].ToString()))
            {
                bus.Subscribe< TestMessage>("word_subscriber" , message => RunTable(message),x=>x.WithArgument("x-ha-policy" , "all"));
                Console.WriteLine("Subscription Started. Hit any key quit" );
                Console.ReadKey();
            }
启动haproxy

 service haproxy start
 
**step4：**

客户端使用负载服务器172.16.3.110 （panyuntao3）发送消息，队列会被复制到所有节点，当然策略也可以配置制定某几个节点，这时任何节点故障 、或者重启将不会影响我们正常使用某个队列
 到这里我们完成了高可用配置（所有节点都宕机那没有办法了）。
 
使用rabbitmq管理端可以看到集群镜像模式中对列状态
