# NTP插件说明

### 运行说明

无需配置，只要服务器安装了`mongoDB`，插件就会自动启动。

### 配置说明

- 配置文件位置：[conf/plugin/mongoDBPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/mongoDBPlugin.properties)
- 配置项
  - step：采集周期，单位秒。【不支持动态配置生效】

### 监控采集说明

- `availability`：可用性
- 上报`db.serverStatus()`结果中，一切为数值的状态。

