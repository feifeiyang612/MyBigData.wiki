### Hive三种安装方式
* 内嵌模
* 本地模式
* 远程模式

### Hive数据类型
* 基本数据类型：TINYINT、SMALLINT、INT、BIGINT、BOOLEAN、FLOAT、DOUBLE、STRING
* 复杂数据类型：STRUCT、MAP、ARRAY

### Hive介绍参考博文
[https://www.cnblogs.com/benjamin77/p/10232561.html](https://www.cnblogs.com/benjamin77/p/10232561.html)

**_Hive安装后初始化元数据_**
````shell
schematool -dbType mysql -initSchema
````

**_创建库_**
````shell
create database test;
````

**_删除库_**
````shell
drop database test;
````

**_加载数据，将本地或者hdfs上数据导入hive表_**
````shell
LOAD DATA LOCAL INPATH '/path/to/local/files' OVERWRITE  INTO TABLE test;
````
有LOCAL表示从本地文件系统加载（文件会被拷贝到HDFS中）\
无LOCAL表示从HDFS中加载数据（注意：文件直接被移动！！！而不是拷贝！！！ 并且。。文件名都不带改的。。）\
OVERWRITE  表示是否覆盖表中数据（或指定分区的数据）（没有OVERWRITE  会直接APPEND，而不会滤重!）\
此外，如果加载同样文件名的文件，会被自动重命名。

**_Hive之explode函数_** 

_hive explode函数可以将一个array或者map展开，其中explode(array)使得结果中将array列表里的每个元素生成一行；explode(map)使得结果中将map里的每一对元素作为一行，key为一列，value为一列。_

### Hive分区表
  Hive中的表对应为HDFS上的指定目录，在查询数据时候，默认会对全表进行扫描，这样时间和性能的消耗都非常大。分区为HDFS上表目录的子目录，数据按照分区存储在子目录中。如果查询的where字句的中包含分区条件，则直接从该分区去查找，而不是扫描整个表目录，合理的分区设计可以极大提高查询速度和性能。\
当表中的数据量不断增大，查询数据的速度就会下降，这时也可以对表进行分区。表进行分区后，逻辑上表仍然是一张完整的表，只是将表中的数据存放到多个表空间（物理文件上），这样查询数据时，就不必要每次都扫描整张表，从而提升查询性能。\
_**注意:**_ 通过一个表的查询结果的数据插入到另一个表中: \
````shell 
from table_1 insert overwrite table table_2 select id,name,hobby; 
作用：1.复制表；2.可以作为中间表存在；
````

### Hive分桶表
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;分区提供了一个隔离数据和优化查询的可行方案，但是并非所有的数据集都可以形成合理的分区，分区的数量也不是越多越好，过多的分区条件可能会导致很多分区上没有数据。同时Hive会限制动态分区可以创建的最大分区数，用来避免过多分区文件对文件系统产生负担。鉴于以上原因，Hive还提供了一种更加细粒度的数据拆分方案：分桶表(bucket Table)。\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;分桶表会将指定列的值进行哈希散列，并对bucket（桶数量）取余，然后存储到对应的bucket（桶）中。

### Hive自定义函数UDF
参考博文：[https://www.cnblogs.com/swordfall/p/11167486.html](https://www.cnblogs.com/swordfall/p/11167486.html) \
实现过程参考：[https://blog.csdn.net/zmywei_20160707/article/details/81698542](https://blog.csdn.net/zmywei_20160707/article/details/81698542)
Hive中有3种UDF：

* UDF：操作单个数据行，产生单个数据行；
* UDAF：操作多个数据行，产生一个数据行；
* UDTF：操作一个数据行，产生多个数据行一个表作为输出；

#### 用户构建的UDF使用过程如下：

1. 继承UDF或者UDAF或者UDTF，实现特定的方法；
2. 将写好的类打包为jar，如LowerUDF.jar；
3. 进入到Hive shell环境中，输入命令add jar /home/hadoop/LowerUDF.jar注册该jar文件；或者把LowerUDF.jar上传到hdfs，hadoop fs -put LowerUDF.jar /home/hadoop/LowerUDF.jar，再输入命令add jar hdfs://hadoop01:8020/user/home/LowerUDF.jar；
4. 为该类起一个别名，create temporary function lower_udf as 'UDF.lowerUDF'；注意，这里UDF只是为这个Hive会话临时定义的；
5. 在select中使用lower_udf()；

#### Hive脚本运行方式：
````shell 
hive -e "hive sql"
hive -e "hive sql">aaa
hive -S -e "">aaa   # -S 代表静默模式，查询结果不显示只会追加到文件
hive -f file     # 指定运行含有sql的文件，运行结束不会进入hive cli
hive -i /home/my/hive-init.sql   # 指定运行含有sql的文件，运行结束会进入hive cli
hive> source file (在hive cli中运行)
````
#### Hive的Beelinee的使用
在需要被连接的节点上开启 hiveserver2
````shell 
nohup hiveserver2 &
````
在另一台机器节点上远程连接hive
````shell 
beeline -u jdbc:hive2://server1:10000/default -n root -p hive
````
