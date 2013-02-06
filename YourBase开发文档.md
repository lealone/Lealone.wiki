看此文档前建议先看 [YourBase开发测试环境搭建](https://github.com/codefollower/YourBase/wiki/YourBase%E5%BC%80%E5%8F%91%E6%B5%8B%E8%AF%95%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA)

## YourBase的代码风格

在Eclipse中点Window->Preferences->Java->Code Style->Formatter->Import,

把yourbase.code.style.xml文件导入进来，
提交代码时需要格式化，缩进用4个空格。

## YourBase源代码的目录结构

* yourbase-client

  客户端代码，实现了JDBC 4.0规范的常用功能

* yourbase-hbase

  yourbase的SQL引擎与HBase之间的桥接代码

* yourbase-mvstore 

  H2数据库的MVStore存储引擎代码，即可用于嵌入式也可用于单机C/S模式

* yourbase-olap 

  新的olap存储引擎
  
* yourbase-regular 

  H2数据库的regular存储引擎代码，即可用于嵌入式也可用于单机C/S模式

* yourbase-sql 

  SQL引擎的代码

* yourbase-test

  所有测试用例的代码