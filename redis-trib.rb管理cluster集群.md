
## create创建一个新的cluster集群

配置好redis.conf后，使用下命令创建新的一个3个节点集群
`$ redis-trib.rb create <host_master-1>:<port-1> <host_master-2>:<port-2> <host_master-3>:<port-3>`

如需要指定分配slave机，则使用replicas参数
`$ redis-trib.rb create <host_master-1>:<port-1> <host_master-2>:<port-2> <host_master-3>:<port-3> <host_slave-4>:<port-4> <host_slave-5>:<port-5> <host_slave-6>:<port-6>`

## check检查集群

指定任意一台cluster节点中的redis服务器即可，主从都可以
`$ redis-trib.rb check <host>:<port>`

## info查看集群

同样指定任意节点即可
`$redis-trb.rb info <host>:<port>`

## 

