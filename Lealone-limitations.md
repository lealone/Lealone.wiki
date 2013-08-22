### 目前lealone的设计只支持:
1. 对于已存在的原先使用HBaseClient写入的表，可以查询，但是对于新的写入只能使用lealone-client
2. 对于新表的读写通过lealone-client都没问题
3. 不支持在老表和新表中交叉使用HBaseClient和lealone-client读写数据
4. delete这样的sql语句并不会删除记录，而是写入一条特殊记录(有删除标记、并且所有字段值都是空)

lealone对版本号严格控制是指每个region server维护自己独立的计数器，在region server写入记录时，记录的版本号由这个计数器提供，并不使用系统时间。<p>

用HBaseClient写入的记录通常默认使用系统当前时间，所以HBaseClient和lealone-client交叉写入数据时记录版本号会错乱。
当用HBaseClient读取lealone-client写入的数据(通过insert、update、delete三种sql写入)得到的结果会与lealone-client不同。

