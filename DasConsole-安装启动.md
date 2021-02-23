#### 欢迎大家使用DAS-CONSOLE，以下步骤帮助您一步步搭建。
#### 在开始之前，您最少需要一台安装有JDK1.8的JAVA环境，一台安装有MySql的Windows或Linux服务器。
#### das-console 是一个基于springboot的web项目，以jar包运行，提供支持第三方配置中心等扩展服务。

## 使用最新版本，快速启动可以直接使用打好的jar
https://github.com/ppdaicorp/das/releases/tag/das-console3.0.0


## 一、获取 das-console的源码

&nbsp;&nbsp;&nbsp;&nbsp; 1、git clone https://github.com/ppdaicorp/das.git

&nbsp;&nbsp;&nbsp;&nbsp; 2、das-console-manager 依赖das-client， das-console-manager-default 是 das-console-manager 的缺省实现

&nbsp;&nbsp;&nbsp;&nbsp; 3、das-console-managerr-default 依赖 das-console-manager 这个jar包

## 二、创建数据库
&nbsp;&nbsp;&nbsp;&nbsp; 在MySQL上创建一个数据库。例如名字为`dal_test_3`的数据库。

## 三、安装项目
&nbsp;&nbsp;&nbsp;&nbsp; 1、https://github.com/ppdaicorp/das/releases 下载das-client的2.2.2版本，并运行命令放到本地maven仓库，例如下载到D盘，并运行如下命令：

```xml
mvn install:install-file -DgroupId=com.ppdai.das -DartifactId=das-client -Dversion=2.2.2 -Dpackaging=jar -Dfile=d:\das-client-2.2.2.jar
```

&nbsp;&nbsp;&nbsp;&nbsp; 2、在das-console-manager目录下运行 mvn clean install -Dmaven.test.skip=true

&nbsp;&nbsp;&nbsp;&nbsp; 3、在das-console-manager-default目录下运行 mvn clean package -Dmaven.test.skip=true

&nbsp;&nbsp;&nbsp;&nbsp; 4、springboot 命令 启动jar包  java -jar das-console-manager-default-1.0.0-SNAPSHOT.jar

# 四、配置初始化

&nbsp;&nbsp;&nbsp;&nbsp; 1、在浏览器打开 http://127.0.0.1:8080, das-console会检测jar包目录下是否存在dal.xml 和 datasource.xml 这两个配置文件，第一次启动没有这两个配置文件，所以会先跳转到如下页面进行配置信息的初始化，如果需要重新数据初始化，可以删除dal.xml 和 datasource.xml这两个配置文件，然后再重新刷新页面。
![安装1](https://github.com/ppdaicorp/das/blob/master/das-console-manager/doc/img/%E5%AE%89%E8%A3%85-1.png)

&nbsp;&nbsp;&nbsp;&nbsp; 2、填写项目使用的MySQl数据库信息，点击下一步，选择物理库，`注意`:初始化配置会在所选数据库先删除再新建das所需的表
![安装2](https://github.com/ppdaicorp/das/blob/master/das-console-manager/doc/img/%E5%AE%89%E8%A3%85-2.png)

&nbsp;&nbsp;&nbsp;&nbsp; 3、设置超级管理员密码，`注意`:超级管理员的用户名是 `admin`
![安装3](https://github.com/ppdaicorp/das/blob/master/das-console-manager/doc/img/%E5%AE%89%E8%A3%85-3.png)

&nbsp;&nbsp;&nbsp;&nbsp; 4、配置信息设置好之后，返回到登录页，使用超级管理员用户名`admin` 和之前设置的密码登录
![安装3](https://github.com/ppdaicorp/das/blob/master/das-console-manager/doc/img/%E5%AE%89%E8%A3%85-4.png)


