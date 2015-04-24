# 目录 (按阅读顺序排列)

1. [快速入门](https://github.com/codefollower/Lealone/wiki/Lealone%E7%94%A8%E6%88%B7%E6%96%87%E6%A1%A3#1-%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)
2. [使用文档](https://github.com/codefollower/Lealone/wiki/Lealone%E7%94%A8%E6%88%B7%E6%96%87%E6%A1%A3#2-%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)

3. [使用Python客户端](https://github.com/codefollower/Lealone/wiki/Lealone%E7%94%A8%E6%88%B7%E6%96%87%E6%A1%A3#3-%E4%BD%BF%E7%94%A8python%E5%AE%A2%E6%88%B7%E7%AB%AF)


# 1. 快速入门

### 1.1. 运行环境

* JDK 1.7+
* Maven 2或3

### 1.2. 下载项目源代码

`git clone https://github.com/codefollower/Lealone.git`
<p>假设源代码放在**E:\lealone**

### 1.3. 从源代码构建
进入**E:\lealone**目录，运行: `mvn clean package assembly:assembly -Dmaven.test.skip=true`
<p>生成的文件放在**E:\lealone\target**目录中

### 1.4. 启动Lealone
进入**E:\lealone\git\target\lealone-x.y.z\bin**目录(其中x.y.z代表实际的版本号)，运行: `lealone.bat`
<p>如果输出信息中看到`Lealone TcpServer started`表示启动成了。
<p>要停止Lealone，直接按Ctrl + C

### 1.5. CRUD Example

```
import java.sql.*;

public class CRUDExample {
	public static void main(String[] args) throws Exception {
		String url = "jdbc:lealone:tcp://localhost:5210/test";
		Connection conn = DriverManager.getConnection(url, "sa", "");
		Statement stmt = conn.createStatement();

		stmt.executeUpdate("CREATE TABLE IF NOT EXISTS test (f1 int primary key, f2 long)");
		stmt.executeUpdate("INSERT INTO test(f1, f2) VALUES(1, 1)");
		stmt.executeUpdate("UPDATE test SET f2 = 2 WHERE f1 = 1");
		ResultSet rs = stmt.executeQuery("SELECT * FROM test");
		while (rs.next()) {
			System.out.println("f1=" + rs.getInt(1) + " f2=" + rs.getLong(2));
			System.out.println();
		}
		rs.close();
		stmt.executeUpdate("DELETE FROM test WHERE f1 = 1");
		stmt.executeUpdate("DROP TABLE IF EXISTS test");
		stmt.close();
		conn.close();
	}
}
```

编译: 
> javac CRUDExample.java

运行: 
windows环境: 
> java -classpath .;E:\lealone\git\target\lealone-x.y.z\lib\lealone-client-x.y.z.jar;E:\lealone\git\target\lealone-x.y.z\lib\lealone-common-x.y.z.jar CRUDExample

linux环境:   
> java -classpath .:E:\lealone\git\target\lealone-x.y.z\lib\lealone-client-x.y.z.jar:E:\lealone\git\target\lealone-x.y.z\lib\lealone-common-x.y.z.jar CRUDExample


# 2. 使用文档

因为Lealone的SQL引擎从[H2数据库](http://www.h2database.com/html/main.html)的SQL引擎发展而来，<br/>
所以Lealone的SQL用法与H2数据库一样。

### 2.1. Lealone的SQL语法

[SQL Grammar] (http://www.h2database.com/html/grammar.html)

### 2.2. Lealone支持的Functions

[Functions] (http://www.h2database.com/html/functions.html)


### 2.3. Lealone支持的Data Types

[Data Types] (http://www.h2database.com/html/datatypes.html)

# 3. 使用Python客户端

### 3.1. 安装Python和Psycopg

* 下载[Python] (http://www.python.org/) 安装后最好将Python的根目录加入PATH环境变量
* 下载[Psycopg] (http://www.psycopg.org/psycopg/) Windows平台可以直接将Psycopg安装到Python的根目录下


### 3.2. 配置Lealone

TODO


### 3.3. 用Python交互式客户端访问Lealone

```
	C:\Users\Administrator> python
	
	Python 2.7.5 (default, May 15 2013, 22:43:36) [MSC v.1500 32 bit (Intel)] on win32
	Type "help", "copyright", "credits" or "license" for more information.
	
	//导入psycopg2包
	>>> import psycopg2
	

	//默认端口是5435，
	//如果是第一次执行connect，服务器端会初始化大量的与PostgreSQL相关的pg_catalog，会耗时几秒
	>>> conn = psycopg2.connect(host='localhost', port=5435, user='postgres', password='postgres', database='test')
	>>> cur = conn.cursor()
	
	>>>
	>>> cur.execute("CREATE TABLE IF NOT EXISTS test (f1 int primary key, f2 long)")
	>>>
	>>> cur.execute("INSERT INTO test(f1, f2) VALUES(1, 2)")
	>>>
	>>> cur.execute("SELECT * FROM test")
	>>>
	>>> cur.fetchone()
	(1, 2L)
	>>>
	>>> cur.execute("UPDATE test SET f2 = 20")
	>>>
	>>> cur.execute("SELECT * FROM test")
	>>>
	>>> cur.fetchone()
	(1, 20L)
	>>>
	>>> conn.commit()
	>>>
	>>> cur.close()
	>>>
```