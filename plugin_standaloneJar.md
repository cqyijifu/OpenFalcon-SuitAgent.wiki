# StandaloneJar插件说明

**该插件是监控以 java -jar xxx.jar 形式运行的Java应用。**

### 运行说明

在插件配置文件配置了`jmxServerName`或`jmxServerDir`，就会根据插件的启动类型进行启动。

### 配置说明

- [conf/plugin/standaloneJarPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/standaloneJarPlugin.properties)
  - 支持JMX的自定义属性监控，如何配置可参考[conf/plugin/tomcatPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/tomcatPlugin.properties)。注意：自定义的监控属性，要配置`basePropertiesKey。
  - step：采集周期，单位秒。【不支持动态配置生效】
  - `basePropertiesKey`：自定义监控配置的扫描key前缀。【支持动态配置生效】
  - jmxServerName：运行的jar包文件名，多个配置用英文逗号分隔
  - `jmxServerDir`：需要进行监听的目录，配置该项，将会遍历检查配置的目录下的jar包文件，多个配置用英文逗号分隔。【支持动态配置生效】
  - pluginActivateType：插件的启动类型。有三个值可选：【不支持动态配置生效】
    - `DISABLED`：插件关闭
    - `FORCE`：强制启动。若服务不存在，则直接上报该服务不可用。
    - `AUTO`：自动发现启动。若服务存在则自动启动插件，若不存在，则不启动插件。

### 监控采集说明

- 参见[JMX监控](https://github.com/cqyijifu/OpenFalcon-SuitAgent/wiki/jmx#jmx监控的属性由以下三部分组成)