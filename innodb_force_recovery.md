# # 说明
```
为了检查数据库页面损坏，可以使用 SELECT ... INTO OUTFILE进行验证，通常情况下，通过这种方式恢复的数据是完整的，严重损坏的情况下，可能会导致SELECT * FROM tbl_name 或者innodb后台线程操作崩溃或者中断，甚至可能会导致innodb前滚恢复崩溃。在这种情况下，可以使用 innodb_force_recovery选项强制innodb存储引擎在启动时阻止后台操作运行，从而能够dump相关的表，使用方式为在配置文件[mysqld]下增加innodb_force_recovery=1
```
# 注意
```
紧急情况下，只有设置innodb_force_recovery为大于0的值，从而能够启动innodb引擎并且转储数据，在做这些之前，需要确保数据库有备份，以备能够重新创建数据库。值大于等于4可能会永久损坏数据文件，所以在生产环境如果启用大于4的值，最好先在单独的物理副本上测试设置该值。正常情况下，应该逐步增加innodb_force_recovery的值，且每次递增1。

innodb_force_recovery默认设置为0。允许的非0值为1至6，较大的值包含较小的值的功能。例如3包含1和2的所有功能
在设置为3或者更小的值的情况下如果能正常转储表，是相对安全的，只会损失个别页面上的一些数据的丢失。大于等于4的情况下，数据文件可能会永久损坏。6被认为是最危险的，因为此时数据库页面是离线状态，可能会影响b树和其他的数据库结构。

作为一种保护措施，当innodb_force_recovery值大于0时会阻止insert,update,delete操作。大于4的情况下数据库开启read-only模式
```
# 各值功能
```
1 (SRV_FORCE_IGNORE_CORRUPT)
在检测到坏页的情况下继续让实例继续运行，尝试使SELECT * FROM tbl_name跳过损坏的索引记录或者数据页，有助于转储表
2 (SRV_FORCE_NO_BACKGROUND)
防止主线程和清除线程运行，如果在清除操作期间发生崩溃，此恢复值会阻止该清楚操作运行
3 (SRV_FORCE_NO_TRX_UNDO)
崩溃恢复后不运行事务回滚
4 (SRV_FORCE_NO_IBUF_MERGE)
阻止合并插入缓冲区合并操作。如果插入缓冲区合并可能会导致崩溃发生，则不运行。不计算表的统计信息。这个值可能会永久损坏数据库文件。使用此值后，准备删除和重建辅助索引。设置innodb存储引擎为只读。
5 (SRV_FORCE_NO_UNDO_LOG_SCAN)
启动数据库时不查看undo日志，innodb会将不完整的事务当作提交状态。这个值可能会永久损坏数据文件。设置innodb为只读。
6 (SRV_FORCE_NO_LOG_REDO)
不执行与恢复有关的重做日志向前滚动。此值可能会永久损坏数据文件。使数据库页面处于过时状态。可能会反向损坏b树索引和其他数据库结构。设置innodb为只读。
```
# 案例
```
你可以从表中进行select转储。小于3的情况能够进行drop和create table，5.7.17之前的版本在值大于3的情况下可以create 和drop table，从5.7.18开始drop table在大于4的情况下不允许。

如果你已经知道给定的表在回滚时发生崩溃，你可以删除它。如果由于大量导入或者alter table导致的失控回滚，可以通过杀掉mysql实例进程，然后设置 innodb_force_recovery为3来拉起数据库不进行回滚，然后删除掉引起失控回滚的表。

如果损坏部分影响转储整个表的数据内容，那么可以尝试使用ORDER BY primary_key DESC方式转储损坏块儿之后的内容
```