# DAS简介
DAS是一个集成了ORM，中心化配置，监控和分库分表能力的通用数据库访问框架。

DAS的宗旨是最小化开发人员负担，最大化开发人员效率。使用DAS能够快速高效开发符合安全规范的数据库应用，并随时获得技术支持。

接入DAS只需开发人员提供数据库连接配置给DAS支持人员，由DAS支持团队帮开发配置数据库，不需要开发这边投入任何人力。

使用DAS只要调用框架的API，无需配置额外的mapper或写接口。

# Das Console 文档目录
* 接入手册
  * [1 安装启动](https://github.com/ppdaicorp/das/wiki/DasConsole-%E5%AE%89%E8%A3%85%E5%90%AF%E5%8A%A8)
  * [2 跨环境同步功能](https://github.com/ppdaicorp/das/wiki/DasConsole-%E8%B7%A8%E7%8E%AF%E5%A2%83%E5%90%8C%E6%AD%A5%E5%8A%9F%E8%83%BD)
  * [3 接入配置中心接口一览](https://github.com/ppdaicorp/das/wiki/DasConsole-%E6%8E%A5%E5%85%A5%E9%85%8D%E7%BD%AE%E4%B8%AD%E5%BF%83%E6%8E%A5%E5%8F%A3%E4%B8%80%E8%A7%88)
    * [3.1 项目管理对接配置中心](https://github.com/ppdaicorp/das/wiki/DasConsole-%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E5%AF%B9%E6%8E%A5%E9%85%8D%E7%BD%AE%E4%B8%AD%E5%BF%83)
    * [3.2 物理库管理对接配置中心](https://github.com/ppdaicorp/das/wiki/DasConsole-%E7%89%A9%E7%90%86%E5%BA%93%E7%AE%A1%E7%90%86%E5%AF%B9%E6%8E%A5%E9%85%8D%E7%BD%AE%E4%B8%AD%E5%BF%83)
    * [3.3 逻辑库管理对接配置中心](https://github.com/ppdaicorp/das/wiki/DasConsole-%E9%80%BB%E8%BE%91%E5%BA%93%E7%AE%A1%E7%90%86%E5%AF%B9%E6%8E%A5%E9%85%8D%E7%BD%AE%E4%B8%AD%E5%BF%83)
    * [3.4 逻辑库映射对接配置中心](https://github.com/ppdaicorp/das/wiki/DasConsole-%E9%80%BB%E8%BE%91%E5%BA%93%E6%98%A0%E5%B0%84%E5%AF%B9%E6%8E%A5%E9%85%8D%E7%BD%AE%E4%B8%AD%E5%BF%83)
  * [4 接入统一登录](https://github.com/ppdaicorp/das/wiki/DasConsole-%E6%8E%A5%E5%85%A5%E7%BB%9F%E4%B8%80%E7%99%BB%E5%BD%95)
  * [5 配置文件说明](https://github.com/ppdaicorp/das/wiki/DasConsole-%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E8%AF%B4%E6%98%8E)

* 操作手册
  * [1 创建项目](https://github.com/ppdaicorp/das/wiki/DasConsole-%E5%88%9B%E5%BB%BA%E9%A1%B9%E7%9B%AE)
  * [2 生成代码](https://github.com/ppdaicorp/das/wiki/DasConsole-%E7%94%9F%E6%88%90%E4%BB%A3%E7%A0%81)
  * [3 代码转换](https://github.com/ppdaicorp/das/wiki/DasConsole-%E4%BB%A3%E7%A0%81%E8%BD%AC%E6%8D%A2)
  * [4 其他功能](https://github.com/ppdaicorp/das/wiki/DasConsole-%E5%85%B6%E4%BB%96%E5%8A%9F%E8%83%BD)
  * [5 权限说明](https://github.com/ppdaicorp/das/wiki/DasConsole-%E6%9D%83%E9%99%90%E8%AF%B4%E6%98%8E)

# Das Client文档目录
* 接入手册
  * [1 集成说明](https://github.com/ppdaicorp/das/wiki/DasClient-%E9%9B%86%E6%88%90%E8%AF%B4%E6%98%8E)
* 使用手册
  * [1 DasClient使用手册](https://github.com/ppdaicorp/das/wiki/DasClient-%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)
  * [2 SqlBuilder使用手册](https://github.com/ppdaicorp/das/wiki/DasClient-SqlBuilder%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)
  * [3 Hints使用手册](https://github.com/ppdaicorp/das/wiki/DasClient-Hints%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)
  * [4 DAO使用手册](https://github.com/ppdaicorp/das/wiki/DasClient-DAO-%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)
* DAS设计
  * [1 分库分表策略设计](https://github.com/ppdaicorp/das/wiki/DasClient-%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%E7%AD%96%E7%95%A5%E8%AE%BE%E8%AE%A1)
  * [2 Das Client整体设计](https://github.com/ppdaicorp/das/wiki/DasClient-%E6%95%B4%E4%BD%93%E8%AE%BE%E8%AE%A1)
  * [3 实体类设计](https://github.com/ppdaicorp/das/wiki/DasClient-%E8%A1%A8%E5%AE%9E%E4%BD%93%E5%92%8C%E6%9F%A5%E8%AF%A2%E5%AE%9E%E4%BD%93%E8%AE%BE%E8%AE%A1)

# DAS配置中心实现参考
拍拍贷
* [配置中心](https://github.com/ppdaicorp/das/wiki/定制化参考-配置中心)
* [配置加载](https://github.com/ppdaicorp/das/wiki/%E5%AE%9A%E5%88%B6%E5%8C%96%E5%8F%82%E8%80%83-%E9%85%8D%E7%BD%AE%E5%8A%A0%E8%BD%BD)
