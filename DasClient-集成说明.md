# Das Client集成说明
## 简介
本文将介绍如何从零构建一个DAS应用。

### 1. 构建数据库
根据你的应用业务需求在MySQL或者SQLServer数据库上建立库和表。

### 2. 配置物理数据库和逻辑数据库
在das-console中，将步骤1构建的数据库信息配置到物理数据库，然后配置逻辑数据库。逻辑数据库配置之后在das-console中生成在实体类的java代码。详细步骤参见：[DAS console说明](http://git.ppdaicorp.com/das/client/wikis/das-console%E8%AF%B4%E6%98%8E)。

### 3. 配置java工程依赖
在你的`pom.xml`中加入：
```xml
<dependency>
    <groupId>com.ppdai.das</groupId>
    <artifactId>das-client</artifactId>
    <version>1.0</version>
</dependency>
```
:bulb: das-client已包含jdbc驱动，你无需手动加入。
然后将步骤2生成的实体类的java代码拷贝入你的java工程。

### 4. 配置文件
将[dal.xml](http://git.ppdaicorp.com/das/client/snippets/25)和[datasource.xml](http://git.ppdaicorp.com/das/client/snippets/26)

### 4. 开始编写代码
我们现在可以利用DAS提供的API开始编写代码。API使用请参见：[DAS Client使用说明](http://git.ppdaicorp.com/das/client/wikis/dasclient%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)