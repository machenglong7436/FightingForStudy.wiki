1.故障1，rabbit mq 宿主机器重启，启动是错误使用root账号启动mq,导致原来rabbit mq实例文件被覆盖，换回原cloud用户启动，集群无法加入。

**解决方案如下：**

采取集群重启重新配置集群的方式

step 1 : 停止rabbit mq服务

```
rabbitmqctl stop

注意rabbitmqctl stop 跟rabbitmqctl stop_app的区别
```

step 2: 使用detached参数独立运行

pgwsrv03

```
[cloud@pgwsrv03 mnesia]$ rabbitmq-server -detached
Warning: PID file not written; -detached was passed.

```
topgwsrv01

```
[cloud@topgwsrv01 mnesia]$ rabbitmq-server -detached
Warning: PID file not written; -detached was passed.
```

topgwsrv02

```
[cloud@topgwsrv02 mnesia]$ rabbitmq-server -detached
Warning: PID file not written; -detached was passed.

```

step 3 分别查看下每个节点的集群状态

pgwsrv03
```
[cloud@pgwsrv03 mnesia]$ rabbitmqctl cluster_status
Cluster status of node rabbit@pgwsrv03 ...
[{nodes,[{disc,[rabbit@pgwsrv03]}]},
 {running_nodes,[rabbit@pgwsrv03]},
 {cluster_name,<<"rabbit@pgwsrv03">>},
 {partitions,[]},
```
topgwsrv01
```
[cloud@topgwsrv01 mnesia]$ rabbitmqctl cluster_status
Cluster status of node rabbit@topgwsrv01 ...
[{nodes,[{disc,[rabbit@topgwsrv01]}]},
 {running_nodes,[rabbit@topgwsrv01]},
 {cluster_name,<<"rabbit@topgwsrv01">>},
 {partitions,[]},
 {alarms,[{rabbit@topgwsrv01,[]}]}]
```
topgwsrv02
```
[cloud@topgwsrv02 mnesia]$ rabbitmqctl cluster_status
Cluster status of node rabbit@topgwsrv02 ...
[{nodes,[{disc,[rabbit@topgwsrv02]}]},
 {running_nodes,[rabbit@topgwsrv02]},
 {cluster_name,<<"rabbit@topgwsrv02">>},
 {partitions,[]},
 {alarms,[{rabbit@topgwsrv02,[]}]}]
```
step4：将pgwsrv03、topgwsrv01作为内存节点与topgwsrv02连接起来

分别再pgwsrv03、topgwsrv01两个内存节点执行如下命令:

首先停止内存节点的应用

pgwsrv03

`rabbitmqctl stop_app`

topgwsrv01

`rabbitmqctl stop_app`


pgwsrv03
```
[cloud@pgwsrv03 mnesia]$ rabbitmqctl join_cluster --ram rabbit@topgwsrv02
Clustering node rabbit@pgwsrv03 with rabbit@topgwsrv02 ...
[cloud@pgwsrv03 mnesia]$ rabbitmqctl start_app
Starting node rabbit@pgwsrv03 ...
```
topgwsrv01
```
[cloud@topgwsrv01 mnesia]$  rabbitmqctl join_cluster --ram rabbit@topgwsrv02
Clustering node rabbit@topgwsrv01 with rabbit@topgwsrv02 ...
[cloud@topgwsrv01 mnesia]$ rabbitmqctl start_app
Starting node rabbit@topgwsrv01 ...
```
集群建立后启动app

pgwsrv03

`rabbitmqctl stop_app`

topgwsrv01

`rabbitmqctl stop_app`

step 5集群配置完成侯再次查看集群状态：
pgwsrv03
```
[cloud@pgwsrv03 mnesia]$ rabbitmqctl cluster_status
Cluster status of node rabbit@pgwsrv03 ...
[{nodes,[{disc,[rabbit@topgwsrv02]},
         {ram,[rabbit@topgwsrv01,rabbit@pgwsrv03]}]},
 {running_nodes,[rabbit@topgwsrv01,rabbit@topgwsrv02,rabbit@pgwsrv03]},
 {cluster_name,<<"rabbit@topgwsrv02">>},
 {partitions,[]},
 {alarms,[{rabbit@topgwsrv01,[]},
          {rabbit@topgwsrv02,[]},
          {rabbit@pgwsrv03,[]}]}]
```

topgwsrv01
```
[cloud@topgwsrv01 mnesia]$ rabbitmqctl cluster_status
Cluster status of node rabbit@topgwsrv01 ...
[{nodes,[{disc,[rabbit@topgwsrv02]},
         {ram,[rabbit@topgwsrv01,rabbit@pgwsrv03]}]},
 {running_nodes,[rabbit@pgwsrv03,rabbit@topgwsrv02,rabbit@topgwsrv01]},
 {cluster_name,<<"rabbit@topgwsrv02">>},
 {partitions,[]},
 {alarms,[{rabbit@pgwsrv03,[]},
          {rabbit@topgwsrv02,[]},
          {rabbit@topgwsrv01,[]}]}]
[cloud@topgwsrv01 mnesia]$ 
```
topgwsrv02
```
[cloud@topgwsrv02 mnesia]$ rabbitmqctl cluster_status
Cluster status of node rabbit@topgwsrv02 ...
[{nodes,[{disc,[rabbit@topgwsrv02]},
         {ram,[rabbit@topgwsrv01,rabbit@pgwsrv03]}]},
 {running_nodes,[rabbit@topgwsrv01,rabbit@pgwsrv03,rabbit@topgwsrv02]},
 {cluster_name,<<"rabbit@topgwsrv02">>},
 {partitions,[]},
 {alarms,[{rabbit@topgwsrv01,[]},
          {rabbit@pgwsrv03,[]},
          {rabbit@topgwsrv02,[]}]}]
```
step 6 最后由于集群重建，用户和权限信息会情况重新创建集群信息

```
创建用户
[cloud@topgwsrv02 mnesia]$ rabbitmqctl add_user  admin admin123
Creating user "admin" ...
赋予权限
[cloud@topgwsrv02 mnesia]$ rabbitmqctl set_user_tags admin administrator
Setting tags for user "admin" to [administrator] ...

[cloud@topgwsrv02 mnesia]$ rabbitmqctl  set_permissions admin '.*' '.*' '.*'
Setting permissions for user "admin" in vhost "/" ...
```
