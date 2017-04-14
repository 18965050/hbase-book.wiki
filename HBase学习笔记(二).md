## Installation

### quick start
- 下载HBase bin安装包(这里我使用的是hbase-1.0.3-bin.tar.gz),并解压缩
- 设置`$HBASE_HOME`环境变量, 并添加`${HBASE_HOME}/bin`路径到`$PATH`环境变量中
- 编辑`${HBASE_HOME}/conf/hbase-site.xml`配置文件,修改为如下内容

	```xml
	<configuration>
	    <property>
	        <name>hbase.rootdir</name>
	        <value>file:////home/hbase</value>
	    </property>
	
	    <property>
	        <name>hbase.zookeeper.property.dataDir</name>
	        <value>file:////home/zookeeper</value>
	    </property>
	
	</configuration>
	```
- 运行, 测试, 关闭

	```shell
	start-hbase.sh	#启动
	hbase shell		#进入client shell
	status			#查看状态
	create 'testtable', 'colfam1'	#创建表
	list			#列表table
	put 'testtable', 'myrow-1', 'colfam1:q1', 'value-1'		#插入数据
	put 'testtable', 'myrow-2', 'colfam1:q2', 'value-2'		#插入数据
	put 'testtable', 'myrow-2', 'colfam1:q3', 'value-3'		#插入数据
	scan 'testtable'	#扫描表数据
	get 'testtable', 'myrow-1'	#获取testtable中rowkey为myrow-1的数据
	delete 'testtable', 'myrow-2', 'colfam1:q2'	#删除数据
	scan 'testtable'	# 现在数据只有两条
	disable 'testtable'	# disable 表.激活和使用enable命令
	drop 'testtable'	# 删除表
	exit				#退出client shell
	stop-hbase.sh	#停止hbase
	```

### 伪集群模式
HBase支持多种文件系统, 包括Local, HDFS, S3等文件系统. 这里, 以HDFS文件系统说明.
- 启动Hadoop HDFS.修改hadoop配置文件 core-site.xml:
	```xml
	<configuration>
	      <property>
	              <name>fs.defaultFS</name>
	              <value>hdfs://localhost:9000/</value>
	      </property>
	</configuration>
	```

	运行命令`start-dfs.sh`启动

- 修改HBase配置文件hbase-site.xml
	```xml
	<configuration>
	    <property>
	        <name>hbase.rootdir</name>
	        <value>hdfs://localhost:9000/hbase</value>
	    </property>
	
	    <property>
	        <name>dfs.replication</name>
	        <value>1</value>
	    </property>
	
	    <property>
	        <name>hbase.cluster.distributed</name>
	        <value>true</value>
	    </property>
	
	    <property>
	        <name>hbase.zookeeper.property.dataDir</name>
	        <value>file:////home/zookeeper</value>
	    </property>
	
	</configuration>
	```

- 修改hbase-env.sh, 设置`$JAVA_HOME`
- 运行`start-hbase.sh`启动, 并查看进程, 可看到有如下进程启动
	![pseudo-distributed-processes](attachment/img/2/pseudo-distributed-processes.png)

**注意, HBase RegionServer是通过zk来管理的.如果不使用自带的zk,需要修改hbase-site.xml(配置zk参数)和hbase-env.sh(export HBASE_MANAGES_ZK=false)**

**注意2: 由于我本机搭建的HADOOP,ZOOKEEPER,HBASE都是在虚拟机中进行的, 需要注意虚拟机中/etc/hosts不能配置localhost. 否则ZOOKEEPER会认定HBase的RegionServer地址为localhost, 这样返回给windows的HBase server地址为localhost,会导致连接不上(这个问题定位了将近一天时间, 非常郁闷)**

**注意3: HBase和HADOOP是紧密相关的. 如果HBase使用local filesystem,而不是HDFS, 则client 应用调试不起来**
