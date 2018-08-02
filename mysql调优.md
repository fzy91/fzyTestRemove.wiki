超过指定行数的扫描查询开关
 show variables like '%min_examined_row_limit%';


设置开启MySQL慢日志参数
进入MySQL，输入以下命令或者在MySQL的启动配置文件里面修改或者给MySQL添加启动参数，进入MySQL后的修改如下：
1
2
3	set global long_query_time=0.1;
set global log_queries_not_using_indexes=on;
set global slow_query_log = on;


最基本的分析工具就是MySQL自带的mysqldumpslow，比较优秀的有mysqlsla(Perl脚本)和pt-query-digest(Perl脚本)

它的输出格式细节可以关注MySQL explain format，在输出中最要注意的是：
1. type：ALL是效率最差，最要注意的
2. key：是否有使用Key，key长度如何
3. Extra：最好不要出现filesort以及temporary，最主要是要关注在orderby和groupby。

