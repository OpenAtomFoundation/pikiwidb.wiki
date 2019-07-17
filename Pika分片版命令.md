## Pika自版本3.1.1起开始对分片做了一系列支持，在分片模式下我们允许手动添加和删除Partition，并且支持不同Pika实例间Partition级别的同步，同步状态也是按照Partition级别进行展示，为此我们为分片模式添加了一系列的命令.

### 1.`pkcluster info`命令：
作用:用于展示Partition的同步信息(包括Binlog偏移量，主从身份等)

`pkcluster info slot`: 查看默认table中所有Partition的同步信息

`pkcluster info slot table0:0`: 查看table0下ID为0的Partition的同步信息


### 1.`pkcluster addslots`命令：

作用:在默认table中添加指定ID的Partition，ID的区间为[0，default-partition-num - 1]，支持以下三种指定ID的语法

`pkcluster addslots 0-2`: 在默认的table中添加id为0,1,2的三个Partition

`pkcluster addslots 0-2,3`: 在默认的table中添加id为0,1,2,3的四个Partition

`pkcluster addslots 0,1,2,3,4`: 在默认的table中添加id为0,1,2,3,4的五个Partition


### 2.`pkcluster delslots`命令：

作用:在默认table中删除指定ID的Partition，ID的区间为[0，default-partition-num - 1]，支持以下三种指定ID的语法

`pkcluster delslots 0-2`: 在默认的table中删除id为0,1,2的三个Partition

`pkcluster delslots 0-2,3`: 在默认的table中删除id为0,1,2,3的四个Partition

`pkcluster delslots 0,1,2,3,4`: 在默认的table中删除id为0,1,2,3,4的五个Partition


### 3.`pkcluster slotsslaveof`命令：

作用:用于默认table下某些Partition向其他Pika实例对应Partition发起同步数据请求或者取消同步请求，指定Partition的语法和上面addslots/delslots类似，但是这个命令中还支持使用all，表示默认table下的所有Partition

`pkcluster slotsslaveof no one  [0-3,8-11 | all]` 指定的Partition断开主从同步

`pkcluster slotsslaveof ip port [0-3,8,9,10,11 | all]` 指定的Partition建立主从同步

`pkcluster slotsslaveof ip port [0,2,4,6,7,8,9 | all] force` 指定的Partition进行全同步