**登录**

#redis-cli -c -p 7000

停止

redis-cli  -c -p 7000

执行

shutdown

```
redis-server /export/home/cloud/redis-cluster/7000/redis-7000.conf > /export/home/cloud/redislog/redis-7000.log 2>&1 &  

redis-server /export/home/cloud/redis-cluster/7001/redis-7001.conf > /export/home/cloud/redislog/redis-7001.log 2>&1 &

redis-server /export/home/cloud/redis-cluster/6379/redis.conf > /export/home/cloud/redislog/redis-6379.log 2>&1 &
```


**查看集群信息**

127.0.0.1:7000>  cluster info

cluster_state:ok

cluster_slots_assigned:16384

cluster_slots_ok:16384

cluster_slots_pfail:0

cluster_slots_fail:0

cluster_known_nodes:6

cluster_size:3

cluster_current_epoch:12

cluster_my_epoch:12

cluster_stats_messages_sent:6625988

cluster_stats_messages_received:6618877

**执行清楚所有数据**

127.0.0.1:7000> FLUSHALL

**查看集群信息** 在32机器集群的安装的主机器。

/usr/local/redis-3.2.3/src/./redis-trib.rb info 127.0.0.1:7001


**三、添加新节点到集群**

根据新添的节点种类，需要用2种方法来将新节点添加到集群。

1：若添加的新节点是一个master，那么我们需要创建一个空节点，然后将某些哈希桶移动到这个空节点里面。

2：若要添加的新节点是slave，那么我们将这个新节点设置为集群中某个节点的复制品。

添加主节点master

     创建一个port6305的新节点（使用的配置文件与之前一样）并启动。


在新节点查看集群状态--添加前
127.0.0.1:7000> cluster nodes
0b26a1a5a790582b103530ae41003d6478d11ea8 :7000 myself,master - 0 0 0 connected

```
     执行命令 
./redis-trib.rb add-node 10.164.197.33:7000 10.164.197.32:7000
将新节点添加到集群里面。
```

```
[cloud@pgwsrv01 ~]$ ./redis-trib.rb add-node 10.164.197.33:7000 10.164.197.32:7000
-bash: ./redis-trib.rb: No such file or directory
[cloud@pgwsrv01 ~]$ /usr/local/redis-3.2.3/src/./redis-trib.rb add-node 10.164.197.33:7000 10.164.197.32:7000
>>> Adding node 10.164.197.33:7000 to cluster 10.164.197.32:7000
>>> Performing Cluster Check (using node 10.164.197.32:7000)
M: fb4a7b8ddcc3517f00b3f077a889f997ce521ace 10.164.197.32:7000
   slots:10923-16383 (5461 slots) master
   1 additional replica(s)
M: e4f89f70f57fd80b6a61f68237ff83fd97667ceb 10.164.197.34:7001
   slots:5461-10922 (5462 slots) master
   0 additional replica(s)
S: b256f2d11156d32575c1c51c41d46ac9247dafc8 10.164.197.32:7001
   slots: (0 slots) slave
   replicates fb4a7b8ddcc3517f00b3f077a889f997ce521ace
M: 5d890728294f94d3179df28980f1cff8550d3566 10.164.197.34:7000
   slots:0-5460 (5461 slots) master
   0 additional replica(s)
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.
>>> Send CLUSTER MEET to node 10.164.197.33:7000 to make it join the cluster.
[OK] New node added correctly.
```


在新节点查看集群状态--添加后
```
127.0.0.1:7000> cluster nodes
0b26a1a5a790582b103530ae41003d6478d11ea8 :7000 myself,master - 0 0 0 connected
127.0.0.1:7000> cluster nodes
b256f2d11156d32575c1c51c41d46ac9247dafc8 10.164.197.32:7001 slave fb4a7b8ddcc3517f00b3f077a889f997ce521ace 0 1509086235092 1 connected
0b26a1a5a790582b103530ae41003d6478d11ea8 10.164.197.33:7000 myself,master - 0 0 0 connected
fb4a7b8ddcc3517f00b3f077a889f997ce521ace 10.164.197.32:7000 master - 0 1509086234088 1 connected 10923-16383
5d890728294f94d3179df28980f1cff8550d3566 10.164.197.34:7000 master - 0 1509086233085 9 connected 0-5460
e4f89f70f57fd80b6a61f68237ff83fd97667ceb 10.164.197.34:7001 master - 0 1509086230077 10 connected 5461-10922
127.0.0.1:7000> 
```

错误解决：

1. cluster is down

程序偶然性爆出cluster is down

修复集群

./redis-trib.rb fix 127.0.0.1:7000


**丢数据性解决（重新建立集群）**


cloud用户登录

停止所有redis进程

删除redis-cluster/7000 redis-cluster/7001文件夹下文件redis-7000.conf文件万万不能删

各个机器分别执行。

```
cd redis-cluster/7000

redis-server /export/home/cloud/redis-cluster/7000/redis-7000.conf > /export/home/cloud/redislog/redis-7000.log 2>&1 &  

cd redis-cluster/7001

redis-server /export/home/cloud/redis-cluster/7001/redis-7001.conf > /export/home/cloud/redislog/redis-7001.log 2>&1 &
```

由于删除了数据文件，之前的集群配置丢失

因此重新建立集群

执行

`/usr/local/redis-3.2.3/src/./redis-trib.rb  create --replicas 1 10.164.197.32:7000  10.164.197.33:7000 10.164.197.34:7000  10.164.197.34:7001 10.164.197.32:7001 10.164.197.33:7001`
