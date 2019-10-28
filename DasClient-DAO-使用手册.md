# 简介
很多时候用户会把基于某个特定表的数据库访问方法放在同一个DAO里面集中维护。目前虽然`DasClient`提供了全面的数据库访问API，但从设计角度考虑，不希望用户继承。为了满足用户的需要，我们提供两种基于表的DAO方便用户继承和扩展：

1. **TableDao**
支持单表操作的DAO
2. **LogicDeletionDao**
支持单表逻辑删除操作的DAO

这两种DAO中都包含了基于Pojo的数据库方法，方法名和`DasClient`中基于Pojo的方法一致。由于所有方法操作的是同一类型的实体，因此DAO本身参数化为用户定义的实体类型。用户可以根据自己的情况任选。

# TableDao
方法简介:

| 方法| 说明|
| --- | --- |
| public T **queryByPk**(T pk, Hints...hints) throws SQLException| 按照主键进行查询。如果是分库分表的情况，需提供分库分表字段或指定具体的分片值或分片ID |
| public List<T> **queryBySample**(T sample, Hints...hints) throws SQLException|按照给定样例进行查询，样例中每个非空字段都会转换为相等（=）的匹配模式，并通过AND联合起来 |
| public List<T> **queryBySample**(T sample, PageRange range, Hints...hints) throws SQLException|按照给定样例进行查询，样例中每个非空字段都会转换为相等（=）的匹配模式，并通过AND联合起来。同时指定查询所在的页面和结果集排序方式|
| public long **countBySample**(T sample, Hints...hints) throws SQLException|按照给定样例进行统计，样例中每个非空字段都会转换为相等（=）的匹配模式，并通过AND联合起来|
| public int **insert**(T entity, Hints...hints) throws SQLException|插入一个记录|
| public int **insert**(List<T> entities, Hints...hints) throws SQLException| 插入一列记录，语法是`insert into xxx values(),(),,,` |
| public int[] **batchInsert**(List<T> entities, Hints...hints) throws SQLException|插入一列记录，利用JDBC本身提供的batch操作功能|
| public int **deleteByPk**(T pk, Hints...hints) throws SQLException|按主键进行删除。如果是分库分表的情况，需提供分库分表字段或指定具体的分片值或分片ID|
| public int **deleteBySample**(T sample, Hints...hints) throws SQLException|按照给定样例进行删除，样例中每个非空字段都会转换为相等（=）的匹配模式，并通过AND联合起来|
| public int[] **batchDelete**(List<T> entities, Hints...hints) throws SQLException|删除一列记录，利用JDBC本身提供的batch操作功能|
| public int **update**(T entity, Hints...hints) throws SQLException |更新一条记录|
| public int[] **batchUpdate**(List<T> entities, Hints...hints) throws SQLException|更新一列记录，利用JDBC本身提供的batch操作功能|
