#### 接入配置中心接口一览 


## 一、配置统一登录的地址

&nbsp;&nbsp;&nbsp;&nbsp; 在"application-dev.properties"配置文件里修改"openapi.sso.login.url"的值

## 二、实现接口方法
&nbsp;&nbsp;&nbsp;&nbsp; 需要实现LoginProvider接口的两个方法

|方法名|说明|参数|
|:-|:-|:-|
|getUserIdentityByWorkName|如果使用统一登录无需注册新用户，管理员从查询接口获取用户信息并添加到DAS|String|
|getUserIdentity|获取当前统一登录用户信息|HttpServletRequest， HttpServletResponse|

## 三、添加新用户

&nbsp;&nbsp;&nbsp;&nbsp; 1、当已经完成上面的步骤一、二，需要首先用admin(超级管理员)登录系统(http://127.0.0.1:8080/login)
添加用户到DAS系统

&nbsp;&nbsp;&nbsp;&nbsp; 2、admin用户登录之后，在用户管理页添加系统用户，如图所示

![img](https://github.com/ppdaicorp/das/blob/master/das-console-manager/doc/img/%E6%8E%A5%E5%85%A5%E7%BB%9F%E4%B8%80%E7%99%BB%E5%BD%95-2.png)

&nbsp;&nbsp;&nbsp;&nbsp; 3、如果当前用户已经登录到公司系统，但没有添加到das系统，会显示如下提示页面

![img](https://github.com/ppdaicorp/das/blob/master/das-console-manager/doc/img/%E6%8E%A5%E5%85%A5%E7%BB%9F%E4%B8%80%E7%99%BB%E5%BD%95-1.png)
