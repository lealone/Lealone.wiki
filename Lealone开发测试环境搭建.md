**注: 不需要额外装HBase、Hadoop、Zookeeper**

## 1. 下载项目源代码

git clone https://github.com/codefollower/Lealone.git

## 2. 导入maven工程

如果在eclipse中安装了maven插件，比如m2eclipse，直接在eclipse中导入Lealone的maven工程即可；<br>
否则的话，可以用命令行的方式: <br>
mvn eclipse:eclipse <br>
此命令会根据pom.xml生成一个eclipse工程项目，生成的文件放在与pom.xml平级的目录中，<br>
然后在eclipse中选File->Import->General->Existing Projects into Workspace，<br>
最后点Browse按钮找到刚才生成的eclipse工程项目。<br>

## 3. 独立运行Lealone

在lealone-test-rdbms子工程中，<br>
org.lealone.test.cbase包的代码对应Lealone的CBase存储引擎，<br>
可以有三种运行模式：embedded、client_server、cluster，对应的子目录下面都有启动程序。

## 4. Lealone与MySQL或与PostgreSQL搭配运行

在lealone-test-rdbms子工程中，<br>
org.lealone.test.mysql包的代码对应MySQL的启动程序，<br>
org.lealone.test.postgresql包的代码对应PostgreSQL的启动程序。

## 5. Lealone与HBase搭配运行

在eclipse中先打开lealone-test-hbase/src/test/java/org/lealone/hbase/start/HMasterStarter.java，<br>
然后按Ctrl+F11运行它，<br>
当看到提示Waiting for region servers count to settle时，<br>
再打开同目录中的HRegionServerStarter，同样按Ctrl+F11运行它，<br>
此时会有两个Console，<br>
在HMasterStarter这个Console最后出现Master has completed initialization这样的信息时就表示它启动成功了，<br>
而HRegionServerStarter这个Console最后出现Done with post open deploy task这样的信息时说明它启动成功了。<br>


## 6. Lealone与Cassandra搭配运行

可以直接运行lealone-test-cassandra/src/test/java/org/lealone/cassandra/start/CassandraStarter.java

## 7. 运行测试用例

以lealone-test为前缀的子工程都是测试代码，在Eclipse中点Run As -> JUnit Test就可以跑相关测试用例了。
