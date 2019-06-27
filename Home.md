### ubuntu下安装redis

1. 直接APT安装
```
$ sudo apt-get install redis-server
```

2. 检查是否正常启动
```
$ serivce redis-server status
```

3. 端口号
```
$ netstat -nlt|grep 6379
```

4. 连接到redis
```
$ redis-cli
```
5. 密码验证

```
$ redis-cli -h <ip> -p <port> -a <passwrod>
```

### window下安装
1. 下载redis发布包 Redis-x64-xxx.zip  [github链接](https://github.com/MSOpenTech/redis/releases。)

2. 把压缩包解压放到C盘下重命名为 redis

3. 打开cmd终端，进入`c:/redis` 启动redis
```
$ cd d:/redis
$ redis-server.exe redis.windows.conf
// redis.windows.conf 可以不输入，则使用默认的conf文件
```

4. 登录到redis
```
$ redis-cli.exe -h <ip.x.x.x> -p <port>
// 默认端口为6379，如不输入 -h -p 则默认连接到本地
```