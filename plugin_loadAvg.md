# CpuLoadAvgByCpuCoreNum插件说明

### 运行说明

无需配置，`Linux`系统环境下，自动运行。

### 配置说明

- 配置文件位置：[conf/plugin/cpuLoadAvgByCpuCoreNumPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/cpuLoadAvgByCpuCoreNumPlugin.properties)
- 配置说明：
  - step：采集周期，单位秒。【不支持动态配置生效】

### 监控采集说明

该插件上报的监控值为系统的平均负载，就是获取系统1，5，15分钟内的系统负载，然后除以系统的CPU逻辑核数（原系统的负载值，`falcon-agent`会上报）。因为一般服务器的CPU核数都比较多，当某一个CPU的负载高时，系统的负载值也高，但是对于整个系统资源而言，还有其他CPU，不能算是真正的系统负载高，此时的报警，没什么意义。所以就加了这个平均负载。当平均负载值高时，说明系统的负载真的很高了。