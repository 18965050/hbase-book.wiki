## client

### REST
可以通过如下方式,打开REST server
```shell
hbase rest start	
hbase-daemon start rest
```

REST server有如下参数配置:
![rest-param-1](attachment/img/6/rest-param-1.png)
![rest-param-2](attachment/img/6/rest-param-2.png)

REST Java API调用例子: `RestExample.java`

### Thrift
可以通过如下方式,打开Thrift server
```shell
hbase thrift start	
hbase-daemon start thrift
```

Thrift server有如下参数配置:
![thrift-param-1](attachment/img/6/thrift-param-1.png)
![thrift-param-2](attachment/img/6/thrift-param-2.png)
![thrift-param-3](attachment/img/6/thrift-param-3.png)
![thrift-param-4](attachment/img/6/thrift-param-4.png)

## Framework
### MapReduce

### Hive

### Pig

### Cascading

## Shell
```shell
hbase shell
```

debug用于将日志级别设置为DEBUG,这样在shell中命令执行时会打印更多的信息(shell日志默认级别为ERROR)
shell默认使用`${HBASE_HOME}/conf`目录下的配置文件`hbase-site.xml`, 可通过设置环境变量`${HBASE_CONF_DIR}`来指定加载目录的配置文件

shell命令分为4类:
- 引用名称: 比如对table或column名称的引用.可以是单引号(字面量引用)或双引号(会进行释义).
-  引用值
-  逗号分隔符
-  Ruby hash属性. 比如`{'key1' => 'value1', 'key2' => 'value2', ...}`


shell命令分组分类为:
![shell-groups](attachment/img/6/shell-groups.png)

#### general
![shell-general](attachment/img/6/shell-general.png)

#### configuration
![shell-configuration](attachment/img/6/shell-configuration.png)

#### namespace
![shell-namespace](attachment/img/6/shell-namespace.png)

#### ddl
![shell-ddl](attachment/img/6/shell-ddl.png)

#### dml
![shell-dml](attachment/img/6/shell-dml.png)

#### snapshot
![shell-snapshot](attachment/img/6/shell-snapshot.png)

#### tool
![shell-tool](attachment/img/6/shell-tool.png)

#### replication
![shell-replication](attachment/img/6/shell-replication.png)

#### security
![shell-security](attachment/img/6/shell-security.png)

#### visibility label
![shell-visibilitylabel](attachment/img/6/shell-visibilitylabel.png)

### WebUI
HBase master和region web server的端口号默认为16010和16030.可以通过如下方式修改:
```
hbase.master.info.port
hbase.regionserver.info.port
```

