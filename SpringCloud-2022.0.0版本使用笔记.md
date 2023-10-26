# SpringCloud 2022.0.0
## 版本总览
### SpringCloud版本：2022.0.0
### SpringCloud Alibab版本：2022.0.0.0-RC2
### Spring Boot版本：3.0.2
备注：版本参照地址：https://github.com/alibaba/spring-cloud-alibaba/wiki/%E7%89%88%E6%9C%AC%E8%AF%B4%E6%98%8E，POM的总版本最好参照官方wiki文档，负责服务启动会报bean不能创建的错误
实践报错记录：
### 1.模块编译报错：Unable to make field private com.sun.tools.javac.processing.JavacProcessingE
可能原因：
1)JDK版本冲突，导入的JDK版本和项目本身使用的版本
2)如果引入了lombok插件，也可能是lombok版本冲突引起
### 2.对于当前版本，消费端使用@LoadBalanced注解，如果要使负载均衡功能可用，必须增加新的依赖：
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>
否则会报错：java.net.UnknowHostException

### 3.当前版本，如果要使用nacos作为注册中心，需要使用到bootstrap.yml文件，但是spring cloud默认已经将其禁用，需要增加依赖：
<dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-bootstrap</artifactId>
</dependency>

### 4.如果使用到bootstrap.yml文件，注册等相关配置应该写在：bootstrap.yml里面，表示优先加载，如果将注册等配置写在application.yml就会出现配置信息读取不到的问题
application.yml可以保留环境切换
spring:
  profiles:
    active: dev
配置

### 5.nacos 2.X版本使用grpc代替http做通信协议，基于低延迟和高吞吐量考虑，所以在搭建nacos集群的时候，不能只配置http反向代理，还需要增加如下配置：
nginx使用tcp代理 nacos2.X使用grpc代替http进行通信，所以默认的http连接配置不生效，grpc代替http有低延迟和高吞吐量的优点
stream {
upstream cluster {
   server 10.190.240.127:4333 weight=1;
   server 10.190.240.127:4336 weight=1;
   server 10.190.240.127:4339 weight=1;
}
server {
   listen 2111;
   proxy_pass cluster;
}
}
### 6.目前发现sentinel1.8.6配置系统保护规则不生效

### 7.配置sentinel流控规则持久化到nacos，格式
[
    {
        "resource": "paymentSQL",
        "limitApp": "default",
        "grade": 1,
        "count": 1,
        "strategy": 0,
        "controlBehavior": 0,
        "clusterMode": false
    }
]
resource：资源名称；
limitApp：来源应用；
grade：阈值类型，0表示线程数，1表示QPS；
count：单机阈值；
strategy：流控模式，0表示直接，1表示关联，2表示链路；
controlBehavior：流控效果，0表示快速失败，1表示Warm Up，2表示排队等待；
clusterMode：是否集群。

