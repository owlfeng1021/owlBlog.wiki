# 部署owlBlog 有两种方式
##  一种是把源码下载然后使用maven打包
##  另一种是使用我配置好的docker镜像 可以在没有jdk的环境下运行(只集成了jdk环境 以后我会添加其他的)

### 使用maven打包 (选用)
#### 安装jdk (必须)
#### 安装maven (必须)
#### 部署mysql数据库 (必须)
自己修改工程里面的配置文件 
在数据库里面添加一个关于owlBlog的数据库
mysql用户名是root 密码是root 
> 启动命令 需要修改最后的参数 根据profile里面的参数调整
``` shell
java -jar owlBlog-1.0-SNAPSHOT.jar --spring.profiles.active=profile
```

### 使用docker镜像 (选用)
#### 部署mysql数据库  (必须)
在数据库里面添加一个关于owlBlog的数据库
mysql用户名是root 密码是root 


