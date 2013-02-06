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

例如:
```
CREATE HBASE TABLE IF NOT EXISTS t1 (
	COLUMN FAMILY cf1
)
```
创建了表T1，此表只有一个cf1列族