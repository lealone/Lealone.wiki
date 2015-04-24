看此文档前建议先看 [Lealone开发测试环境搭建](https://github.com/codefollower/Lealone/wiki/Lealone%E5%BC%80%E5%8F%91%E6%B5%8B%E8%AF%95%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA)

## Lealone的代码风格

在Eclipse中点Window->Preferences->Java->Code Style->Formatter->Import,

把lealone.code.style.xml文件导入进来，
提交代码时需要格式化，缩进用4个空格，文本文件编码使用UTF-8。

## Lealone源代码的目录结构

* lealone-common

  公共代码，例如一些工具类

* lealone-client

  客户端代码，实现了JDBC 4.0规范的常用功能

* lealone-sql 

  SQL引擎的代码

* lealone-server 

  TCP server接收client端发来的请求，实现client和server之间的传输协议

* lealone-storage-cbase

  新的CBase存储引擎

* lealone-storage-hbase

  lealone的SQL引擎与HBase之间的桥接代码

* lealone-storage-cassandra

  lealone的SQL引擎与Cassandra之间的桥接代码

* lealone-storage-mysql

  lealone与MySQL之间的桥接代码

* lealone-storage-postgresql

  lealone与PostgreSQL之间的桥接代码

* lealone-transaction

  事务引擎的代码

* lealone-test

  所有测试用例的代码
