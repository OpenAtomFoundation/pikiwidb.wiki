# 迁移工具介绍
## manifest生成工具
* 工具路径`./tools/manifest_generator`
* 工具作用：用来进行manifest的生成
## 增量同步工具
* 工具路径`./tools/pika_port`
* 工具作用：用来进行pika3.0与新pika3.1之间的数据同步
* [pika_port](https%3a%2f%2fgithub.com%2fQihoo360%2fpika%2fwiki%2fpika%e5%88%b0pika%e3%80%81redis%e8%bf%81%e7%a7%bb%e5%b7%a5%e5%85%b7)

# 升级前准备工作
* 为了提高pika的单机性能，新版的pika 3.1.0 像redis支持真正的多库模式，底层的存储方式和目录结构发生了较大变化，并且为了加强同步效率，pika同步使用了pb协议，所以新版pika3.1.0无法与之前版本pika直接建立主从同步，但是我们上面提供了两个工具可以对pika进行动态的升级，第一个准备工作就需要我们确认这两个工具可用
* 我们需要一份pika3.0.x 版本的dump数据。如果你的版本在3.0之前，请参照之前升级wiki将pika升级到3.0在升级到3.1

# 升级步骤
1. 首先我们在选定的新的部署pika的机器，将之前准备的dump目录拷过来，放在$db-path下一级目录db0下面
2. 然后使用manifest_generator工具，生成manifest文件，这样可以让新的pika产生和老的pika一样的binlog偏移量，需要指定$db-path/db0目录和$log-path/log_db0目录（相当于把老版的db和log合并到了新版的db0里面）
3. 这时候我们需要添加如下配置，就可以启用新版pika多db的特性。databases表示启动之后开启几个db，默认1个，最多8个 `instance-mode : classic`  `databases : 8 `
4. 这时候我们可以启动新的pika3.1.0，然后启动pika_port工具进行增量的主从同步；pika_port工具使用dump目录下的info文件里记录的ip port和file offset 当作源进行同步，目的是新pika3.1.0
5. 在pika_port工具启动之后，我们在info文件里面记录的pika上面使用info replication 打印出的数据里会发现新增了一条从库信息，他是pika_port工具模仿slave行为与源库进行交互，同时可以通过lag查看他的延迟
6. 当我们pika3.1进行增量同步的时候，可以对pika3.1进行添加从库操作，这样的话等到从库都同步完成之后，我们在源库上查看lag如果为0 或者是很小的时候我们可以将整个集群进行替换，把原来的集群替换掉，把新集群上线

# 注意事项
1. 当我们在拷贝dump目录的时候，最好先mv改名字，然后在进行远程同步，这可以防止dump目录在拷贝的时候覆盖而造成数据不一致的结果
2. 在我们使用manifest_generator工具的时候，他需要dump时候生成的info文件，所以在拷贝dump目录的时候，要保证info文件也移动到指定的目录底下
3. 使用manifest_generator的时候 $log-path/db0 目录如果存在是会报错的，所以不要新建db0目录，脚本会自动创建
4. pika_port增量同步工具需要依赖info文件里的ip port 和file offset进行同步。
5. pika_port会模仿slave与源库交互，所以他会进行trysync，当他请求的点位在源库过期的时候，就会触发全同步，会自动的使用-r 这个参数记录的目录来存放rsync全量同步的数据，如果不想让他自动的进行全同步，可以使用-e参数，当进行全同步的时候会返回-1，但是这时候rsync还是再继续，需要kill 本地的rsync进程，源库才会终止全量同步
6. pika_port进行增量同步是持续性的，不会断的，这个时候可以在源库上使用 info replication 查看slave的lag来确定延迟
7. pika_port工具支持多线程应用，根据key hash，如果是同一个key会hash到一个线程上去回放，可以保证同一个key的顺序