# SuitAgent mock 接口

接口说明

`SuitAgent`提供可用性(`availability`)的`mock`服务。

`mock`服务具有有效性,有效性时长,通过配置 `agent.properties` 文件的 `agent.mock.valid.time` 配置项

有效的`mock`,将会让`mock`的目标服务即使已经停止运行,也会上报一个可用的监控数据,并且带上 `mock=true` 的 `tag`

若`mock`的时间超时,既无效,则会上报目标服务不可用的监控数据,并且带上 `mock=timeout-{time}` 的 `tag` 。其中`{time}`是停机时间

接口使用

- http://ip:port/version
  - 查看当前版本


- http://ip:port/mock/list

  - 查看`SuitAgent`当前所有的mock配置，返回json格式的数据,示例:

```json
{
	"jmx": {
	  "service": "tomcat",
	  "isTimeout": false,
	  "shutdownTime": 0
	}
}
```


- http://ip:port/mock/add/`serviceType`/`service`

  - 添加一个mock配置

- http://ip:port/mock/remove/`serviceType`/`service`

  - 删除一个mock配置

参数说明

- `serviceType` : 对应于监控值`tag`中的`service.type`属性	

- `service` : 对应于监控值`tag`中的`service`或`agentSignName`属性

