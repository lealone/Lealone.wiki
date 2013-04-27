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

## 3. 修改Lealone的测试输出目录

在eclipse中打开lealone-test/src/test/resources/hbase-site.xml文件，<br>
根据您的实际情况修改一下lealone.test.dir参数，默认是E:/lealone/test，非Windows系统请记得修改。<br>

## 4. 启动HBase

在eclipse中先打开lealone-test/src/test/java/com/codefollower/lealone/test/start/HMasterStarter.java，<br>
然后按Ctrl+F11运行它，<br>
当看到提示Waiting for region servers count to settle时，<br>
再打开同目录中的HRegionServerStarter，同样按Ctrl+F11运行它，<br>
此时会有两个Console，<br>
在HMasterStarter这个Console最后出现Master has completed initialization这样的信息时就表示它启动成功了，<br>
而HRegionServerStarter这个Console最后出现Done with post open deploy task这样的信息时说明它启动成功了。<br>

接着打开同目录中的BookieServerStarter，同样按Ctrl+F11运行它，<br>

最后再运行同目录中的TSOServerStarter，<br>

BookieServerStarter和TSOServerStarter是为了支持事务。<br>

## 5. 运行测试用例

在eclipse中右击lealone-test目录，点Run As -> JUnit Test就可以跑所有的测试用例了。