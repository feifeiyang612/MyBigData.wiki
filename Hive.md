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