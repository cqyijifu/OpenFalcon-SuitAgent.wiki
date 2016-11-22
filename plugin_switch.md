# 交换机插件说明

### 运行说明

该插件是用`SNMP V3`的协议进行交换机的监控采集。

需要配置`conf/authorization.properties`配置中的`SNMP V3`连接信息，然后会根据配置的连接信息，以及插件的启动类型，进行监控。

> SNMP V2 可以参考 [swcollector](https://github.com/gaochao1/swcollector)项目。

### 配置说明

该插件有二个关联的配置文件：

- `conf/plugin/switchPlugin.properties`
  - `step`：采集周期，单位秒。【不支持动态配置生效】
  - `pluginActivateType`：插件的启动类型。有三个值可选：【不支持动态配置生效】
    - `DISABLED`：插件关闭
    - `FORCE`：强制启动。若服务不存在，则直接上报该服务不可用。
    - `AUTO`：自动发现启动。若服务存在则自动启动插件，若不存在，则不启动插件。
- `enable.if.Collect`
  - 是否进行接口数据采集【修改后无需重启，将在下一次采集生效】
- 控制采集哪些接口数据【修改后无需重启，将在下一次采集生效】
  - `if.HCInBroadcastPkts`
  - `if.HCInMulticastPkts`
  - `if.HCInOctets`
  - `if.HCOutOctets`
  - `if.HCInUcastPkts`
  - `if.HCOutBroadcastPkts`
  - `if.HCOutMulticastPkts`
  - `if.getIfHCOutUcastPkts`
  - `if.OperStatus`
- `conf/authorization.properties`
  - 连接`SNMP`服务配置信息的配置文件【支持动态配置生效，详情请见[SuitAgent 动态配置](https://github.com/cqyijifu/OpenFalcon-SuitAgent/wiki/dynamicConfig)】

### 监控采集说明

- 公共的metrics列表	

	- if.HCInBroadcastPkts
	- if.HCInMulticastPkts
	- if.HCInOctets
	- if.HCInUcastPkts
	- if.HCOutBroadcastPkts
	- if.HCOutMulticastPkts
	- if.getIfHCOutUcastPkts
	- if.HCOutOctets
	- if.OperStatus : (接口状态，1 up, 2 down, 3 testing, 4 unknown, 5 dormant, 6 notPresent, 7 lowerLayerDown)

- `ping` Metrics：

	- pingAvgTime : Ping延时（正常返回延时，超时返回 -1）

- 采集的私有metric列表	

	- 公共的接口 metrics数据
	- CPU利用率
	- 内存利用率

- 内存和CPU的目前测试的支持设备


```
- Cisco IOS(Version 12)
- Cisco NX-OS(Version 6)
- Cisco IOS XR(Version 5)
- Cisco IOS XE(Version 15)
- Cisco ASA (Version 9)
- Ruijie 10G Routing Switch
- Huawei VRP(Version 8)
- Huawei VRP(Version 5.20)
- Huawei VRP(Version 5.120)
- Huawei VRP(Version 5.130)
- Huawei VRP(Version 5.70)
- Juniper JUNOS(Version 10)
- H3C(Version 5)
- H3C(Version 5.20)
- H3C(Version 7)
```