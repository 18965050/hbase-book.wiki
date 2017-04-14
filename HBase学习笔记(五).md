## Administration

### namespace
namespace就像关系数据库中的表空间,用以界定不同的表. HBase默认有两个namespace:
- hbase: 系统表空间
- default: 默认表空间. 所有非指定的表均放入此表空间

```shell
list_namespace		# 查看表空间
list_namespace_tables 'hbase'	# 查看hbase表空间中的表
create_namespace 'booktest'		#创建表空间
create 'booktest:testtable', 'colfam1'	#在booktest表空间创建表
```

namespace在Java API中用NamespaceDescriptor构建

### Table
table在Java API中拥HTableDescriptor构建, table是不能改名字的(或可以创建一个新表并拷贝数据)

数据序列化使用的是google Protocol Buffer协议,HTableDescriptor中有一些方法和序列化对应
- toByteArray(): 发送数据是序列化
- parseFrom(): 接收数据时反序列化
- convert(): 对象和protocol 对象相互转化

#### RegionLocator
HBase的数据是保存在多个Region中的, 我们可以通过`Connection.getRegionLocator(TableName tableName)`来获取某个表的RegionLocator.通过RegionLocator可以获取具体某个Region的信息(`HRegionInfo`), 具体实例参考`ServerAndRegionNameExample.java`

#### Table的属性(HTableDescriptor)
- name
- ColumnFamily
- Maximum File Size:`getMaxFileSize()/setMaxFileSize()`. server端是由`hbase.hregion.max.filesize`配置的大小决定的. 但需要注意的是: 配置的这个值并非是严格遵循的, 比如maxiumFileSize设置为1GB, 但cell值大小为2GB, 则不会进行split 
- Memstore Flush Size:`getMemStoreFlushSize()/setMemStoreFlushSize()`. server端由`hbase.hregion.memstore.flush.size`配置的大小决定(默认128M)
- compact:`isCompactionEnabled()/setCompactionEnabled()`
- Split Policy: `setRegionSplitPolicyClassName()/getRegionSplitPolicyClassName()`拆分策略. server端是由`hbase.regionserver.region.split.policy`配置的.
- Region Replicas:`getRegionReplication()/setRegionReplication()`
- Durability:`setDurability()/getDurability()`
- Read-only:`isReadOnly()/setReadOnly()`
- Coprocessors
- Descriptor Parameters
- Configuration
- Miscellaneous Calls

#### ColumnFamily(HColumnDescriptor)
![columnfamily](attachment/img/5/columnfamily.png)

- name
- Maximum Versions:`getMaxVersions()/setMaxVersions()`.服务端的配置为`hbase.column.max.version`(默认为1)
- Minimum Versions: `getMinVersions()/setMinVersions()`.服务端的配置为`hbase.column.min.version`(默认为0,表示disable)
- Keep Deleted Cells: `getKeepDeletedCells()/setKeepDeletedCells()`. 返回的是个KeepDeletedCells枚举类型.
	![keepdeletedcells-1](attachment/img/5/keepdeletedcells-1.png)
	![keepdeletedcells-2](attachment/img/5/keepdeletedcells-2.png)

	默认为FALSE,表示在清除操作中删除Cell

- Compression
- Encoding
- Block Size: `getBlocksize()/setBlocksize()`.block size类似关系数据库中的页, 给HBase scan和get操作返回. 默认大小为64K. 需要注意区分HBase的blockSize(默认64K)和HDFS blockSize(默认128M)的区别
- Block Cache: `isBlockCacheEnabled()/setBlockCacheEnabled()`. 是否缓存block. 默认为true
- TTL: `getTimeToLive()/setTimeToLive()`
- In Memory: `isInMemory()/setInMemory()`.是否可以使用内存
- Bloom Filter: `getBloomFilterType()/setBloomFilterType()`. 对于用户表默认为BloomType.ROW
- Replication Scope: `getScope()/setScope()`
- Encryption
- Configuration

#### HBaseAdmin
admin对象可以通过`connection.getAdmin()`获取, 其可以进行如下操作:
- namespace: 例子参考`NamespaceExample.java`
- table: 例子参考`CreateTableExample.java,CreateTableWithNamespaceExample.java,CreateTableWithRegionsExample.java`
	disable table的含义: 通知regionserver flush没有commit的数据, 关闭region, 更新系统表,表明被disable的table没有分配region

- schema
- cluster

#### ReplicationAdmin