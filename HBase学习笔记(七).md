## 和HADOOP集成

### InputFormat
- TableInputFormat
![tableinputformat-param-1](attachment/img/7/tableinputformat-param-1.png)
![tableinputformat-param-2](attachment/img/7/tableinputformat-param-2.png)

- MultiTableInputFormat
可以处理多个Table.其只能配置一个参数:`named hbase.mapreduce.scans`
- TableSnapshotInputFormat
- WALInputFormat

### Mapper
- IdentityTableMapper
- GroupingTableMapper
- MultiThreadedTableMapper

### Reducer

### OutputFormat
- TableOutputFormat
![tableoutputformat-param-1](attachment/img/7/tableoutputformat-param-1.png)
![tableoutputformat-param-2](attachment/img/7/tableoutputformat-param-2.png)