# gtid限制
```
1、非事务性存储引擎
2、CREATE TABLE ... SELECT statements.
3、Temporary tables
4、必须开启 --enforce-gtid-consistency 来阻止可能会引起主从复制异常的sql
5、sql_slave_skip_counter 不支持
6、mysqldump会记录全局gtid位置，导出导入的时候需要注意
7、5.6.7之前的版本mysql_upgrade 必须跟着--write-binlog=OFF才可以运行，5.6.7之后默认为--write-binlog=OFF
```