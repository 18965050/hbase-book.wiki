## 高级API使用

### Filter
Filter做的是server端的过滤, 而不是client端的过滤
- Comparison Filters: RowFilter,FamilyFilter,QualifierFilter,ValueFilter,DependentColumnFilter(允许用户指定一个参考列或引用列来过滤其他列的过滤器，过滤的原则是基于参考列的时间戳来进行筛选)
- Dedicated Filters: PrefixFilter(rowkey前缀匹配),PageFilter,KeyOnlyFilter...
- Decorating Filters: SkipFilter(过滤掉整个row),WhileMatchFilter
- FilterList: FilterList有两个Filter组合条件:`FilterList.Opeartor.MUST_PASS_ALL`和`FilterList.Opeartor.MUST_PASS_ONE`
- CustomFilter: 自定义的Filter加载有两种方式, 静态方式(将jar包放入HBASE_CLASSPATH中)和动态方式(将jar放入`hbase.local.dir`路径下, 其会自动加载到HDFS中)

![filter-summary-1](attachment/img/4/filter-summary-1.png)
![filter-summary-2](attachment/img/4/filter-summary-2.png)

### Counter
Counter其实就是个特殊的Column, 里面存放的值为Long类型
```shell
create 'counters', 'daily', 'weekly', 'monthly'
incr 'counters', '20150101', 'daily:hits', 1
incr 'counters', '20150101', 'daily:hits', 1
get_counter 'counters', '20150101', 'daily:hits'	# COUNTER VALUE = 2

# 注意, Counter存放的是Long值, 因此下面是错误的:
put 'counters', '20150101', 'daily:clicks', '1'
incr 'counters', '20110101', 'daily:clicks', 1	#put放置的是字符串, 因此不能使用incr命令

incr 'counters', '20150101', 'daily:hits'	#相当于+1
incr 'counters', '20150101', 'daily:hits', 0	#相当于查询当前值
incr 'counters', '20150101', 'daily:hits', -1 # -1
```

- single counter: 例子参考`IncrementSingleExample`
- multi counter: 例子参考`IncrementMultipleExample`

### coprocessor
HBase作为列族数据库最经常被人诟病的特性包括：无法轻易建立“二级索引”，难以执行求和、计数、排序等操作。比如，在旧版本的(<0.92)Hbase中，统计数据表的总行数，需要使用Counter方法，执行一次MapReduce Job才能得到。虽然HBase在数据存储层中集成了MapReduce，能够有效用于数据表的分布式计算。然而在很多情况下，做一些简单的相加或者聚合计算的时候，如果直接将计算过程放置在server端，能够减少通讯开销，从而获得很好的性能提升。于是，HBase在0.92之后引入了协处理器(coprocessors)，实现一些激动人心的新特性：能够轻易建立二次索引、复杂过滤器(谓词下推)以及访问控制等。

协处理器分为两类: 系统协处理器可以全局导入region server上的所有数据表，表协处理器即是用户可以指定一张表使用协处理器。协处理器框架为了更好支持其行为的灵活性，提供了两个不同方面的插件。一个是观察者（observer），类似于关系数据库的触发器。另一个是终端(endpoint)，动态的终端有点像存储过程。

#### 加载
以Observer举例,加载步骤如下:
- 编写自定义的Observer
- 停止HBase, 修改配置文件hbase-site.xml
	```xml
    <property>
        <name>hbase.coprocessor.user.region.classes</name>
        <value>coprocessor.RegionObserverExample</value>
    </property>

    <property>
        <name>hbase.coprocessor.abortonerror</name>
        <value>true</value> <!--coprocessor异常情况下是否abort server-->
    </property>
	```
- 将自定义的Observer打包为jar, 可以放在${HBASE_HOME}/lib 目录下
- 重启HBase
- client加载. 加载有两种方式: 通过`HTableDescriptor.setValue()`或`HTableDescriptor.addCoprocessor()`.具体的例子可以参考`LoadWithTableDescriptorExample.java`和`LoadWithTableDescriptorExample2.java`.(**注意两种方式都有些细节,具体可参考P292~P295**). 

当然, 也可以通过shell加载:
```shell
alter 'testtable', 'coprocessor' => 'file:////opt/software/hbase-1.3.0/lib/hbase-book-ch04-2.0.jar|coprocessor.RegionObserverExample|'		#加载

 describe 'testtable'		#查看

alter 'testtable', METHOD=>'table_att_unset',NAME => 'coprocessor$1'		#删除
```

#### EndPoint
Endpoint 协处理器类似传统数据库中的存储过程，客户端可以调用这些 Endpoint 协处理器执行一段 Server 端代码，并将 Server 端代码的结果返回给客户端进一步处理，最常见的用法就是进行聚集操作。

#### Observer
这种协处理器类似于传统数据库中的触发器，当发生某些事件的时候这类协处理器会被 Server 端调用。Observer Coprocessor 就是一些散布在 HBase Server 端代码中的 hook 钩子，在固定的事件发生时被调用

- RegionObserver: Provides hooks for data manipulation events, Get, Put, Delete, Scan, and so on. There is an instance of a RegionObserver coprocessor .for every table region and the scope of the observations they can make is constrained to that region.
- MasterObserver: Provides hooks for DDL-type operation, i.e., create, delete, modify table, etc. The MasterObserver runs within the context of the HBase master
- RegionServerObserver:It exposes well-defined hooks that pertain　to the server functionality, that is, spanning many regions and tables. such as merge,rollback,replicate
- WALObserver: Provides hooks for write-ahead log (WAL) related operations. This is a way to observe or intercept WAL writing and reconstruction events. A WALObserver runs in the context of WAL processing. There is one such context per region server.
- BulkLoadObserver: This observer class is used during bulk loading operations, as triggered by the HBase supplied completebulkload tool, contained in the server JAR file
- EndPointObserver: for endpoint invocation