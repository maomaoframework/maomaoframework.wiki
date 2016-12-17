
# maomaoframework
Maomaoframework是一个分布式基于服务的Java应用程序框架．Maomaoframework集成了Spring/Hibernate/ZeroC Ice等很多第三方组件，用于简化开发．

* ZeroC Ice: Maomaoframework采用ZeroC Ice做为服务框架，为其他应用程序提供了基于RPC协议的服务调用．
* Redis : Maomaoframework提供了对Redis服务的支持．并在数据访问层提供了内嵌的Redis数据缓存集成，以提高系统性能．
* Hibernate as a JPA provider : Maomaoframework数据访问层可支持JDBC和Hibernate两种方式．并提供了分布式数据缓存处理．
* Spring : Maomaoframework集成了Spring对bean的生命周期管理．
* 开发工具 : Maomaoframework提供了MMServer服务器和一个基于Eclipse Plugin技术的开发插件，以方便快速搭建应用程序．
* 管理 : Maomaoframework 提供了相关命令行管理工具和一个基于Web的管理控制台．
* 分布式 : Maomaoframework提供了分布式应用管理／分布式缓存管理／分布式任务管理等相关模块，可以对分布式体系架构的应用进行多方面的管理和维护．

# 相关术语

* appid - 应用系统唯一标识．appid在app.xml中指定．应用jar包解压缩后会以appid作为目录名称放置在apps目录下．
* 应用 - MMServer中运行的所有应用
* 应用实例 - 一个应用可能包含多个应用实例，不同的应用实例运行在不同的服务器上．

## 安装
从这里[下载MMServer](https://github.com/maomaoframework/maomaoframework/releases)．在启动MMServer之前，你需要配置好JAVA_HOME环境变量（有关JAVA_HOME环境变量的配置不在本文所述范围，请自行参考其他相关文档）．

## MMServer
MMServer目录如下：
* bin - 包含了相关命令行工具
* conf - 包含了服务器的相关配置文件
* logs - 运行日志目录
* apps - 默认应用所存放的目录
* temp - 临时目录
* work - 相关本地临时文件目录

## 启动服务器
启动MMServer很简单，在MMServer/bin目录下执行startup.sh/startup.bat即可，无需指定参数

## 停止服务器
执行MMServer/bin/mmadmin -stop 即可停止MMServer服务．
