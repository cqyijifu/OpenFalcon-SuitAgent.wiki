# Logstatsh插件说明

### 运行说明

无需配置，可自动发现

### 配置说明

- [conf/plugin/logstashPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/logstashPlugin.properties)
  - 支持JMX的自定义属性监控，如何配置可参考[conf/plugin/tomcatPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/tomcatPlugin.properties)。注意：自定义的监控属性，要配置`basePropertiesKey`
  - step：采集周期，单位秒。【不支持动态配置生效】
  - `basePropertiesKey`：自定义监控配置的扫描key前缀。【支持动态配置生效】
  - jmxServerName：监听的JMX服务名，不用修改，保持默认就好
  - pluginActivateType：插件的启动类型。有三个值可选：【不支持动态配置生效】
    - `DISABLED`：插件关闭
    - `FORCE`：强制启动。若服务不存在，则直接上报该服务不可用。
    - `AUTO`：自动发现启动。若服务存在则自动启动插件，若不存在，则不启动插件。

### 监控采集说明

- 参见[JMX监控](https://github.com/cqyijifu/OpenFalcon-SuitAgent/wiki/jmx#jmx监控的属性由以下三部分组成)

