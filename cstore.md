# cstore
## 概述
BaikalStore默认采用行式存储，cstore为BaikalStore的engine模块提供了列存特性，可以设置 `FLAGS_rocks_column_based = true` 开启。

目前，用户需要根据不同的业务场景选择适当的存储方式，一种普遍的分类如下：
* Row format for OLTP（Online Transactional Processing, 联机事务处理）：Large/batch process
* Column format for OLAP（Online Analytical Processing, 联机分析处理）：point/short access

未来，行存与列存节点可以做到在Raft-Group层面共存，由DB根据SQL执行代价模型自动选择rstore/cstore, 实现HTAP(Hybrid Transaction and Analytical Process，混合事务和分析处理)，这块的设计实现，可以参考[TiDB + TiFlash ： 朝着真 HTAP 平台演进](https://pingcap.com/blog-cn/tidb-with-tiflash-extension)。而cstore在实现过程中也保留着与rstore高度的兼容性，非常适合未来的混存方案。

## column-store vs row-store
### 1. features
- Columnar Storage stores data in columns instead of rows
  + Suitable for analytical workload : _Possible for column pruning_:+1:  
  + Compression made possible and further IO reduction :  _1/5 on average storage requirement_:+1:
  + Bad small random read and write : _Which is the typical workload for OLTP_:-1:
- Rowstore is the classic format for databases
  + Researched and optimized for OLTP scenario for decades:+1:
  + Cumbersome in analytical use cases:-1:

### 2. example
![cstore vs rstore](https://raw.githubusercontent.com/wiki/wy1433/BaikalDB/resources/cstore-rstore-example.png)

### 3. Demo for OLAP
#### 场景
``` 
# 统计每个广告平台的记录数量
SELECT CounterID, count() FROM hits GROUP BY CounterID ORDER BY count() DESC LIMIT 20
```

#### 行式
![行式](https://raw.githubusercontent.com/wiki/wy1433/BaikalDB/resources/row_oriented.gif)

#### 列式
![列式](https://raw.githubusercontent.com/wiki/wy1433/BaikalDB/resources/column_oriented.gif)

#### Input/output分析
1. 针对分析类查询，通常只需要读取表的一小部分列。在列式数据库中你可以只读取你需要的数据。例如，如果只需要读取100列中的5列，这将帮助你最少减少20倍的I/O消耗。
2. 由于数据总是打包成批量读取的，所以压缩是非常容易的。同时数据按列分别存储这也更容易压缩。这进一步降低了I/O的体积。
3. 由于I/O的降低，这将帮助更多的数据被系统缓存。