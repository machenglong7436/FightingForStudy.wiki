**1.安装包下载**

http://www.rabbitmq.com/install-generic-unix.html

下载的文件名为：rabbitmq-server-generic-unix-3.6.1.tar.xz。xz是一个使用LZMA压缩算法的无损数据压缩文件格式，是绝大数linux默认就带的一个压缩工具。其解压方式为xz -d {要解压的文件名}，解压出来是一个tar文件，我就可以用tar文件的解压方法tar -xvf {解压出来的tar文件名}。

rabbitmq 安装至cloud用户

**2.erlang下载**

erlang安装至root用户

http://www.erlang.org/downloads

tp_src_19.2.1.tar.gz，我们用tar -zxvf解压就可以了

安装前检测

cd otp_src_19.2

./configure --prefix=/usr/local/bin/erlang --without-javac

，该命令可能会出现很多错误，基本都缺少相关的依赖，下面会列出具体的错误描述和解决方法。

错误1：
  	
```
Ignoring the --cache-file argument since it can cause the system to be erroneously configured
Disabling caching
checking build system type... x86_64-unknown-linux-gnu
checking host system type... x86_64-unknown-linux-gnu
checking for gcc... no
checking for cc... no
checking for cc... no
checking for cl... no
configure: error: no acceptable C compiler found in $PATH
See `config.log' for more details.
```

原因：缺少GCC编译器。解决方法：
  	
yum install -y gcc-c++

错误2：
```
checking for tgetent in -ltinfo... no
checking for tgetent in -lncurses... no
checking for tgetent in -lcurses... no
checking for tgetent in -ltermcap... no
checking for tgetent in -ltermlib... no
configure: error: No curses library functions found
configure: error: /bin/sh '/software/otp_src_18.2.1/erts/configure' failed for erts
```

原因：未安装curses。解决方法：
  	
yum -y install ncurses-devel

错误3：

```
crypto         : No usable OpenSSL found
jinterface     : Java compiler disabled by user
odbc           : ODBC library - link check failed
ssh            : No usable OpenSSL found
ssl            : No usable OpenSSL found

```
原因：缺少OpenSSL。解决方法：
  	
yum install openssl-devel

> 通常情况执行yum install openssl-devel就ok了，生产环境在安装是系统自带了opensll-1.0.2的最新版本由于不兼容于是如下操作
> 
> 查看openssl版本 openssl -version
> 
> 1、下载openssl源码
> 
>     wget http://www.openssl.org/source/openssl-1.0.1f.tar.gz
> 
>     tar zxvf openssl-1.0.1f.tar.gz
> 
> 2、进入源码目录，如果不是新下载解压的目录，而且以前有编译安装过的，进入目录后执行make clean以确保能重新编译
> 
>     cd openssl-1.0.1f
> 
> 3、为了不要和已安装的openssl混淆，这里指定一个新的安装目录
> 
>     ./config --prefix=/opt/ssl 
> 
> 4、config之后，会生成Makefile，打开Makefile找到gcc，在CFLAG参数列表里加上-fPIC
> 
>     vim Makefile
> 
> ```
> CC= gcc    
> CFLAG= -fPIC -DOPENSSL_THREADS -D_REENTRANT -DDSO_DLFCN -DHAVE_DLFCN_H -Wa,--noexecstack -m64 -DL_ENDIAN -DTERMIO -O3 -Wall -DOPENSSL_IA32_SSE2 -DOPENSSL_BN_ASM_MONT -DOPENSSL_BN_ASM_MONT5 -DOPENSSL_BN_ASM_GF2m -DSHA1_ASM -DSHA256_ASM -DSHA512_ASM -DMD5_ASM -DAES_ASM -DVPAES_ASM -DBSAES_ASM -DWHIRLPOOL_ASM -DGHASH_ASM   
> ```
> 
> 5、编译并安装
> 
>     make && make install
如果是openssl版本冲突需要执行

将原来的检查命令

./configure --prefix=/usr/local/bin/erlang --without-javac

改为

./configure --with-ssl=/opt/ssl/ --prefix=/usr/local/bin/erlang  --without-javac


错误4：

jinterface     : Java compiler disabled by user

odbc           : ODBC library - link check failed

原因：缺少ODBC  library。解决方法：
  	
yum install unixODBC-devel

重新检测显示如下标识正确

![image](/uploads/4a0b90082f0bf731c91eab87dbe77847/image.png)

**安装**

 最后运行

make && make install

命令，运行完之后，在/usr/local/bin下面就有erlang文件夹了。我们先把RabbitMQ和Erlang的可执行文件的路径加入path中，以便在任何地方都可以执行。这里我们直接改/etc/profile文件，以便对所有用户起作用。在profile适当的位置加入：
 
`export PATH=$PATH:/usr/local/bin/erlang/bin:/export/home/cloud/rabbitmq_server-3.6.6/sbin`

配完后输入

source /etc/profile

让配置起作用，然后输入erl，如果出现以下画面则说明安装成功。


启用web管理

./rabbitmq-plugins enable rabbitmq_management



9月30号封板机器被重启，解决rabbitmq如下

首先rabbitmq启动要用cloud用户，用root会因为cookie问题集群状态失败。
问题描述，误使用root启动后
执行 rabbitmqctl cluster_status 会提示节点down 原因是cookie不一致
```
 rabbitmqctl cluster_status
Cluster status of node rabbit@topgwsrv01 ...
Error: unable to connect to node rabbit@topgwsrv01: nodedown

DIAGNOSTICS
===========

attempted to contact: [rabbit@topgwsrv01]

rabbit@topgwsrv01:
  * connected to epmd (port 4369) on topgwsrv01
  * epmd reports: node 'rabbit' not running at all
                  no other nodes on topgwsrv01
  * suggestion: start the node

current node details:
- node name: 'rabbitmq-cli-56@topgwsrv01'
- home dir: /root
- cookie hash: UxHBHxZojKVWd+fA8wf6ZQ==
```



如果用root启动过首先到删除集群

> [root@topgwsrv02 ~]# cd /export/home/cloud/rabbitmq_server-3.6.6/var/lib/rabbitmq/mnesia
> [root@topgwsrv02 mnesia]# ls
> rabbit@topgwsrv02  rabbit@topgwsrv02.pid  rabbit@topgwsrv02-plugins-expand
> [root@topgwsrv02 mnesia]# rm -rf rabbit\@topgwsrv02
> [root@topgwsrv02 mnesia]# rm -rf rabbit\@topgwsrv02-plugins-expand/

然后重新配置集群

封板环境37为主节点

到34和36机器执行

```
[cloud@topgwsrv01 ~]$ rabbitmqctl stop_app
Stopping node rabbit@topgwsrv01 ...
[cloud@topgwsrv01 ~]$ rabbitmqctl reset
Resetting node rabbit@topgwsrv01 ...
[cloud@topgwsrv01 ~]$ rabbitmqctl join_cluster --ram rabbit@topgwsrv02
Clustering node rabbit@topgwsrv01 with rabbit@topgwsrv02 ...
[cloud@topgwsrv01 ~]$ rabbitmqctl start_app
Starting node rabbit@topgwsrv01 ...
```

重新查看集群状态

```
[cloud@topgwsrv01 ~]$ rabbitmqctl cluster_status
Cluster status of node rabbit@topgwsrv01 ...
[{nodes,[{disc,[rabbit@topgwsrv01]}]},
 {running_nodes,[rabbit@topgwsrv01]},
 {cluster_name,<<"rabbit@topgwsrv01">>},
 {partitions,[]},
 {alarms,[{rabbit@topgwsrv01,[]}]}]
```
