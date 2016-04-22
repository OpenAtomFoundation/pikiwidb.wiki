##readonly
该命令用户设置服务器的写权限；执行方式为：
1）“readonly on”  
2）“readonly off”  
3）“readonly 1”   
4）“readonly 0”
其中1）和3）等奖，2）和4）等价

~~~
xxx.qihoo.net:8221> set a b
OK
xxx.qihoo.net:8221> get a
"b"
xxx.qihoo.net:8221> readonly 1
OK
xxx.qihoo.net:8221> set a c
(error) ERR Server in read-only
xxx.qihoo.net:8221> get a
"b"
xxx.qihoo.net:8221> readonly 0
OK
xxx.qihoo.net:8221> set a c
OK
xxx.qihoo.net:8221> get a
"c"
xxx.qihoo.net:8221>
~~~