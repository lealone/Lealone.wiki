## 安装Python和Psycopg

* 下载[Python] (http://www.python.org/) 安装后最好将Python的根目录加入PATH环境变量
* 下载[Psycopg] (http://www.psycopg.org/psycopg/) Windows平台可以直接将Psycopg安装到Python的根目录下


## 配置Lealone

参考[Lealone安装配置](https://github.com/codefollower/Lealone/wiki/Lealone%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE)
先不启动HBase，配置好hbase-site.xml后，再加上下面这个参数:
```	
	<property>
		<name>lealone.pg.server.enable</name>
		<value>true</value>
	</property>
```
最后再启动所有RegionServer和Master


## 用Python交互式客户端访问Lealone/HBase

```
	C:\Users\Administrator> **python**
	
	Python 2.7.5 (default, May 15 2013, 22:43:36) [MSC v.1500 32 bit (Intel)] on win32
	Type "help", "copyright", "credits" or "license" for more information.
	
	//导入psycopg2包
	>>> **import psycopg2**
	
	//默认端口是5435，数据名目前必须是 **hbasedb**
	//如果是第一次执行connect，服务器端会初始化大量的与PostgreSQL相关的pg_catalog，会耗时30到50秒(TODO: 这一步需要再改进)
	>>> **conn = psycopg2.connect(host='localhost', port=5435, user='postgres', password='postgres', database='hbasedb')**
	>>> **cur = conn.cursor()**
	
	>>>
	>>> **cur.execute("CREATE TABLE IF NOT EXISTS test (f1 int primary key, f2 long)")**
	>>>
	>>> **cur.execute("INSERT INTO test(f1, f2) VALUES(1, 2)")**
	>>>
	>>> **cur.execute("SELECT * FROM test")**
	>>>
	>>> **cur.fetchone()**
	(1, 2L)
	>>>
	>>> **cur.execute("UPDATE test SET f2 = 20")**
	>>>
	>>> **cur.execute("SELECT * FROM test")**
	>>>
	>>> **cur.fetchone()**
	(1, 20L)
	>>>
	>>> **cur.close()**
	>>>
	>>> **conn.commit()**
	>>>
```
