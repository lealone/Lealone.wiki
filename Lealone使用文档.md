看此文档前建议先看[Lealone快速入门](https://github.com/codefollower/Lealone/wiki/Lealone%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)

因为Lealone是从[H2数据库](http://www.h2database.com/html/main.html)的SQL引擎发展而来的，<br/>
所以H2数据库的使用文档也可当成Lealone的使用文档，大多数配置参数需要把h2这个名称替换成lealone。

## Lealone的SQL语法

[SQL Grammar] (http://www.h2database.com/html/grammar.html)

## Lealone支持的Functions

[Functions] (http://www.h2database.com/html/functions.html)


## Lealone支持的Data Types

[Data Types] (http://www.h2database.com/html/datatypes.html)


## Lealone的扩展SQL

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
SPLIT KEYS用于指定预分区的切割键，<br/>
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
同时，表t4还定义了三个列族。



## 对HBASE TABLE的Insert、Update、Select、Delete

* Insert

  `INSERT INTO t4(_rowkey_, f1, f2, cf2.f5, cf3.f6) VALUES('1001', 10, 'str2', 'str5', 'str6')`
<br/><br/>
  这条SQL会在t4表中插入一条记录，rowKey是'1001'，其中_rowkey_是一个伪字段，
  f1，f2是列族cf1中的字段，因为在定义t4表时，cf1排在最前面，所以cf1是默认列族，默认列族的字段可以加也可以不加列族名前缀。
  而cf2.f5, cf3.f6分别是列族cf2和cf3中的字段，虽然表中未定义它们，但是这是允许的，会动态创建它们

* Update

  `UPDATE t4 SET f1 = 20, cf3.f6 = 'str' WHERE _rowkey_ = '1001'`
<br/><br/>
   其中的 cf3.f6 = 'str' 可简写成 f6 = 'str'，因为f6字段只在cf3中，所以列族名前缀也是可有可无的，
   只有两个列族包含相同的列名时才有必要加列族名前缀。

* Select

  `SELECT f1, f2, f6 FROM t4`


* Delete

  `DELETE FROM t4`
  删除t4表中的所有记录
