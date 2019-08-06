## 开发一个最简单的HelloWorld的servlet页面.
### 1.创建HelloWorld.java 代码如下
```
// 导入必需的 java 库
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

// 扩展 HttpServlet 类
public class HelloWorld extends HttpServlet {
 
  private String message;

  public void init() throws ServletException
  {
      // 执行必需的初始化
      message = "Hello World";
  }

  public void doGet(HttpServletRequest request,
                    HttpServletResponse response)
            throws ServletException, IOException
  {
      // 设置响应内容类型
      response.setContentType("text/html");

      // 实际的逻辑是在这里
      PrintWriter out = response.getWriter();
      out.println("<h1>" + message + "</h1>");
  }
  
  public void destroy()
  {
      // 什么也不做
  }
}

```

### 2.编辑Serlet
```
javac HelloWorld.java
```

### 3.部署到tomcat中
默认情况下，servlet应用程序应在 `apache-tomcat-7.0.96/webapps/ROOT/`下，类文件应在`../ROOT/WEB-INF/classes`文件夹下
```
sudo cp HelloWrold.java opt/apache-tomcat-7.0.96/webapps/ROOT/WEB-INF/classes/
```

### 4. 编辑web.xml
```
<web-app>      
    <servlet>
        <servlet-name>HelloWorld</servlet-name>
        <servlet-class>HelloWorld</servlet-class>
    </servlet>

    <servlet-mapping>
        <servlet-name>HelloWorld</servlet-name>
        <url-pattern>/HelloWorld</url-pattern>
    </servlet-mapping>
</web-app>  
```

### 重启tomcat服务器
```
./shutdown.sh
./startup.sh
```

### 测试`localhost:8080/HelloWorld`

## 经验总结
* `CLASSPATH` java的是依赖路径，如果没把`servlet-api.jar`添加进来的话，使用直接`javac`编译会出错的
* 如servlet-api.jar未添加到CLASSPATH，则可以这样 `javac -cp <tomcat>/lib/servlet-api.jar HelloWorld.java`
* 注意编译好的的`*.class`务必放在 `ROOT/WEB-INF/classes` 如没classes则自己创建