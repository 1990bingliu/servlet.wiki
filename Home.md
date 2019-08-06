## servlet环境搭建

1. 安装JDK

2. 安装Tomcat

官网下载tomcat 7.0 版本 

http://mirror.bit.edu.cn/apache/tomcat/tomcat-7/v7.0.96/bin/apache-tomcat-7.0.96.tar.gz

解压到 `/opt/apache-tomcat-7.0.96`

启动tomcat

```
cd /opt/apache-tomcat-7.0.96
./bin/statup.sh
```

测试,浏览器中输入`localhost:8080`

3. 设置CLASSPATH
打开`~/.bashrc` 添加以下内容

```
export CATALINA=/opt/apache-tomcat-7.0.96
export CLASSPATH=$CATALINA/lib/servlet-api.jar:$CLASSPATH
```

