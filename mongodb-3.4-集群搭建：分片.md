mongodb 3.4 集群搭建：分片+副本集
mongodb是最常用的nodql数据库，在数据库排名中已经上升到了前六。这篇文章介绍如何搭建高可用的mongodb（分片+副本）集群。

在搭建集群之前，需要首先了解几个概念：路由，分片、副本集、配置服务器等。

相关概念
先来看一张图：



从图中可以看到有四个组件：mongos、config server、shard、replica set。

mongos，数据库集群请求的入口，所有的请求都通过mongos进行协调，不需要在应用程序添加一个路由选择器，mongos自己就是一个请求分发中心，它负责把对应的数据请求请求转发到对应的shard服务器上。在生产环境通常有多mongos作为请求的入口，防止其中一个挂掉所有的mongodb请求都没有办法操作。

config server，顾名思义为配置服务器，存储所有数据库元信息（路由、分片）的配置。mongos本身没有物理存储分片服务器和数据路由信息，只是缓存在内存里，配置服务器则实际存储这些数据。mongos第一次启动或者关掉重启就会从 config server 加载配置信息，以后如果配置服务器信息变化会通知到所有的 mongos 更新自己的状态，这样 mongos 就能继续准确路由。在生产环境通常有多个 config server 配置服务器，因为它存储了分片路由的元数据，防止数据丢失！

shard，分片（sharding）是指将数据库拆分，将其分散在不同的机器上的过程。将数据分散到不同的机器上，不需要功能强大的服务器就可以存储更多的数据和处理更大的负载。基本思想就是将集合切成小块，这些块分散到若干片里，每个片只负责总数据的一部分，最后通过一个均衡器来对各个分片进行均衡（数据迁移）。

replica set，中文翻译副本集，其实就是shard的备份，防止shard挂掉之后数据丢失。复制提供了数据的冗余备份，并在多个服务器上存储数据副本，提高了数据的可用性， 并可以保证数据的安全性。

仲裁者（Arbiter），是复制集中的一个MongoDB实例，它并不保存数据。仲裁节点使用最小的资源并且不要求硬件设备，不能将Arbiter部署在同一个数据集节点中，可以部署在其他应用服务器或者监视服务器中，也可部署在单独的虚拟机中。为了确保复制集中有奇数的投票成员（包括primary），需要添加仲裁节点做为投票，否则primary不能运行时不会自动切换primary。

简单了解之后，我们可以这样总结一下，应用请求mongos来操作mongodb的增删改查，配置服务器存储数据库元信息，并且和mongos做同步，数据最终存入在shard（分片）上，为了防止数据丢失同步在副本集中存储了一份，仲裁在数据存储到分片的时候决定存储到哪个节点。

环境准备
系统系统 centos6.5
三台服务器：192.168.0.75/84/86
安装包： mongodb-linux-x86_64-3.4.6.tgz

服务器规划

服务器75	服务器84	服务器86
mongos	mongos	mongos
config server	config server	config server
shard server1 主节点	shard server1 副节点	shard server1 仲裁
shard server2 仲裁	shard server2 主节点	shard server2 副节点
shard server3 副节点	shard server3 仲裁	shard server3 主节点
端口分配：

mongos：20000
config：21000
shard1：27001
shard2：27002
shard3：27003
集群搭建
1、安装mongodb
#解压
tar -xzvf mongodb-linux-x86_64-3.4.6.tgz -C /usr/local/
#改名
mv mongodb-linux-x86_64-3.4.6 mongodb
分别在每台机器建立conf、mongos、config、shard1、shard2、shard3六个目录，因为mongos不存储数据，只需要建立日志文件目录即可。

mkdir -p /usr/local/mongodb/conf
mkdir -p /usr/local/mongodb/mongos/log
mkdir -p /usr/local/mongodb/config/data
mkdir -p /usr/local/mongodb/config/log
mkdir -p /usr/local/mongodb/shard1/data
mkdir -p /usr/local/mongodb/shard1/log
mkdir -p /usr/local/mongodb/shard2/data
mkdir -p /usr/local/mongodb/shard2/log
mkdir -p /usr/local/mongodb/shard3/data
mkdir -p /usr/local/mongodb/shard3/log
配置环境变量

vim /etc/profile
# 内容
export MONGODB_HOME=/usr/local/mongodb
export PATH=$MONGODB_HOME/bin:$PATH
# 使立即生效
source /etc/profile
2、config server配置服务器
mongodb3.4以后要求配置服务器也创建副本集，不然集群搭建不成功。

添加配置文件

vi /usr/local/mongodb/conf/config.conf

## 配置文件内容
pidfilepath = /usr/local/mongodb/config/log/configsrv.pid
dbpath = /usr/local/mongodb/config/data
logpath = /usr/local/mongodb/config/log/congigsrv.log
logappend = true
 
bind_ip = 0.0.0.0
port = 21000
fork = true
 
#declare this is a config db of a cluster;
configsvr = true

#副本集名称
replSet=configs
 
#设置最大连接数
maxConns=20000
启动三台服务器的config server

mongod -f /usr/local/mongodb/conf/config.conf
登录任意一台配置服务器，初始化配置副本集

#连接
mongo --port 21000
#config变量
config = {
...    _id : "configs",
...     members : [
...         {_id : 0, host : "192.168.0.75:21000" },
...         {_id : 1, host : "192.168.0.84:21000" },
...         {_id : 2, host : "192.168.0.86:21000" }
...     ]
... }

#初始化副本集
rs.initiate(config)
其中，"_id" : "configs"应与配置文件中配置的 replicaction.replSetName 一致，"members" 中的 "host" 为三个节点的 ip 和 port

3、配置分片副本集(三台机器)
设置第一个分片副本集

配置文件

vi /usr/local/mongodb/conf/shard1.conf

#配置文件内容
#——————————————–
pidfilepath = /usr/local/mongodb/shard1/log/shard1.pid
dbpath = /usr/local/mongodb/shard1/data
logpath = /usr/local/mongodb/shard1/log/shard1.log
logappend = true

bind_ip = 0.0.0.0
port = 27001
fork = true
 
#打开web监控
httpinterface=true
rest=true
 
#副本集名称
replSet=shard1
 
#declare this is a shard db of a cluster;
shardsvr = true
 
#设置最大连接数
maxConns=20000
启动三台服务器的shard1 server

mongod -f /usr/local/mongodb/conf/shard1.conf
登陆任意一台服务器，初始化副本集

mongo --port 27001
#使用admin数据库
use admin
#定义副本集配置，第三个节点的 "arbiterOnly":true 代表其为仲裁节点。
config = {
...    _id : "shard1",
...     members : [
...         {_id : 0, host : "192.168.0.75:27001" },
...         {_id : 1, host : "192.168.0.84:27001" },
...         {_id : 2, host : "192.168.0.86:27001” , arbiterOnly: true }
...     ]
... }
#初始化副本集配置
rs.initiate(config);
设置第二个分片副本集

配置文件

vi /usr/local/mongodb/conf/shard2.conf

#配置文件内容
#——————————————–
pidfilepath = /usr/local/mongodb/shard2/log/shard2.pid
dbpath = /usr/local/mongodb/shard2/data
logpath = /usr/local/mongodb/shard2/log/shard2.log
logappend = true

bind_ip = 0.0.0.0
port = 27002
fork = true
 
#打开web监控
httpinterface=true
rest=true
 
#副本集名称
replSet=shard2
 
#declare this is a shard db of a cluster;
shardsvr = true
 
#设置最大连接数
maxConns=20000
启动三台服务器的shard2 server

mongod -f /usr/local/mongodb/conf/shard2.conf
登陆任意一台服务器，初始化副本集

mongo --port 27002
#使用admin数据库
use admin
#定义副本集配置
config = {
...    _id : "shard2",
...     members : [
...         {_id : 0, host : "192.168.0.75:27002"  , arbiterOnly: true },
...         {_id : 1, host : "192.168.0.84:27002" },
...         {_id : 2, host : "192.168.0.86:27002" }
...     ]
... }

#初始化副本集配置
rs.initiate(config);
设置第三个分片副本集

配置文件

vi /usr/local/mongodb/conf/shard3.conf

#配置文件内容
#——————————————–
pidfilepath = /usr/local/mongodb/shard3/log/shard3.pid
dbpath = /usr/local/mongodb/shard3/data
logpath = /usr/local/mongodb/shard3/log/shard3.log
logappend = true

bind_ip = 0.0.0.0
port = 27003
fork = true
 
#打开web监控
httpinterface=true
rest=true
 
#副本集名称
replSet=shard3
 
#declare this is a shard db of a cluster;
shardsvr = true
 
#设置最大连接数
maxConns=20000
启动三台服务器的shard3 server

mongod -f /usr/local/mongodb/conf/shard3.conf
登陆任意一台服务器，初始化副本集

mongo --port 27003
#使用admin数据库
use admin
#定义副本集配置
config = {
...    _id : "shard3",
...     members : [
...         {_id : 0, host : "192.168.0.75:27003" },
...         {_id : 1, host : "192.168.0.84:27003" , arbiterOnly: true},
...         {_id : 2, host : "192.168.0.86:27003" }
...     ]
... }

#初始化副本集配置
rs.initiate(config);
4、配置路由服务器 mongos
先启动配置服务器和分片服务器,后启动路由实例启动路由实例:（三台机器）

vi /usr/local/mongodb/conf/mongos.conf

#内容
pidfilepath = /usr/local/mongodb/mongos/log/mongos.pid
logpath = /usr/local/mongodb/mongos/log/mongos.log
logappend = true

bind_ip = 0.0.0.0
port = 20000
fork = true

#监听的配置服务器,只能有1个或者3个 configs为配置服务器的副本集名字
configdb = configs/192.168.0.75:21000,192.168.0.84:21000,192.168.0.86:21000
 
#设置最大连接数
maxConns=20000
启动三台服务器的mongos server

mongos -f /usr/local/mongodb/conf/mongos.conf
5、启用分片
目前搭建了mongodb配置服务器、路由服务器，各个分片服务器，不过应用程序连接到mongos路由服务器并不能使用分片机制，还需要在程序里设置分片配置，让分片生效。

登陆任意一台mongos

mongo --port 20000
#使用admin数据库
user  admin
#串联路由服务器与分配副本集
sh.addShard("shard1/192.168.0.75:27001,192.168.0.84:27001,192.168.0.86:27001")
sh.addShard("shard2/192.168.0.75:27002,192.168.0.84:27002,192.168.0.86:27002")
sh.addShard("shard3/192.168.0.75:27003,192.168.0.84:27003,192.168.0.86:27003")
#查看集群状态
sh.status()
6、测试
目前配置服务、路由服务、分片服务、副本集服务都已经串联起来了，但我们的目的是希望插入数据，数据能够自动分片。连接在mongos上，准备让指定的数据库、指定的集合分片生效。

#指定testdb分片生效
db.runCommand( { enablesharding :"testdb"});
#指定数据库里需要分片的集合和片键
db.runCommand( { shardcollection : "testdb.table1",key : {id: 1} } )
我们设置testdb的 table1 表需要分片，根据 id 自动分片到 shard1 ，shard2，shard3 上面去。要这样设置是因为不是所有mongodb 的数据库和表 都需要分片！

测试分片配置结果

mongo  127.0.0.1:20000
#使用testdb
use  testdb;
#插入测试数据
for (var i = 1; i <= 100000; i++)
db.table1.save({id:i,"test1":"testval1"});
#查看分片情况如下，部分无关信息省掉了
db.table1.stats();

{
        "sharded" : true,
        "ns" : "testdb.table1",
        "count" : 100000,
        "numExtents" : 13,
        "size" : 5600000,
        "storageSize" : 22372352,
        "totalIndexSize" : 6213760,
        "indexSizes" : {
                "_id_" : 3335808,
                "id_1" : 2877952
        },
        "avgObjSize" : 56,
        "nindexes" : 2,
        "nchunks" : 3,
        "shards" : {
                "shard1" : {
                        "ns" : "testdb.table1",
                        "count" : 42183,
                        "size" : 0,
                        ...
                        "ok" : 1
                },
                "shard2" : {
                        "ns" : "testdb.table1",
                        "count" : 38937,
                        "size" : 2180472,
                        ...
                        "ok" : 1
                },
                "shard3" : {
                        "ns" : "testdb.table1",
                        "count" :18880,
                        "size" : 3419528,
                        ...
                        "ok" : 1
                }
        },
        "ok" : 1
}
可以看到数据分到3个分片，各自分片数量为： shard1 “count” : 42183，shard2 “count” : 38937，shard3 “count” : 18880。已经成功了！

后期运维
启动关闭
mongodb的启动顺序是，先启动配置服务器，在启动分片，最后启动mongos.

mongod -f /usr/local/mongodb/conf/config.conf
mongod -f /usr/local/mongodb/conf/shard1.conf
mongod -f /usr/local/mongodb/conf/shard2.conf
mongod -f /usr/local/mongodb/conf/shard3.conf
mongod -f /usr/local/mongodb/conf/mongos.conf
关闭时，直接killall杀掉所有进程

killall mongod
killall mongos
参考：

搭建高可用mongodb集群（四）—— 分片
MongoDB3.4副本集分片集群搭建
Mongodb高可用集群（四）——分片


作者：纯洁的微笑 
出处：www.ityouknow.com 
本文版权归作者和博客园共有，欢迎转载，但未经作者同意必须保留此段声明，且在文章页面明显位置给出原文连接，否则保留追究法律责任的权利。 

本文如对您有帮助，还请多帮 【推荐】 下此文。 
如果喜欢我的文章，请关注我的公众号
分类: 大数据
好文要顶 关注我 收藏该文    
5 0
« 上一篇：HBase shell 命令介绍
» 下一篇：千里追踪博客之殇
posted @ 2017-08-11 09:08 纯洁的微笑 阅读(3488) 评论(8) 编辑 收藏

   #1楼 2017-08-12 11:31 码上猿梦  
正在学Mongo,
支持(0)反对(0)
   #2楼 2017-08-28 17:43 代码大湿  
Error parsing INI config file: unrecognised option 'configdb'
支持(0)反对(0)
   #3楼 2017-10-16 13:53 喵小攻  
你好，求问下，我按照你说的方式进行了集群部署，但是我通过mongos 进行50我条数据，批量数据插入的时候，需要10分钟
支持(0)反对(0)
   #4楼[楼主] 2017-10-16 14:01 纯洁的微笑  
@ 喵小攻
性能要看很多的因素，但是50条十分钟确实太夸张了、。
支持(0)反对(0)
   #5楼 2017-10-18 09:18 喵小攻  
@ 纯洁的微笑 打错字了，是50万条
支持(0)反对(0)
   #6楼 2017-10-18 14:36 supp  
我的一步步完全按照你的步骤搭建的，到下面这一步
for (var i = 1; i <= 100000; i++)
插入数据，测试分片的时候，总是分到1个片上，而且数据也没插入那么多
mongos> for (var i=1;i<=100000; i++);
mongos> db.table1.save({id:i,"test1":"testval1"});
WriteResult({ "nInserted" : 1 })
mongos> db.table1.stats();
{
"sharded" : true,
"capped" : false,
"ns" : "testdb.table1",
"count" : 7,
"size" : 378,
"storageSize" : 36864,
"totalIndexSize" : 73728,
"indexSizes" : {
"_id_" : 36864,
"id_1" : 36864
},
"avgObjSize" : 54,
"nindexes" : 2,
"nchunks" : 1,
"shards" : {
"shard3" : {
"ns" : "testdb.table1",
"size" : 378,
"count" : 7,
"avgObjSize" : 54,
"storageSize" : 36864,
"capped" : false,
"wiredTiger" : {
"metadata" : {
"formatVersion" : 1
},
支持(1)反对(0)
   #7楼 2017-10-18 14:37 supp  
mongo完全是个小白 见笑了
支持(0)反对(0)
   #8楼 2017-12-14 16:29 showdbs  
@ supp
我也遇到过这个情况。这是片键设置的问题。 首先 mongdb并不会主动去分片，这需要你去手动设置。 所以你会看到如下的命令
db.runCommand( { enablesharding :"testdb"}); #这个命令是说testdb这个库启用分片
db.runCommand( { shardcollection : "testdb.table1",key : {id: 1} } ) #这个命令是说对testdb下的table1 进行分片存储。片键是id 分片方式是1 

我并不知道 1 这个分片方式是什么算法。因为我在这里用的是hashed（哈希）的分片方式: db.runCommand( { shardcollection : "testdb.table1",key : {id: "hashed"} } )
这样就可以了，hashed算法会平均的将你的数据放到各个分片。

值得注意的是 以上的设置 需要在 admin库中实现。而执行插入命令时 做好切换到testdb，即：use testdb
支持(1)反对(0)
注册用户登录后才能发表评论，请 登录 或 注册，访问网站首页。
公告
Fork me on GitHub
微信公众号：纯洁的微笑


导航：
   关于我

   文章索引

   我的知乎

   获取十套精选1000G架构师资料

   交流群：144304696

昵称：纯洁的微笑
园龄：6年5个月
荣誉：推荐博客
粉丝：1721
关注：0
+加关注
随笔分类(107)
drools(1)
fastdfs(3)
java(16)
PHP(1)
python(1)
springboot(22)
springcloud(15)
spring系列(5)
大数据(5)
其它(10)
前端(2)
生活杂谈(12)
系统架构(14)
友情链接
Spring Cloud 中文索引
Spring Boot 中文导航
程序员的导航
个人博客
我的知乎
云收藏-让收藏更简单
积分与排名
积分 -	244517
排名 -	855
最新评论
1. Re:springboot2.0(一)：【重磅】Spring Boot 2.0权威发布
我也想写一个springboot的实战系列，在看你的文章。
--涵s
2. Re:springboot2.0(一)：【重磅】Spring Boot 2.0权威发布
大牛真快,期待第二篇
--幕三少
3. Re:springcloud(九)：配置中心和消息总线（配置中心终结版）
localhost:8001/bus/refresh 访问不到，怎么回事？
--Halower
阅读排行榜
1. spring boot(一)：入门篇(146450)
2. spring boot(三)：Spring Boot中Redis的使用(92692)
3. spring boot(四)：thymeleaf使用详解(65346)
4. spring boot(五)：spring data jpa的使用(60237)
5. spring boot(二)：web综合开发(40942)
6. jvm系列(一):java类的加载机制(37593)
7. jvm系列(三):java GC算法 垃圾收集器(27369)
8. spring boot(七)：springboot+mybatis多数据源最简解决方案(22841)
9. 从零到百亿互联网金融架构发展史(22125)
10. springboot(十一)：Spring boot中mongodb的使用(20949)
11. springboot(八)：RabbitMQ详解(17295)
12. spring 多数据源一致性事务方案(16753)
13. spring boot(六)：如何优雅的使用mybatis(16201)
14. 六年程序生涯(15271)
15. jvm系列(二):JVM内存结构(15261)
16. springcloud(一)：大话Spring Cloud(15000)
17. Spring Cloud在国内中小型公司能用起来吗？(14996)
18. 一次生产事故的优化经历(14612)
19. 你看那个人他像一条狗(14577)
20. spring boot 实战：我们的第一款开源软件(14019)
21. springcloud(十)：服务网关zuul(12409)
22. jvm系列(五):tomcat性能调优和性能监控（visualvm）(10912)
23. 一次dns缓存引发的惨案(10248)
24. 程序员该用哪种姿势来理财(10230)
25. springcloud(六)：配置中心git示例(9515)
26. 百亿互金平台救火故事(9457)
27. springcloud(九)：配置中心和消息总线（配置中心终结版）(8998)
28. jvm系列(四):jvm调优-命令大全（jps jstat jmap jhat jstack jinfo）(8467)
29. 中小型互联网公司微服务实践-经验和教训(8121)
30. 思维的局限(8026)
评论排行榜
1. 六年程序生涯(183)
2. 给你1000万你可以把生活过的更好吗？(121)
3. 你看那个人他像一条狗(117)
4. 从零到百亿互联网金融架构发展史(108)
5. 一次生产事故的优化经历(84)
6. 那些年，我们租过的房子(81)
7. 思维的局限(74)
8. 百亿互金平台救火故事(69)
9. 程序员该用哪种姿势来理财(63)
10. 一次dns缓存引发的惨案(46)
11. Spring Cloud在国内中小型公司能用起来吗？(46)
12. spring boot(一)：入门篇(42)
13. spring boot 实战：我们的第一款开源软件(36)
14. 中小型互联网公司微服务实践-经验和教训(33)
15. 高中毕业，我想去看看-屌丝程序员的逆袭之旅(33)
16. 程序员和烟民(26)
17. 百亿互金平台技术栈大起底(23)
18. 2016颠倒梦想,2017静心前行(22)
19. 技术博客那些事儿(20)
20. spring boot(七)：springboot+mybatis多数据源最简解决方案(16)
21. 编程科普书籍推荐(15)
22. spring boot(三)：Spring Boot中Redis的使用(15)
23. jvm系列(一):java类的加载机制(14)
24. 我开通了微信公众号(12)
25. spring boot(六)：如何优雅的使用mybatis(12)
26. 阿里Dubbo疯狂更新，关Spring Cloud什么事？(12)
27. springboot(十四)：springboot整合shiro-登录认证和权限管理(11)
28. 从架构演进的角度聊聊Spring Cloud都做了些什么？(10)
29. python3爬取1024图片(10)
30. jvm系列(二):JVM内存结构(10)
推荐排行榜
1. 从零到百亿互联网金融架构发展史(215)
2. 你看那个人他像一条狗(158)
3. 六年程序生涯(128)
4. 一次生产事故的优化经历(124)
5. spring boot(一)：入门篇(96)
6. 百亿互金平台救火故事(88)
7. 思维的局限(84)
8. Spring Cloud在国内中小型公司能用起来吗？(80)
9. jvm系列(一):java类的加载机制(76)
10. 中小型互联网公司微服务实践-经验和教训(60)
11. 一次dns缓存引发的惨案(59)
12. 那些年，我们租过的房子(48)
13. 给你1000万你可以把生活过的更好吗？(43)
14. spring boot(二)：web综合开发(38)
15. 阿里Dubbo疯狂更新，关Spring Cloud什么事？(37)
16. 程序员该用哪种姿势来理财(31)
17. spring boot(三)：Spring Boot中Redis的使用(27)
18. jvm系列(二):JVM内存结构(27)
19. 2016颠倒梦想,2017静心前行(26)
20. 百亿互金平台技术栈大起底(25)
21. jvm系列(八):jvm知识点总览(22)
22. jvm系列(三):java GC算法 垃圾收集器(22)
23. spring boot 实战：我们的第一款开源软件(22)
24. springboot(八)：RabbitMQ详解(20)
25. 技术博客那些事儿(20)
26. 编程科普书籍推荐(19)
27. spring boot(五)：spring data jpa的使用(18)
28. spring boot(四)：thymeleaf使用详解(18)
29. jvm系列(四):jvm调优-命令大全（jps jstat jmap jhat jstack jinfo）(17)
30. spring boot(六)：如何优雅的使用mybatis(16)
Copyright ©2018 纯洁的微笑