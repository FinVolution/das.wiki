# 简介
本文介绍了拍拍贷内部如何基于Apollo配置中心定制化DAS，为有类似需求的公司提供实施参考。

## 背景
DAS客户端应用程序启动时，需要获取逻辑数据库和物理数据库的信息来创建数据库连接池。缺省的基于das.xml和datasource.xml的获取方式在一般的场景下虽然足够使用，但存在诸多限制，例如如何区分不同环境的同名配置文件，如何防止数据库连接串泄露，如何动态修改，切换数据源等等。为解决上述问题，DAS客户端提供ClientConfigureLoader来允许用户提供自定义的配置获取方式。

拍拍贷内部的DAS客户端利用拍拍贷现有的Apollo环境提供了拍拍贷自身的ClientConfigureLoader实现。

Apollo是目前较流行的配置中心，其配置层次结构application，Namespace和properties。其中application下面可以存在多个Namespace（简称NS），每个Namespace以properties的格式存放多个配置项

在用户配置逻辑数据库，物理数据库和创建应用的时候，DAS Console会先写自身的数据库，再向Apollo同步数据，将配置信息写入对应的apollo application中。

# 配置项说明

## 命名规则
1. Apollo公共name space的名字要求为全局唯一，为了避免冲突，所有用到namespace的地方，我们都增加das相关的前缀。namespace都是公有。
1. apollo application和name space的名字是单词直接用-连接。例如，das-application-groups
1. name space由固定前缀+实际名字组成。例如，das-my-order
1. Name space中的配置项的属性名是驼峰方式。例如，applicationList

## 全局配置说明

| 实体类型 | Apollo Application Name | 说明 | Name Space前缀 |
| ----- | ----- | ----- | ----- |
| Dal Team | global-das-teams | 存放全部的Dal Team | das-tm- |
| MySql物理数据库配置 | global-mysql-datasource | 存储物理数据库的链接属性 | das-my- |
| SqlServer物理数据库配置 | global-sqlserver-datasource | 存储物理数据库的链接属性 | das-ms- |
| 分库分表策略 | das-sharding-strategies | 存放公共的分库分表策略配置 | das-ss- |
| 应用组配置 | das-application- | 存放所有应用组配置 | das-ag- |
| 数据连接池配置 | global-datasource-pool-config | 全局唯一数据连接池配置信息 |
| 服务器查找表 | das-sever-lookup-table | 存放所有服务器对应的IP和Port | das-sv- |
| 服务器组配置 | das-server-groups | 存放所有服务器组 | das-sg- |

# 配置项说明
## 数据库连接池配置
全局唯一数据连接池配置信息

Apollo Application：global-datasource-pool-config
```
Namespace = datasource-pool-config  Collapse source
testWhileIdle = truetestOnBorrow = true
testOnReturn = false
validationQuery = "SELECT 1"
validationInterval = 30000
timeBetweenEvictionRunsMillis = 30000
maxActive = 100
minIdle = 0
maxWait = 10000
initialSize = 1
removeAbandonedTimeout = 60
removeAbandoned = true
logAbandoned = true
minEvictableIdleTimeMillis = 30000
mysqlOption = rewriteBatchedStatements=true;allowMultiQueries=true;useUnicode=true;characterEncoding=UTF-8;
sqlServeOption = sendTimeAsDateTime=false;sendStringParametersAsUnicode=false;
```

## 物理库配置
物理数据库配置会按照数据库类型区分为MySql与SqlServer，每种类型的数据库会对应一个Apollo应用。

每个具体的物理数据库配置会对应于特定数据库应用下的Name Space，名字是物理数据库的名字，也即连接串名字，connectionName。

### MySql
Apollo Application：global-mysql-datasource

Name space前缀：das-my-

### SqlServer
Apollo Application：global-sqlserver-datasource

Name space前缀：das-ms-

### 样例
例如连接串名字为order的数据库，配置为：

Namespace = das-my-order 
```
userName = dev
password = abc123
host = 12.12.12.12
port = 3306
dbName = order_shard_0
driverClassName = com.mysql.jdbc.Driver
```