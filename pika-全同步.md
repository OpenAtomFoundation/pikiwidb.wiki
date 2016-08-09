## 背景
### 1.Pika Replicate
- pika支持master/slave的复制方式，通过slave端的slaveof命令激发
- salve端处理slaveof命令，将当前状态变为slave，改变连接状态
- slave的trysync线程向master发起trysync，同时将要同步点传给master
- master处理trysync命令，发起对slave的同步过程，从同步点开始顺序发送binlog或进行全同步

### 2.Binlog
- pika同步依赖binlog
- binlog文件会自动或手动删除
- 当同步点对应的binlog文件不存在时，需要通过全同步进行数据同步

## 全同步
### 1. 简介
- 需要进行全同步时，master会将db文件dump后发送给slave
- 通过rsync的deamon模式实现db文件的传输

### 2. 实现逻辑
1. slave在trysnc前启动rsync进程启动rsync服务
1. master发现需要全同步时，判断是否有备份文件可用，如果没有先dump一份
1. master通过rsync向slave发送dump出的文件
1. slave用收到的文件替换自己的db
1. slave用最新的偏移量再次发起trysnc
1. 完成同步
![slave执行过程](http://ww4.sinaimg.cn/large/c2cd4307gw1f6m745c6kaj20oq09qwfb.jpg)
![master执行过程](http://ww1.sinaimg.cn/large/c2cd4307gw1f6m742cg4bj20me08qt99.jpg)

### 3. Slave连接状态
- No Connect：不尝试成为任何其他节点的slave
- Connect：Slaveof后尝试成为某个节点的slave，发送trysnc命令和同步点
- Connecting：收到master回复可以slaveof，尝试跟master建立心跳
- Connected: 心跳建立成功
- WaitSync：不断检测是否DBSync完成，完成后更新DB并发起新的slaveof
![slave状态变化](http://ww2.sinaimg.cn/large/c2cd4307gw1f6m742ury4j20hn0drdgu.jpg)

