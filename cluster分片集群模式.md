redis-trib.rb
## step.1 安装redis，已安装可跳过
```
sudo apt-get install redis-server
```

## step.2 配置cluster的reids.conf
```
# 创建cluster配置目录
sudo mkdir -p /data/redis-cluster/{conf,db,log}
``
配置6个redis实例，redis_7001.conf配置项目如下(以7001端口为例)
```
port 7001
daemonize  yes
pidfile "/var/run/redis/7001.pid"
logfile "/data/redis-cluster/log/7001.log"

cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000

appendonly yes
dir "/data/redis-cluster/db"
dbfilename "7001_dump.rdb"
appendfilename "7001_appendonly.aof"
# 注意，因为6个配置文件db库都在一个目录下/data/db/，所以默认文件名都需要修改，以免冲突
```

## step.3 启动6个实例
```
sudo redis-server /data/redis-server/conf/redis_7001.conf
sudo redis-server /data/redis-server/conf/redis_7002.conf
sudo redis-server /data/redis-server/conf/redis_7003.conf
sudo redis-server /data/redis-server/conf/redis_8001.conf
sudo redis-server /data/redis-server/conf/redis_8002.conf
sudo redis-server /data/redis-server/conf/redis_8003.conf
```






