安装配置步骤:

# 1. 获取YourBase的jar包

* 可直接使用已构建好的jar包，在[这里](http://code.google.com/p/yourbase/downloads/list)下载<br/>
(yourbase-client.jar、yourbase-hbase.jar、yourbase-sql.jar这三个jar包是必须的)<br/><br/>
* 或者可以从源码构建，步骤如下:

  * 下载项目源代码 <br/>
    git clone https://github.com/codefollower/YourBase.git <br/><br/>
    假定下载后项目源代码根目录是E:/yourbase/git <br/><br/>

  * 进入E:/yourbase/git目录，然后打包 <br/>
    mvn clean package assembly:assembly -Dmaven.test.skip=true <br/><br/>
    打包后的文件放在E:/yourbase/git/target目录中 <br/><br/>


# 2. YourBase安装配置

YourBase分三种使用场景: <br/>
 * 作为HBase的分布式SQL引擎
 * 作为单机C/S架构的RDBMS使用
 * 作为单机嵌入式RDBMS使用

不同使用场景对应不同安装方式

## 2.1 作为HBase的分布式SQL引擎

在此场景下安装YourBase只需要使用独立jar包即可。

### HBase服务器端的安装配置

如果从源代码构建，则所需jar包在E:\yourbase\git\target\yourbase\yourbase-hbase目录，
先把yourbase-client.jar、yourbase-hbase.jar、yourbase-sql.jar这三个jar包拷到所有RegionServer和Master的HBase/lib目录下，
然后修改所有RegionServer和Master的hbase-site.xml文件，
必须配置下面两个参数: 
```	
	<property>
		<name>hbase.coprocessor.master.classes</name>
		<value>com.codefollower.yourbase.hbase.engine.HBaseMasterObserver</value>
	</property>

	<property>
		<name>hbase.regionserver.impl</name>
		<value>com.codefollower.yourbase.hbase.engine.HBaseRegionServer</value>
	</property>
```
下面两个参数是YourBase新增的，用于配置YourBase监听客户端TCP连接的端口，用于接收SQL，
如果不配置，Master默认是9091，所有RegionServer默认是9092。

```	
	<property>
		<name>yourbase.master.tcp.port</name>
		<value>9091</value>
		<description>
			The tcp port the yourbase master server should bind to.
		</description>
	</property>

	<property>
		<name>yourbase.regionserver.tcp.port</name>
		<value>9092</value>
		<description>
			The tcp port the yourbase region server should bind to.
		</description>
	</property>
```
最后重启所有RegionServer和Master。


### HBase客户端的安装配置

客户端不再使用HBase自带的Client，而是使用yourbase-client.jar，
把yourbase-client.jar放到应用的classpath中即可。

接着看看[YourBase快速入门](https://github.com/codefollower/YourBase/wiki/YourBase%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)

## 2.2 作为单机C/S架构的RDBMS使用

* TODO


## 2.3 作为单机嵌入式RDBMS使用

* TODO