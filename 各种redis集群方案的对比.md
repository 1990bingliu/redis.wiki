# redis集群方案大对比

### 单机redis单实例
redis的单机实例并发量在 50k-10k之间， 生产环境下一般在20-50k 以下
 
memcached可达十几万的并发，生产环境下也可5万以上。

### 主从模式
这种模式可以方便快速的解决，读多写少的高并发场景，相对较小的缓存应用场景可适用

### 哨兵模式
sentinel模式，解决了主从模式的下的高可用问题。哨兵模式相当清爽，相当于充当了一群管理员，自动的去完成主从切换，故障迁移等。


### 集群模式
**1. redis-cluster集群**
redis-cluster集群是redis服务自带的分部式集群解决方案3.0.版本以上方有该功能。去中心化是它一大特点。


**2. twemproxy代理集群**
Twemproxy（又称为nutcracker）是一个轻量级的Redis和Memcached代理，主要用来减少对后端缓存服务器的连接数。Twemproxy是由Twitter开源出来的缓存服务器集群管理工具，主要用来弥补Redis/Memcached 对集群（cluster）管理的不足。

antirez（Redis作者）写过一篇对twemproxy的介绍，他认为twemproxy是目前Redis 分片管理的最好方案，虽然antirez的Redis cluster正在实现并且对其给予厚望，但从现有的cluster实现上还是认为cluster除了增加Redis复杂度，对于集群的管理没有twemproxy来的轻量和有效。

Twemproxy作为代理分发请求到节点,中间多了层通信。Twemproxy本身也是单点，**需要用Keepalived做高可用方案。**

从理论上来说.redis cluster性能高效.
当然实现更为复杂的多,还需要实践检验.

**3. codis代理集群**


