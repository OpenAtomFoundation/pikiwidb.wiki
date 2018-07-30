#### config [get | set | rewrite]
在服务器配置中，支持参数的get、set、rewrite，支持的参数如下：

-|GET| SET
---|---|---
timeout                |o|o 
requirepass            |o|o 
loglevel               |o|o 
slowlog-log-slower-than|o|o 
root-connection-num    |o|o 
identify-binlog-type   |o|o
maxmemory              |o|×
write-buffer-size      |o|× 
thread-num             |o|× 
port                   |o|× 
db-path                |o|× 
daemonize              |o|×


#### purgelogsto [write2file-name]
purgelogsto为pika原创命令，功能为手动清理日志，类似mysql的purge master logs to命令，该命令有多重检测机制以确保日志一定为安全清理

#### client list
与redis相比，展示的信息少于redis

#### client kill all
pika原创命令，功能为杀死当前所有链接（不包括同步进程但包含自己）

#### 慢日志
与redis不同，pika的慢日志存放在error log中，方便分析

#### readonly [on | off ]
pika将readonly配置从config set命令中独立出来变为独立命令，不同的是pika的readpnly对主库同样有效

#### bgsave
类似redis的bgsave，先生成一个快照，然后再将快照数据进行备份，备份文件存放在dump目录下

#### dumpoff
强行终止正在执行的dump进程(bgsave)，执行该命令后备份会立即停止然后在dump目录下生成一个dump-failed文件夹

#### delbackup
删除dump目录下除正在使用（全同步中）的db快照外的其他快照
