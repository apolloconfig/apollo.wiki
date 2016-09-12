#一、准备工作
##1.1 环境要求
    
* Java: 1.7+
* Guava: 15.0+
    * Apollo客户端默认会引用Guava 19，如果你的项目引用了其它版本，请确保版本号大于等于15.0

##1.2 必选设置
Apollo客户端依赖于`AppId`，`Environment`等环境信息来工作，所以请确保阅读下面的说明并且做正确的配置：

###1.2.1 AppId

AppId是应用的身份信息，是从服务端获取配置的一个重要信息。

请确保classpath:/META-INF/app.properties文件存在，并且其中内容形如：
>app.id=YOUR-APP-ID

文件位置参考如下：

![app-id-location](https://github.com/ctripcorp/apollo/blob/master/apollo-client/doc/pic/app-id-location.png)

###1.2.2 Environment

Apollo支持应用在不同的环境有不同的配置，所以Environment是另一个从服务器获取配置的重要信息。

Environment可以通过以下3种方式的任意一个配置：

1. 通过Java System Property
    * 可以通过Java的System Property `env`来指定环境
    * 在Java程序启动脚本中，可以指定`-Denv=YOUR-ENVIRONMENT`
    * 注意key为全小写

2. 通过操作系统的System Environment
    * 还可以通过操作系统的System Environment `ENV`来指定
    * 注意key为全大写

3. 通过配置文件
    * 最后一个推荐的方式是通过配置文件来指定`env=YOUR-ENVIRONMENT`
    * 对于Mac/Linux，文件位置为`/opt/settings/server.properties`
    * 对于Windows，文件位置为`C:\opt\settings\server.properties`

文件内容形如：
```
env=DEV
```

目前，`env`支持以下几个值（大小写不敏感）：
* DEV
* FWS
* FAT
* UAT
* PRO

###1.2.3 可选设置

**Cluster**（集群）

Apollo支持配置按照集群划分，也就是说对于一个appId和一个环境，对不同的集群可以有不同的配置。

如果需要使用这个功能，你可以通过以下方式来指定运行时的集群：

1. 通过Java System Property
    * 我们可以通过Java的System Property设置`apollo.cluster`来指定运行时集群（注意key为全小写）
    * 例如，可以在程序启动时通过`-Dapollo.cluster=SomeCluster`来指定运行时的集群为SomeCluster
    * 注意key为全大写

2. 通过配置文件
    * 数据中心信息默认从`/opt/settings/server.properties`（Mac/Linux）或`C:\opt\settings\server.properties`（Windows）读取
    * 在这个文件中，可以设置数据中心，如`idc=xxx`
    * 注意key为全大写

**Cluster Precedence**（集群顺序）

1. 如果apollo.cluster和idc同时指定：
    * 我们会首先尝试从apollo.cluster指定的集群加载配置
    * 如果没找到任何配置，会尝试从idc指定的集群加载配置
    * 如果还是没找到，会从默认的集群（default）加载

2. 如果只指定了apollo.cluster：
    * 我们会首先尝试从apollo.cluster指定的集群加载配置
    * 如果没找到，会从默认的集群（default）加载

3. 如果只指定了idc：
    * 我们会首先尝试从idc指定的集群加载配置
    * 如果没找到，会从默认的集群（default）加载

4. 如果apollo.cluster和idc都没有指定：
    * 我们会从默认的集群（default）加载配置

#二、Maven Dependency
```
    <dependency>
        <groupId>com.ctrip.framework.apollo</groupId>
        <artifactId>apollo-client</artifactId>
        <version>0.1.1</version>
    </dependency>
```