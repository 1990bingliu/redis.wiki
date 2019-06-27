### 多台服务下的一主多从redis集群搭建
1. 主机设置

基本不用配置，绑定ip，设置个权限密码即可

2. 从机设置

* step.1 打开配置`/etc/redis/redis.conf`
* step.2 设置主机信息 
```
slaveof <主机redist服务器 ip> <端口>
masterauth <主机进入权限密码>
```

* step.3 重启从机redis服务

### 单机下的一主多从redis集群搭建

