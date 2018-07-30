# maven 设置
 - localRepository设置

`
<localRepository>D:\spring\m2</localRepository>
`
- profile设置

`	<repositories>
	<repository>
	<id>io.spring.repo.maven.release</id>
	<url>http://repo.spring.io/release/</url>
	<snapshots><enabled>false</enabled></snapshots>
	</repository>
	</repositories>
`
# idea搭建maven工程
  - file-> new project -> create from archetype
  - pom中引入依赖

'''
    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>4.1.8.RELEASE</version>
            <scope>runtime</scope>
        </dependency>
    </dependencies>
'''