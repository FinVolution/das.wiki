# Das Client集成说明
## 简介
本文将介绍如何从零构建一个DAS应用。

### 1. 构建数据库
根据你的应用业务需求在MySQL或者SQLServer数据库上建立库和表。

### 2. 在das-console中配置物理数据库和逻辑数据库，并生成`das.xml`和`datasource.xml`文件
在das-console中，建立das项目，然后将步骤1构建的数据库信息配置到物理数据库和逻辑数据库。配置完成后，生成并下载`das.xml`和`datasource.xml`文件。详细步骤参见：[DasConsole-创建项目](DasConsole-创建项目%5B1%5D)。

### 3. das-console中生成实体类java文件
在das-console中，为每个数据表或查询生成一个java文件。详细步骤参见：[DasConsole-生成代码](DasConsole-生成代码%5B2%5D)。

### 4. 配置java工程
创建java工程，在你的`pom.xml`中加入das依赖：
```xml
<dependency>
    <groupId>com.ppdai.das</groupId>
    <artifactId>das-client</artifactId>
    <version>1.0</version>
</dependency>
```
:bulb: das-client已包含jdbc驱动，你无需手动加入。
然后将步骤3生成的实体类的java代码拷贝入你的java工程。

在配置完毕之后，在das-console中生成在实体类的java代码。详细步骤参见：[DAS console说明](DasConsole-%E7%94%9F%E6%88%90%E4%BB%A3%E7%A0%81%5B2%5D)。

将[步骤2](### 2. 在das-console中配置物理数据库和逻辑数据库，并生成`das.xml`和`datasource.xml`文件)生成的`das.xml`和`datasource.xml`文件拷贝到工程的`resources`目录。

### 5. 开始编写代码
我们现在可以利用DAS提供的API开始编写代码。API使用请参见：[DAS Client使用说明](DasClient-使用手册)