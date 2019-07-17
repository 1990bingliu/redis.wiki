
## create创建一个新的cluster集群

配置好redis.conf后，使用下命令创建新的一个3个节点集群
`$ redis-trib.rb create <host_master-1>:<port-1> <host_master-2>:<port-2> <host_master-3>:<port-3>`

如需要指定分配slave机，则使用replicas参数
`$ redis-trib.rb create <host_master-1>:<port-1> <host_master-2>:<port-2> <host_master-3>:<port-3> <host_slave-4>:<port-4> <host_slave-5>:<port-5> <host_slave-6>:<port-6>`

## check检查集群

指定任意一台cluster节点中的redis服务器即可，主从都可以

```
$ redis-trib.rb check <host>:<port>
>>> Performing Cluster Check (using node 10.0.2.8:7001)
S: 5f54805f02b6666589ed7f014b454555fba42d62 10.0.2.8:7001
   slots: (0 slots) slave
   replicates 1f758f3dcca92e3694f9b4dfd35733eb2109f9f0
S: c41e95ad470d5377cdeac57079d9b50fb070aba9 10.0.2.8:8002
   slots: (0 slots) slave
   replicates bfb4b4d0b909e13fd3171cc38afac715dc952078
M: bfb4b4d0b909e13fd3171cc38afac715dc952078 10.0.2.8:7002
   slots:5461-10922 (5462 slots) master
   1 additional replica(s)
M: 1f758f3dcca92e3694f9b4dfd35733eb2109f9f0 10.0.2.8:8001
   slots:0-5460 (5461 slots) master
   1 additional replica(s)
S: 3349f8e30c1267c99e4e64377060fb84605b4a3c 10.0.2.8:8003
   slots: (0 slots) slave
   replicates e851101f2f61d5fec8550cecc7e5708683727d7f
M: e851101f2f61d5fec8550cecc7e5708683727d7f 10.0.2.8:7003
   slots:10923-16383 (5461 slots) master
   1 additional replica(s)
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.
```

## info查看集群

同样指定任意节点即可
```
$redis-trb.rb info <host>:<port>
10.0.2.8:7002 (bfb4b4d0...) -> 1 keys | 5462 slots | 1 slaves.
10.0.2.8:8001 (1f758f3d...) -> 7 keys | 5461 slots | 1 slaves.
10.0.2.8:7003 (e851101f...) -> 5 keys | 5461 slots | 1 slaves.
[OK] 13 keys in 3 masters.
0.00 keys per slot on average.
```

## redshard在线迁移slot


