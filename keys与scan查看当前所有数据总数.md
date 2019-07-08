KEYS 的速度非常快，例如，Redis在一个有1百万个key的数据库里面执行一次查询需要的时间是40毫秒。
但是，的大型rdb中，需呀慎重使用keys来搜索，尤其是生产环境，千万不可用。 应该为scan

SCAN cursor [MATCH pattern] [COUNT count]

