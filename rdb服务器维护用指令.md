###

- 查看当前服务器信息 `$ INFO`
- 查看指定配置参数的信息 `$ config get <param>`

- 修改配置，立即生效 `$ config set <parameter> <value>`
- 将当前修改的数据写到 config配置文件中永久保存 `$ config rewrite` (使用config set后，若不使用config rewirte 再次重启redis后，将丢失原有的配置数据) 


- 服务器从属于一台master `$ Slaveof <10.0.0.1> <6379>`
- 关闭服务器重属关系  `$ Slaveof no one`