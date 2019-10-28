# 简介
很多时候用户会把基于某个特定表的数据库访问方法放在同一个DAO里面集中维护。目前虽然`DasClient`提供了全面的数据库访问API，但从设计角度考虑，不希望用户继承。为了满足用户的需要，我们提供两种基于表的DAO方便用户继承和扩展：

1. **TableDao**
支持单表操作的DAO
2. **LogicDeletionDao**
支持单表逻辑删除操作的DAO

这两种DAO中都包含了基于Pojo的数据库方法，方法名和`DasClient`中基于Pojo的方法一致。由于所有方法操作的是同一类型的实体，因此DAO本身参数化为用户定义的实体类型。用户可以根据自己的情况任选。

# TableDao简介:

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

# LogicDeletionDao简介:
### 一般原则：
* 逻辑删除含义

逻辑删除是指在发起删除操作的时候，并不实际删除底层记录，而是在记录某些字段上**设置特殊标记**，通过这种标记，标明记录处于删除状态。

* 参数校验

在调用数据库操作的时候，如果记录本身是删除状态的话，是不参与操作的。如果传入的参数包含删除标记，则直接报错。

* 结果过滤

dao提供的查询方法会加上排除已删除记录的条件，返回结果中如果包含已删除数据，则直接过滤掉。

### 方法简介
`LogicDeletionDao`继承自[`TableDao`](DasClient-DAO-%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C/_edit#tabledao%E7%AE%80%E4%BB%8B)，因此具有`TableDao`所有的方法。每种方法都会做参数校验或结果过滤。
