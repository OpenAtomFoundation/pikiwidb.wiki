## Pika自版本3.1.1起开始对分片做了一系列支持，为此我们为分片模式添加了一系列的命令.

在Pika分片版本我们引入了Table的概念，一个Table下面可以有若干个Partition(Partition的数量受配置文件中default-partition-num限制)客户端过来的读写请求会根据Key进行CRC32运算然后模default-partition-num，然后打到对应的Partition上执行.

用分片模式启动，Pika会为我们创建一个默认的Table(名称为db0)，用户可以执行addslots命令向这个Table上增加Partition，Pika会将Table对应的Partition信息记录到db-path目录下的meta文件里.

不同Pika实例之间的Partition是可以同步数据的，Partition的身份可以是主可以是从，也可以既是主也是从，一旦Partition有从的身份那么就是不可写的.

### 1.`pkcluster info`命令：
作用:用于展示Partition的同步信息(包括Binlog偏移量，主从身份等)

`pkcluster info slot`: 查看默认table中所有Partition的同步信息

`pkcluster info slot table0:0`: 查看table0下ID为0对应Partition的同步信息


### 2.`pkcluster addslots`命令：

作用:在默认table中添加指定ID的Partition，ID的区间为[0，default-partition-num - 1]，支持以下三种指定ID的语法

`pkcluster addslots 0-2`: 在默认的table中添加id为0,1,2的三个Partition

`pkcluster addslots 0-2,3`: 在默认的table中添加id为0,1,2,3的四个Partition

`pkcluster addslots 0,1,2,3,4`: 在默认的table中添加id为0,1,2,3,4的五个Partition


### 3.`pkcluster delslots`命令：

作用:在默认table中删除指定ID的Partition，ID的区间为[0，default-partition-num - 1]，支持以下三种指定ID的语法

`pkcluster delslots 0-2`: 在默认的table中删除id为0,1,2的三个Partition

`pkcluster delslots 0-2,3`: 在默认的table中删除id为0,1,2,3的四个Partition

`pkcluster delslots 0,1,2,3,4`: 在默认的table中删除id为0,1,2,3,4的五个Partition


### 3.`pkcluster slotsslaveof`命令：

作用:用于默认table下某些Partition向其他Pika实例对应Partition发起同步数据请求或者取消同步请求，指定Partition的语法和上面addslots/delslots类似，但是这个命令中还支持使用all，表示默认table下的所有Partition

`pkcluster slotsslaveof no one  [0-3,8-11 | all]` 指定的Partition断开主从同步

`pkcluster slotsslaveof ip port [0-3,8,9,10,11 | all]` 指定的Partition建立主从同步

`pkcluster slotsslaveof ip port [0,2,4,6,7,8,9 | all] force` 指定的Partition进行全同步