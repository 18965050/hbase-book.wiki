## 基本API使用

### 基本操作类型
![basic-datacentric-type](attachment/img/3/basic-datacentric-type.png)

他们之间的类层次结构为:
![class-hierarchy](attachment/img/3/class-hierarchy.png)

### Durability, Consistency, and Isolation

Durability: 关于写一致性的. 用于`Mutation.setDurability()`和`Mutation.getDurability()`
![durability](attachment/img/3/durability.png)

Consistency: 关于读一致性的.用于`Query.setConsistency()`和`Query.getConsistency()`
![consistency](attachment/img/3/consistency.png)
表示读是从写的server还是从副本server获取数据的. 从副本server获取数据, 数据可能不是最新的数据, 但保证写入数据的顺序不变

Isolation: 关于数据隔离级别. 用于`Query.setIsolationLevel()`和`Query.getIsolationLevel()`
![isolation](attachment/img/3/isolation.png)

### 数据的版本
请看下面的一个例子:
```shell
create 'test', { NAME => 'cf1', VERSIONS =>3}	#创建table, 注意version设置为3
put 'test', 'row1', 'cf1', 'val1'
put 'test', 'row1', 'cf1', 'val2'
scan 'test'		# 只显示一条数据, 因为数据2覆盖了数据1
scan 'test', { VERSIONS => 3 }	#两条数据都显示了
```

### CRUD

#### Put
- single put: 例子参考`PutExample.java`
- client side write buffer: 单次更新或插入对于大量数据的操作性能很差, 这时候可以考虑BufferedMutator, 其可以通过`Connection.getBufferedMutator(TableName tableName)`或`Connection.getBufferedMutator(BufferedMutatorParams params)`获取, 大小默认为`hbase-default.xml中base.client.write.buffer的配置值(2MB), 不能配置大于hbase.client.keyvalue.maxsize的值`. 例子参考`BufferedMutatorExample.java`
BufferedMutator在flush的时候, 会自动进行排序和分组到对应的RegionServer上.
- list put: 例子参考`PutListExample.java`
- checkAndPut: 例子参考`CheckAndPutExample.java`

#### Get
- single Get: 例子参考`GetExample.java`. Get支持流式方式, 例子参考`GetFluentExample.java`
- setCheckExistenceOnly: 并不用于实际的检索数据, 而是判断数据是否存在. 例子`GetCheckExistenceExample.java`
- setClosestRowBefore: 当一条记录不存在时,用于获取此记录之前的记录, 如果记录存在, 返回整个row. 例子参考`GetClosestRowBeforeExample`
- setMaxResultsPerColumnFamily,setRowOffsetPerColumnFamily: 设置ColumnFamily每次返回的最多cell数(考虑version)和跳过的cell数. 例子`GetMaxResultsRowOffsetExample1`
- list get: 例子参考`GetListExample.java`

#### Delete
- single delete: 例子参考`DeleteExample.java`
- list delete: 例子参考`DeleteListExample.java`
- checkAndDelete

#### Append
Append对于已经存在的Cell数据做追加操作, 否则做插入操作, 参考`AppendExample.java`

#### Mutate

### Batch
HBase的Table对象提供了批次处理的能力: `Table.batch()`和`Table.batchCallback()`. batchCallBack可对一个批次中的每个操作及时进行回调处理, 而不是像batch需要等待所有操作完成才将结果放入Result中. 例子参考`BatchExample.java,BatchCallbackExample.java`


### Scan
Scan的一些重要方法:
- addFamily,addColumn,setTimeStamp,setTimeRange,setMaxVersion等: 缩小检索范围
- setReversed: 正常情况下, scan结果是按rowkey降序排序的,这对于查询一个范围的数据会很别扭. 比如startRow为20, endRow为10,查询的是(10,20]之间的数据.设置此方法可以返回升序的结果
- setRaw, setSmall: 返回包括逻辑删除的数据, 返回小部分数据(一般64k)
- setCache, setBatch: 默认情况下, 每次scan迭代返回的row数据条数可在server端`hbase.client.scanner.caching`参数进行配置,此参数也可通过setCache来设置.setBatch是用于设置cell的批次数 
- setMaxResultsPerColumnFamily,setRowOffsetPerColumnFamily: 设置单个row单个ColumnFamily返回的最大记录数和跳过的记录数
- setLoadColumnFamiliesOnDemand: 
- setScanMetricsEnabled: 是否开启Scan的统计功能.开启后可通过`Scan.getScanMetrics()`获取ScanMetrics对象

scan的时候, server端会锁住相应的数据, 可配置超时时间`hbase.client.scanner.timeout.period`来释放scanner锁
