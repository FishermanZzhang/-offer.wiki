## hive 升级spark不兼容情况
### 1. 函数定义不一致
#### 1.1 hive bug
1. 日期问题 

在hive里执行以下两条语句，得到的结果不一样。
```
hive> select * from date_dim between (cast('2020-04-10' as date) - interval '1' day) and cast('2000-04-10' as date);
```
将查询出`2000-04-10`一条数据。
```
hive> select * from date_dim between date_add(cast('2020-04-10' as date), -1) and cast('2000-04-10' as date);
```
将查询出`2000-04-09`、`2000-04-10`两条数据。

而在spark sql里执行结果一样，都是两条数据。

并且，在高版本hive（3.1.2版本）上测试，也是两条数据。

2. stddev_samp问题

语句 `select stddev_samp(1);`
- 在hive上执行返回0
- 在spark上执行返回NaN， [Nan规则参考](https://spark.apache.org/docs/3.0.0-preview/sql-ref-nan-semantics.html)
   
#### 1.2 函数定义升级
`select stddev_samp(1);`
- 在hive-2.0.1上执行返回0
- 在spark-3.0.1上执行返回NaN
- 在hive-3.1.2上执行返回Null
### 2. 除法定义升级
hive-2.0.1
```
hive> select 2/3.0;
0.6666666666666666
hive> select 2/3;
0.6666666666666666
```

hive-3.1.2 
```
hive> select 2/3.0;
0.666667
hive> select 2/3;
0.6666666666666666
```
spark-3.0.1
```
spark-sql> select 2/3.0;
0.666667
spark-sql> select 2/3;
0.6666666666666666
```
hive-2.0.1 在`2/3.0`问题上与spark-3.0.1 不同。 但是高版本的hive 和spark-3.0.1 一致。
### 3. spark 隐式把常量浮点数转成decimal
> 1.在spark-sql 中会把浮点数隐形的转成decimal。（注：云主机和自动搭建的spark， 生成decimal精度不一致） 2. 在hive-3.1.2中会把浮点数隐形的转成decimal。3. 在hive-2.0.1 中浮点数默认为double。
> 所以在计算时，一些提供了默认值的sql语句，最后的结果的数据类型可能不一致。如q75.sql

在合并(去重)`相同`行的时候，由于double存在精度问题，不能合并。
decimal 由于有精度控制，计算数值是相等的（如果decimal 精度过高也会退化为double问题），因而可以合并。

因此**hive升级到spark 过程中，必须使用decimal 代替浮点数**， 例如使用 `cast(0.0 as decimal(7.2))` 代替 `0.0`。 
### 4. spark bugs【需要注意spark-sql 语法】
1. 缺少必要的alias
```
create table a (col1 decimal(18,3), col2 decimal(18,5));
create table b as select col1*col2 from a;  // 这样建出的表b的字段名是“c0”
```
第二条语句在spark-sql中报错，在hive中执行成功。

如果在spark-sql中这样创建表，就能成功：
```
create table b as select col1*col2 as col3 from a; // 这样建出的表b的字段名是“col3”
```
spark相关代码在：HiveExternalCatalog.scala中函数verifyDataSchema()。

2. spark bugs
* year 问题
`spark-sql> select d_year as year from tpcds_orc_5.date_dim`
则会报出 `ParseException: no viable alternative at input 'year'`
详见： https://issues.apache.org/jira/browse/SPARK-28767
在自主搭建的机器上则正常的。

## 校验程序
### 增加对double 类型的支持
    实现方法参考：https://github.com/cloudnativecube/octopus/issues/7#issuecomment-742441211


