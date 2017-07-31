如果您对Docker非常熟悉，可以使用Docker的方式快速部署Apollo，从而快速的了解Apollo。如果您对Docker并不是很了解，请参考[常规方式部署Quick Start](https://github.com/ctripcorp/apollo/wiki/Quick-Start)。

另外需要说明的是，不管是Docker方式部署Quick Start还是常规方式部署的，Quick Start只是用来快速入门、了解Apollo。如果部署Apollo在公司中使用，请参考[分布式部署指南](https://github.com/ctripcorp/apollo/wiki/%E5%88%86%E5%B8%83%E5%BC%8F%E9%83%A8%E7%BD%B2%E6%8C%87%E5%8D%97)。

> 由于Docker对windows的支持并不是很好，所以不建议您在windows环境下使用Docker方式部署，除非您对windows docker非常了解

## 一、 准备工作

### 1.1 安装Docker
安装Docker请参考[Docker安装指南](https://yeasy.gitbooks.io/docker_practice/content/install/)。请通过以下命令测试是否成功安装
```
docker -v
```

### 1.2 下载源码包

github地址：[https://github.com/lepdou/apollo/tree/docker](https://github.com/lepdou/apollo/tree/docker)，注意是docker分支


### 1.3 安装maven
由于是通过源码方式安装的，所以需要maven打包。注意maven的版本需要3.3.9版本以上，可以通过以下命令查看maven的版本。
```
mvn -v
```

## 二、修改参数

### 2.1 mac机器需修改mysql数据挂载到宿主机的路径

如果您是在linux机器上部署，请忽略此步骤。

如果您是mac机器，请修改[docker-compose.yml](https://github.com/lepdou/apollo/blob/docker/docker-compose.yml)第64行，设置mysql数据挂载到宿主机的路径。
```
  db:
    image: mariadb:latest
    container_name: db
    environment:
      MYSQL_ROOT_PASSWORD: root
    ports:
      - "3306:3306"
    volumes:
      - /var/data/mysql:/var/lib/mysql   <<< 改这里，宿主机mysql数据挂载的地址，改“：”的前半部分，比如/Users/{你的账户名}/mysql/data:/var/lib/mysql
      - ./scripts/sql-docker:/docker-entrypoint-initdb.d
```
## 三、启动服务

在项目根目录下，运行
```
./run.sh
```
由于第一次运行需要下载依赖包、打包、制作docker镜像、下载docker镜像依赖的镜像（jdk8、db）所以较慢。如果运行过程中失败，请多重试几次，每次运行run.sh，都会从上次失败的地方继续执行。

一共会启动四个服务：
* config server(http://localhost:8080)
* admin server(http://localhost:8090)
* portal (http://localhost:8070)
* simple web application (http://localhost:9000)

看到以下日志说明启动成功：
```
apollo-configservice         | Config Server started on port(s): 8080 (http)
apollo-configservice         | Started Config Server in 85 seconds!

apollo-adminservice          | Admin Server started on port(s): 8090 (http)
apollo-adminservice          |  Started Admin Server in 105 seconds!

apollo-portal                | Portal started on port(s): 8070 (http)
apollo-portal                | Started Portal in 70 seconds!

apollo-spring-boot-sample    | 2017-07-31 15:17:34.664  INFO 7 --- [           main] s.b.c.e.t.TomcatEmbeddedServletContainer : Tomcat started on port(s): 9000 (http)
apollo-spring-boot-sample    | 2017-07-31 15:17:34.685  INFO 7 --- [           main] net.ameizi.Application                   : Started Application in 28.773 seconds (JVM running for 30.157)

```

## 四、使用和测试Apollo

测试项目源码请查看[https://github.com/lepdou/apollo/tree/docker/apollo-spring-boot-sample](https://github.com/lepdou/apollo/tree/docker/apollo-spring-boot-sample)
。测试项目的appId在[app.properties](https://github.com/lepdou/apollo/blob/docker/apollo-spring-boot-sample/src/main/resources/META-INF/app.properties)中配置。
```
app.id=apollo-spring-boot-sample
```
### 4.1 在Apollo portal上新建app

打开Portal首页 http://localhost:8070 点击“创建项目”按钮，应用id填写 apollo-spring-boot-sample。

### 4.2 添加配置项

在项目首页 http://localhost:8070/config.html?#/appid=apollo-spring-boot-sample 点击“新增配置”按钮，添加以下4个配置项，key为以下值，value可以是任意的数字：
1. sample.timeout
2. sample.size
3. batch
4. timeout

添加完成之后，点击“发布”按钮发布配置。注意：配置只有发布之后才会生效。

### 4.3 客户端获取配置值
Sample项目一共有两个Http Endpoint，通过浏览器访问endpoint来查看配置项的值。具体代码请查看[Application.java](https://github.com/lepdou/apollo/blob/docker/apollo-spring-boot-sample/src/main/java/net/ameizi/Application.java)

#### 4.3.1 http://localhost:9000/clientapi 
通过API的方式获取Apollo的配置，主要是获取sample.timeout 和 sample.size两个配置项。
```
@RequestMapping("/clientapi")
  public Sample apolloApiClient() {
    int timeout = config.getIntProperty("sample.timeout", 0);
    int size = config.getIntProperty("sample.size", 0);
    return Sample.builder().timeout(timeout).size(size).build();
  }
```
#### 4.3.2 http://localhost:9000/javaconfig 
演示Spring bean自动注入Apollo的配置
```
public class JavaConfigSample {

    /**
     * @ApolloConfig用来自动注入Config对象
     */
    @ApolloConfig
    private Config config;

    @Value("${timeout:100}")
    private int timeout;
    private int batch;

    @Value("${batch:200}")
    public void setBatch(int batch) {
        this.batch = batch;
    }
```
### 4.4 在Apollo Portal上更改配置
Apollo具有配置热发布功能，在portal上修改配置项并发布配置之后，所有的客户端都能自动刷新配置。操作步骤如下：

1. 在portal上编辑更改任意配置项
2. 发布配置
3. 刷新sample的endpoint的页面，就能看到变更之后的值





