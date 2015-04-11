
### 0. 开发环境

* Eclipse 3.8.2+
* JDK 1.7+
* Maven 2或3

### 1. 下载项目源代码

git clone https://github.com/codefollower/Lealone.git

### 2. 导入maven工程

如果在eclipse中安装了maven插件，比如m2eclipse，直接在eclipse中导入Lealone的maven工程即可；<br>
否则的话，可以用命令行的方式: <br>
mvn eclipse:eclipse <br>
此命令会根据pom.xml生成一个eclipse工程项目，生成的文件放在与pom.xml平级的目录中，<br>
然后在eclipse中选File->Import->General->Existing Projects into Workspace，<br>
最后点Browse按钮找到刚才生成的eclipse工程项目。<br>

### 3. 启动Lealone

在lealone-test子工程中，<br>
org.lealone.test.cbase包的代码对应Lealone的CBase存储引擎，<br>
可以有三种运行模式：embedded、client_server、cluster，对应的子目录下面都有启动程序。

### 4. 运行测试用例

lealone-test子工程都是测试代码，在Eclipse中点Run As -> JUnit Test就可以跑相关测试用例了。


### 5. Lealone的代码风格

在Eclipse中点Window->Preferences->Java->Code Style->Formatter->Import,

把lealone.code.style.xml文件导入进来，
提交代码时需要格式化，缩进用4个空格，文本文件编码使用UTF-8。

### 6. Lealone源代码的目录结构

* lealone-common

  公共代码，例如一些工具类

* lealone-client

  客户端代码，实现了JDBC 4.0规范的常用功能

* lealone-sql 

  SQL引擎的代码

* lealone-server 

  TCP server接收client端发来的请求，实现client和server之间的传输协议

* lealone-storage-cbase/lealone-storage-mvstore

  CBase存储引擎的代码

* lealone-storage-wiredtiger

  lealone的SQL引擎与WiredTiger存储引擎之间的桥接代码

* lealone-transaction

  事务引擎的代码

* lealone-test

  所有测试用例的代码

