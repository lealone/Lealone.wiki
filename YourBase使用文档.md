看此方档前建议先看[YourBase快速入门](https://github.com/codefollower/YourBase/wiki/YourBase%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)

因为YourBase是从[H2数据库](http://www.h2database.com/html/main.html)发展而来的，<br/>
所以H2数据库的使用文档也可当成YourBase的使用文档，大多数配置参数需要把h2这个名称替换yourbase。

## YourBase的SQL语法

[SQL Grammar] (http://www.h2database.com/html/grammar.html), 目前不支持索引和事务。

## YourBase支持的Functions

[Functions] (http://www.h2database.com/html/functions.html)


## YourBase支持的Data Types

[Data Types] (http://www.h2database.com/html/datatypes.html)


## YourBase的扩展SQL

为了支持HBase的表和列族，需要扩展出新的SQL建表语法:
```
CREATE HBASE TABLE [ IF NOT EXISTS ] name
( { [SPLIT KEYS] | [OPTIONS] | COLUMN FAMILY } [,...] )
```
SPLIT KEYS:
```
SPLIT KEYS({key} [,...])
```

OPTIONS:
```
OPTIONS({key=value} [,...])
```

COLUMN FAMILY:
```
COLUMN FAMILY cf_name [ ( {[OPTIONS] | [columnDefinition]} [,...] ) ]
```

HBASE TABLE是动态表，只需要定义列族，但是不需要定义具体列的类型，<br/>
SPLIT KEYS用于创建预分区的切割键，<br/>
表级别的OPTIONS对应org.apache.hadoop.hbase.HTableDescriptor的参数选项，<br/>
而COLUMN FAMILY级别的OPTIONS对应org.apache.hadoop.hbase.HColumnDescriptor的参数选项<br/><br/>

例如:
```
CREATE HBASE TABLE IF NOT EXISTS t1 (
	COLUMN FAMILY cf1
)
```
创建了表T1，此表只有一个cf1列族


```
CREATE HBASE TABLE IF NOT EXISTS t2 (
	OPTIONS(DEFERRED_LOG_FLUSH=false), 
	COLUMN FAMILY cf2
)
```
表t2配置了表级别的OPTIONS，把参数DEFERRED_LOG_FLUSH设为false。

```
CREATE HBASE TABLE IF NOT EXISTS t3 (
	COLUMN FAMILY cf3 (
		OPTIONS(MIN_VERSIONS=2, KEEP_DELETED_CELLS=true),
		f1 int,
		f2 varchar,
		f3 date
	)
)
```
表t3定义了一个cf3列族，并定义了此列族的OPTIONS，另外预定义了三个字段

```
CREATE HBASE TABLE IF NOT EXISTS t4 (
	SPLIT KEYS('1000', '2000'),
	COLUMN FAMILY cf1 (
		OPTIONS(MIN_VERSIONS=2, KEEP_DELETED_CELLS=true),
		f1 int,
		f2 varchar,
		f3 date
	),
	COLUMN FAMILY cf2 (
		OPTIONS(MIN_VERSIONS=2, KEEP_DELETED_CELLS=true)
	)，
	COLUMN FAMILY cf3
)
```

表t4定义了一个SPLIT KEYS，这样会预创建三个分区，分隔点是'1000'和'2000'，
同是表t4还定义了三个列族。