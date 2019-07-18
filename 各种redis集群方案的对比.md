# redis集群方案大对比

### 单机redis单实例
redis的单机实例并发量在 50k~10k之间， 生产环境下一般在20~50k 以下
 
memcached可达十几万的并发，生产环境下也可5万以上。

### 主从模式




### 哨兵模式




### 集群模式
**1. redis-cluster集群**



**2. twemproxy代理集群**



**3. codis代理集群**


