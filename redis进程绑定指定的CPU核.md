0）查看某服务的pid
```
$ ps -aux|grep redis
```

1）显示进程运行的CPU
```
//命令
$ taskset -p 21184
```
显示结果：
pid 21184's current affinity mask: ffffff
注：21184是redis-server运行的pid
显示结果的ffffff实际上是二进制24个低位均为1的bitmask，每一个1对应于1个CPU，表示该进程在24个CPU上运行

2）指定进程运行在某个特定的CPU上
```
//命令
$ taskset -pc 3 21184
```
显示结果：
pid 21184's current affinity list: 0-23
pid 21184's new affinity list: 3
注：3表示CPU将只会运行在第4个CPU上（从0开始计数）。

3）进程启动时指定CPU
```
//命令
$ taskset -c 1 ./redis-server ../redis.conf
```