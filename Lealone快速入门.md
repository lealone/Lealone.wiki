Lealone可作为[HBase](http://hbase.apache.org/)的分布式SQL引擎, 是对[H2关系数据库](http://www.h2database.com/html/main.html)的改进和扩展,<br/>
H2数据库的[SQL语法](http://www.h2database.com/html/grammar.html)类似于MySQL的[SQL语法](http://dev.mysql.com/doc/refman/5.1/zh/index.html)<br/>
因为Lealone的SQL引擎也是从H2的SQL引擎发展而来，所以Lealone的SQL语法与H2数据库一样。


把Lealone的SQL引擎与HBase搭配使用时，可以参考下面的步骤:

# 1. 安装配置Lealone和HBase

*   参考[HBase的文档](http://hbase.apache.org/book/quickstart.html)安装配置HBase,
    然后按[Lealone安装配置文档](https://github.com/codefollower/Lealone/wiki/Lealone%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE)配置Lealone。

*   或者按照[Lealone开发测试环境搭建](https://github.com/codefollower/Lealone/wiki/Lealone%E5%BC%80%E5%8F%91%E6%B5%8B%E8%AF%95%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA)中提到的方式，
    直接在Eclipse中运行HBase服务器。


# 2. 通过JDBC和SQL访问HBase
<p>通过JDBC使用Lealone的SQL引擎访问HBase时只需按JDBC的标准使用方式即可，不用直接依赖Lealone的任何类。</p>
应用需要将lealone-client.jar放到classpath下。

*   <strong>创建JDBC Connection</strong>
 
    在创建连接之前，需要提供JDBC URL、用户名和密码，<br/>
    ```
    String url = "jdbc:lealone:tcp://localhost:9092/hbasedb";
    Connection conn = DriverManager.getConnection(url , "sa", "");
    ```

    URL中的"jdbc:lealone:tcp"表示用tcp的方式连到localhost:9092, <br/>
    <strong>而hbasedb是数据库名，并且固定是它</strong> 。<br/><br/>
    JDBC URL的语法是: 
    ```
{jdbc:lealone:tcp://} {regionServer1HostName:regionServer1TcpPort,regionServer2HostName:regionServer2TcpPort,...} {/hbasedb}
    ``` 

    如果指定了多个regionServer地址，那么会随机选择一个，然后与它建立连接。<br/><br/>
    sa是用户名，密码是空，首次访问数据库时如果用户名不存在会自动创建它们。

    <strong>注: 并不需要调用Class.forName("org.lealone.jdbc.Driver")加载Lealone的驱动类，<br/>
    因为Lealone的运行环境需要JDK6或更高版本，从JDK6开始可自动加载注册驱动类。</strong><br/>


*   <strong>建表、删表</strong>
 
    ```
    Statement stmt = conn.createStatement();
    stmt.executeUpdate("CREATE TABLE IF NOT EXISTS test (f1 int primary key, f2 long)");
    stmt.executeUpdate("DROP TABLE IF EXISTS test");
    ```

*   <strong>Insert、Update、Select、Delete</strong>
  
    ```
    stmt.executeUpdate("INSERT INTO test(f1, f2) VALUES(1, 2)");
    stmt.executeUpdate("UPDATE test SET f2 = 1");
    stmt.executeQuery("SELECT * FROM test");
    stmt.executeUpdate("DELETE FROM test WHERE f1 = 1");
    ```

*   <strong>完整的例子</strong>
    
    ```
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

public class JDBCExample {
    public static void main(String[] args) throws Exception {
        String url = "jdbc:lealone:tcp://localhost:9092/hbasedb";
        Connection conn = DriverManager.getConnection(url, "sa", "");
        Statement stmt = conn.createStatement();
        
        stmt.executeUpdate("CREATE TABLE IF NOT EXISTS test (f1 int primary key, f2 long)");

        stmt.executeUpdate("INSERT INTO test(f1, f2) VALUES(1, 2)");
        stmt.executeUpdate("UPDATE test SET f2 = 1");
        ResultSet rs = stmt.executeQuery("SELECT * FROM test");
        while (rs.next()) {
            System.out.println("f1=" + rs.getInt(1) + " f2=" + rs.getLong(2));
            System.out.println();
        }
        stmt.executeUpdate("DELETE FROM test WHERE f1 = 1");

        //stmt.executeUpdate("DROP TABLE IF EXISTS test");
    }
}
    ```
    
*   <strong>编译运行上面的例子</strong>

    ```
//编译: 
javac JDBCExample.java
    ```

    ```
//运行: 
//windows环境: 
java -classpath .;lealone-client.jar JDBCExample

//linux环境:   
java -classpath .:lealone-client.jar JDBCExample
    ```

更多SQL的用法请看[Lealone使用文档](https://github.com/codefollower/Lealone/wiki/Lealone%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)