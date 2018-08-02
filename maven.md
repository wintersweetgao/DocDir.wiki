## maven相关

- [maven官网](https://maven.apache.org/plugins/index.html)
- [基础篇](https://juejin.im/post/5a4a5e2bf265da4322418d7f)
- [提高篇](http://www.cnblogs.com/davenkin/p/advanced-maven-multi-module-vs-inheritance.html)
- [idea创建多moduel](https://blog.csdn.net/williamHappy/article/details/54376855)
- 命令行构建应用程序
  - 如下：X参数表示debug打开，如看下载哪个文件被卡住了。
  mvn archetype:generate -DgroupId=com.wintergao.spring -DartifactId=spring-parent -DarchetypeGroupId=org.codehaus.mojo.archetypes -DarchetypeArtifactId=pom-root -DinteractiveMode=false -X

## 构建maven私服服务器   
   - sonatype有2个版本OOS开源版本 ,prd专业版收费
   - [下载sonatype](https://help.sonatype.com/repomanager3/download)
   - 到解压目录的cmd命令行中进入 ....\nexus-3.7.1-02\bin 下运行 nexus.exe /run 启动服务 ;  运行nexus.exe /install Nexus Service命令，可以把nexus安装为服务
   - 温蒂访问 http://localhost:8081/
   - 登陆sign in -> 默认的用户名是：admin，密码：admin123。
   - [安装及配置官网](https://help.sonatype.com/repomanager3#admin-repositories)
   - 这个一直连接不上还是，不知道是公司网络做了拦截还是其他