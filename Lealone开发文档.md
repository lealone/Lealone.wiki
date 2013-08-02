看此文档前建议先看 [Lealone开发测试环境搭建](https://github.com/codefollower/Lealone/wiki/Lealone%E5%BC%80%E5%8F%91%E6%B5%8B%E8%AF%95%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA)

## Lealone的代码风格

在Eclipse中点Window->Preferences->Java->Code Style->Formatter->Import,

把lealone.code.style.xml文件导入进来，
提交代码时需要格式化，缩进用4个空格。

## Lealone源代码的目录结构

* lealone-client

  客户端代码，实现了JDBC 4.0规范的常用功能

* lealone-hbase

  lealone的SQL引擎与HBase之间的桥接代码

* lealone-mvstore 

  H2数据库的MVStore存储引擎代码，即可用于嵌入式也可用于单机C/S模式
<<<<<<< HEAD
=======
  
* lealone-pagestore 

  H2数据库的pagestore存储引擎代码，即可用于嵌入式也可用于单机C/S模式
>>>>>>> fa92b9f6afd75a798b249c4f20d76fd231208388

* lealone-sql 

  SQL引擎的代码

* lealone-test

  所有测试用例的代码