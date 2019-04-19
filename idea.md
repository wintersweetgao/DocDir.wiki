# 安装和注册

- [下载](https://www.jetbrains.com/idea/download/#section=windows) ,分社区版和专业版本，社区版功能会少些有时还有bug;
  下载专业版，可以购买或找注册码
- [WINDOWS的激活码](https://blog.csdn.net/Charles_ke/article/details/79698831),激活码可能会被封杀。
- [备用激活方法](https://blog.csdn.net/qq_33833327/article/details/77988280?locationNum=9&fps=1)
# 代码格式
- [google code style](http://www.mamicode.com/info-detail-1356079.html)
 
# idea中git配置
- idea中的git使用，要本机安装git,idea中配置才可以。
- [配置参考](https://blog.csdn.net/qq_27467601/article/details/78720839)
- [native和build in](https://www.jianshu.com/p/d5572091b46d)

# idea常用快捷键
- Ctrl+Shift+N (Navigate | File)  查找文件
- Ctrl+N   查找类 ，2次N找jar
- cmd + shift + F  全文查找
- ctrl + D 复制当前行
- cmd + Y 删除当前行
- Shift + Enter Start new line 
- Ctrl + G Go to line 
- Ctrl + Shift + R Replace in path 
- Shift + alt +上下 移动行 
- 格式化import列表Ctrl+Alt+O，格式化代码Ctrl+Alt+L。
- 类的继承关系则可用Ctrl+H打开类层次窗口
- Ctrl +  alt + 《》键 ，返回上次访问的地方
- 找方法用到的地方 alt+f7：右键 find usge  ; ctrl+alt+h
-  Edit -> 'Edit as Table...'. 打开csv文件
-  Ctrl +  R 替换 
-  Ctrl +  alt + L 代码格式化
- alt +左键 列模式 

# idea遇到问题解决
- mvn clean -U install -Dmaven.test.skip=true     -U参数 ： 强制让maven检查所有的SNAPSHOT依赖更新，这样保证每次都以最新版本强制更新

- 内存溢出 run->配置->testng ：
-Xms256m -Xmx1024m -XX:PermSize=256M -XX:MaxPermSize=512M

- class找不到 ，mark as src , 不生成class文件 rebuild project，全部从新导入  
- 安装插件 ：file->seting->plugmanage 先添加地址 ； 在搜索查询插件
- 工程结构要符合maven规范 ，不然不能自动标记作为 src ,使不能生成类、或新建java文件。
