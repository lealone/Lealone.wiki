YourBase可作为[HBase](http://hbase.apache.org/)的分布式SQL引擎, 是对[H2关系数据库](http://www.h2database.com/html/main.html)的改进和扩展,<br/>
H2数据库的[SQL语法](http://www.h2database.com/html/grammar.html)类似于MySQL的[SQL语法](http://dev.mysql.com/doc/refman/5.1/zh/index.html)<br/>
因为YourBase的SQL引擎也是从H2的SQL引擎发展而来，所以YourBase的SQL语法与H2数据库一样。


把YourBase的SQL引擎与HBase搭配使用时，可以参考下面的步骤:

# 1. 安装配置YourBase和HBase

*   参考[HBase的文档](http://hbase.apache.org/book/quickstart.html)安装配置HBase,
    然后按[YourBase安装配置文档](https://github.com/codefollower/YourBase/wiki/YourBase%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE)配置YourBase。

*   或者按照[YourBase开发测试环境搭建](https://github.com/codefollower/YourBase/wiki/YourBase%E5%BC%80%E5%8F%91%E6%B5%8B%E8%AF%95%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA)中提到的方式，
    直接在Eclipse中运行HBase服务器。


# 2. 通过JDBC和SQL访问HBase
<p>通过JDBC使用YourBase的SQL引擎访问HBase时只需按JDBC的标准使用方式即可，不用直接依赖YourBase的任何类。</p>
应用需要将[yourbase-client.jar](http://yourbase.googlecode.com/files/yourbase-client-0.10-RC3.jar)放到classpath下。

*   创建JDBC Connection
*   建表、删表
*   Insert、Update、Delete、Select
    