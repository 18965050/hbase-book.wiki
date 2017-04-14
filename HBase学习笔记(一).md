## 介绍
HBase的数据结构分为Namespace->Table->Row->Column->Cell,要获取一个数据, 其流程为
(Table, RowKey, Family, Column, Timestamp) → Value.如果用Java来表示, 可表示为:
```java
/*Table*/ SortedMap< /*Row*/ RowKey, /*Column Family*/ List< /*Column*/ SortedMap<Column, /*Cell*/ List<Value, Timestamp>>>>
```

我们可以看个形象的例子:
![data-storage-example](attachment/img/1/data-storage-example.png)

### sharding
HBase中负载均衡和扩展单元称之为region, 类似于关系型数据库中的range partiton.region由region server管理.一个模型图如下:
![region-example](attachment/img/1/region-example.png)

### 存储
HBase存储文件被称为HFile,里面放的是排序且不可变的KV数据,存储在HDFS中.每个HFile都有个index文件
数据更新时, 先写入commitLog中(在HBase称之为WAL:write ahead log), 再写入内存中. 当内存满时, 就会flush到HFile中. 由于在内存中的数据是已经经过排序的, 因此在写入HFile中不需要再排序了. 
存储在HFile中的数据是不可变的, 因此删除数据不会实际的删除, 而是通过设置墓碑标记(tombstone marker)来实现. 
HFile的压缩分为Minor Compaction和Major Compaction.前者将小的HFile文件合并为大的HFile文件, 后者则在Comlumn Family内将一个region变为一个新的region时, 重写所有的文件, 此时会将有墓碑标记的数据删除. 

HBase的组成部分包括:
![hbase-component](attachment/img/1/hbase-component.png)