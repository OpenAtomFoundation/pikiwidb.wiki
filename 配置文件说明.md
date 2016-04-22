一般把这个配置文件命名为pika.conf，下面是pika.conf的例子

~~~
# Pika port
port : 9221
# Thread Number
thread_num : 1
# Pika log path
log_path : ./log/
# Pika glog level
log_level : 0
# Pika db path
db_path : ./db/
# Pika write_buffer_size
write_buffer_size : 268435456
# Pika timeout
timeout : 60
# Requirepass
requirepass :
# Userpass
userpass :
# User Blacklist
userblacklist :
# Dump Prefix
dump_prefix :
# daemonize  [yes | no]
#daemonize : yes
# Dump Path
dump_path : ./dump/
# pidfile Path
pidfile : ./pika.pid
# Max Connection
maxconnection : 20000
# the per file size of sst to compact, defalut is 20M
target_file_size_base : 20971520
# Expire_logs_days
expire_logs_days : 7
# Expire_logs_nums
expire_logs_nums : 10
# Root_connection_num
root_connection_num : 2
# Slowlog_log_slower_than
slowlog_log_slower_than : 10000
# slave-read-only(yes/no, 1/0)
slave_read_only : 0
# Pika db sync path
db_sync_path : ./dbsync/
# db sync speed(MB) max is set to 125MB, min is set to 0, and if below 0 or above 125, the value will be adjust to 125
db_sync_speed : -1

###################
## Critical Settings
###################
# binlog file size: default is 100M,  limited in [1K, 2G]
binlog_file_size : 104857600
# Compression
compression : snappy
~~~
下面分别解释各个配置选项的意思：

~~~
port: 表示的是服务器启动的端口号，客户端通过这个端口号和服务端连接
thread_num: 表示的是服务端执行用户连接命令的工作线程的数量（dispatch线程接受用户端，然后分发给thread_num个工作线程负责）
log_path: 存放日志的目录
log_level：日志打印的级别，分为0，1，2三个级别，分别对应DEBUG，INFO和WARNING，推荐配置为1；ERROR为slowlog日志保留了，不算在内；
db_path：数据库的目录
write_buffer_size: 底层存储引擎rocksdb的的memtable的大小限制
time_out：客户端（包括从节点客户端）与服务端的自动失效时间。在time_out时间内如果没有交互，则该客户端会被服务端摘除
requirepass：管理员客户端，主从节点通信的密码
userpass：普通客户端的密码
userblacklist: 需要管理员权限才能执行的命令，如shutdown,flushall, slaveof等
dump_prefix: dump出的数据库目录的命名前缀
daemonize：是否配置为守护进程
pidfile：用该文件保存守护进程的id
maxconnection：服务器最大的连接数
target_file_size_base: 底层rocksdb的sst文件的大小
expire_logs_days: log日志的过期时间，以天为单位
expire_logs_nums: log日志的过期数量，若当前log的数量大于expire_logs_nums，则认为删除expire_logs_nums之前的log是安全的
root_connection_num：管理员权限客户端的数量限制
slave_read_only：配置服务器是否可写
db_sync_path：主从节点全同步时，用于传送主从数据库的存放路径，主从节点会分别对应为db_sync_path／master和db_sync_path/slave
binlog_file_size: 单个binlog文件的大小限制，一般为100M;binlog文件存放的是改变数据库的命令纪录
compression：roskdb构造sst文件时采用的压缩策略
~~~