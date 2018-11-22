## 项目名称：
pika_port

## 项目作者：
alexstocks：[https://github.com/alexstocks](https://github.com/alexstocks)

## 项目地址：
* 适用于Pika3.0+的工具代码：
[https://github.com/ipixiu/pika-tools/tree/master/pika_port](https://github.com/ipixiu/pika-tools/tree/master/pika_port)
* 适用于Pika2.3.4 ~ 2.3.6的工具代码：
[https://github.com/divebomb/pika/tree/master/tools/pika_port](https://github.com/divebomb/pika/tree/master/tools/pika_port)

## 功能：
将Pika中的数据在线迁移到Redis（支持全量、增量同步）

## 开发背景：
之前Pika项目官方提供的pika_to_redis工具仅支持离线将Pika的DB中的数据迁移到Redis, 且无法增量同步，该工具可以直接伪装为一个Pika的从库，将主库数据通过同步获取并转发给Redis，同时并支持增量同步


## 实现：
### trysync线程
1. 尝试与主库建立同步关系  
2. 如果需要全同步，则在接收到master的db之后，启动migrator和sender线程将db里面的数据发送给Redis  
3. 启动Slaveping线程定期给主库发送心跳，完成建立主从关系

### binlog_receiver线程
1. 接收主库发送过来的binlog并且将其解析成redis命令
2. 将redis命令转发给Redis

### migrator线程
1. 扫描不同数据类型的分库
2. 将key进行解析成响应数据redis指令
3. 将解析好的redis指令加载到sender的发送buf中

### sender线程
1. 从发送buf中读取数据，以非阻塞方式向redis发送数据
2. 接收redis返回的结果并解析，如果出现错误则显示错误结果

## 使用帮助：
```
Usage: 
       pika_port [-h] [-t local_ip -p local_port -i master_ip -o master_port
                  -m forward_ip -n forward_port -x forward_thread_num -y forward_passwd]
                  -f filenum -s offset -w password -r rsync_dump_path  -l log_path
        -h     -- show this help
        -t     -- local host ip(OPTIONAL default: 127.0.0.1)
        -p     -- local port(OPTIONAL)
        -i     -- master ip(OPTIONAL default: 127.0.0.1)
        -o     -- master port(REQUIRED)
        -m     -- forward ip(OPTIONAL default: 127.0.0.1)
        -n     -- forward port(REQUIRED)
        -x     -- forward thread num(OPTIONAL default: 1)
        -y     -- forward password(OPTIONAL)
        -f     -- binlog filenum(OPTIONAL default: local offset)
        -s     -- binlog offset(OPTIONAL default: local offset)
        -w     -- password for master(OPTIONAL)
        -r     -- rsync dump data path(OPTIONAL default: ./rsync_dump)
        -l     -- local log path(OPTIONAL default: ./log)
        -b     -- max batch number when port rsync dump data (OPTIONAL default: 512)
        -d     -- daemonize(OPTIONAL)
  example: ./pika_port -t 127.0.0.1 -p 12345 -i 127.0.0.1 -o 9221 -m 127.0.0.1 -n 6379 -x 7 -f 0 -s 0 -w abc -l ./log -r ./rsync_dump -b 512 -d
```

