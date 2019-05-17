## maven相关

- [maven官网](https://maven.apache.org/plugins/index.html)
- [基础篇](https://juejin.im/post/5a4a5e2bf265da4322418d7f)
- [提高篇](http://www.cnblogs.com/davenkin/p/advanced-maven-multi-module-vs-inheritance.html)
- [idea创建多moduel](https://blog.csdn.net/williamHappy/article/details/54376855)
- 命令行构建应用程序
  - 如下：X参数表示debug打开，如看下载哪个文件被卡住了。
  mvn archetype:generate -DgroupId=com.wintergao.spring -DartifactId=spring-parent -DarchetypeGroupId=org.codehaus.mojo.archetypes -DarchetypeArtifactId=pom-root -DinteractiveMode=false -DarchetypeCatalog=internal
  - 当用户不指定Archetype坐标的方式使用maven-archetype-plugin的时候，会得到一个Archetype列表供选择，这个列表的信息来源于名为archetype-catalog.xml的文件，你需要指定Archetype Catalog的来源，详细来说，就是你需要指定maven-archetype-plugin从什么地方读取archetype-catalog.xml文件。下面是Maven提供的几个Archetype Catalog的来源：
    1. local:指向用户本地的Archetype Catalog.其位置尾~/.m2/archetype-catalog.xml,但是默认是不存在的，也就是为什么搜索找不到的原因
    2. internal:这是maven-archetypr-plugin内置的Archetype Catalog
    3. remote:指向maven中央仓库的Archetype Catalog，这是默认的Catalog来源，也就是说mvn archetype:generate指令默认情况下是从中央仓库读取archetype-catalog.xm，但一般情况下我们只需要读取内置的就可以了，在指令后面加Catalog来源

- [maven站点生存待实践](https://www.sohu.com/a/133378229_274163)
- [maven包查询地址](https://mvnrepository.com/)
  - 查询依赖关系引入依赖
- maven assembly
  - [生成exe文件](https://blog.csdn.net/bitcarmanlee/article/details/54861014)

## 构建maven私服服务器   
   - sonatype有2个版本OOS开源版本 ,prd专业版收费
   - [下载sonatype](https://help.sonatype.com/repomanager3/download)
   - 到解压目录的cmd命令行中进入 ....\nexus-3.7.1-02\bin 下运行 nexus.exe /run 启动服务 ;  运行nexus.exe /install Nexus Service命令，可以把nexus安装为服务
   - 温蒂访问 http://localhost:8081/
   - 登陆sign in -> 默认的用户名是：admin，密码：admin123。
   - [安装及配置官网](https://help.sonatype.com/repomanager3#admin-repositories)
   - 这个一直连接不上还是，不知道是公司网络做了拦截还是其他