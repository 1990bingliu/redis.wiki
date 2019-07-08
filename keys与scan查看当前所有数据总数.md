`$ KEYS *` 的速度非常快，例如，Redis在一个有1百万个key的数据库里面执行一次查询需要的时间是40毫秒。
但是，的大型rdb中，需呀慎重使用keys来搜索，尤其是生产环境，千万不可用。 应该为scan

`SCAN cursor [MATCH pattern] [COUNT count]`

使用scan时，cursot必须要指定的。第一次用scan时，应设置cursor为0。返回结果中，会给出scan下一次的cursor，应把这个值作为下次scan的cursor输入。

当scan再次返回cursor的值为0时，表扫描结束。