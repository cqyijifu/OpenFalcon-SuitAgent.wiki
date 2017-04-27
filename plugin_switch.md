# 交换机插件说明

### 运行说明

该插件是用`SNMP V3`的协议进行交换机的监控采集。

需要配置[conf/authorization.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/authorization.properties)配置中的`SNMP V3`连接信息，然后会根据配置的连接信息，以及插件的启动类型，进行监控。

> SNMP V2 可以参考 [swcollector](https://github.com/gaochao1/swcollector)项目。

### 配置说明

该插件有二个关联的配置文件：

- [conf/plugin/switchPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/switchPlugin.properties)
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
- [conf/authorization.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/authorization.properties)
  - 连接`SNMP`服务配置信息的配置文件【支持动态配置生效，详情请见[SuitAgent 动态配置](https://github.com/cqyijifu/OpenFalcon-SuitAgent/wiki/dynamicConfig)】

    ```properties
    # 网络设备(NetDevicePlugin)的授权配置
    # 授权地址格式:
    # snmpv3://protocol:address:port:username:authType:authPswd:privType:privPswd:endPoint:ifMetrics
    # 说明:
    # protocol 	: 网络协议 如udp、tcp
    # address 	: 网络设备的IP地址
    # port 		: 网络设备的连接端口号
    # username 	: 用户名
    # authType 	: 认证算法,如 none,MD5,SHA
    # authPswd 	: 认证密码
    # privType 	: 加密算法,如 none,DES,3DES,AES128,AES,AES192,AES256
    # privPswd 	: 加密密码
    # endPoint  : (option)配置的endPoint名称,若不配置则使用Agent配置的endPoint
    # ifMetrics : (option)允许采集的接口数据的接口名称，多个接口名称用 & 符号进行分隔。注：配置此项，请务必也要配置endPoint配置
    #
    # ifMetrics 配置说明 ：
    # 配置在 plugin/switchPlugin.properties 中配置的接口采集项的基础上需要采集的指定接口名称的数据，若不配置，则不会采集接口数据
    # 配置的接口名称可使用 snmpwalk 工具在 1.3.6.1.2.1.31.1.1.1.1 位置上进行walk查看
    #
    #
    #
    # 若配置多个授权地址(用英文逗号隔开或使用相同的前缀switch.url进行配置添加),将会进行多个设备的监控(修改后无需重启，将在下一次服务扫描生效)
    # 例如
    #
    # switch.url = snmpv3://udp:127.0.0.1:161:<username>:MD5:<authPswd>:DES:<privPswd>:mySwitch,snmpv3://udp:127.0.0.1:161:<username>:MD5:<authPswd>:DES:<privPswd>:mySwitch2
    # switch.url.2 = snmpv3://udp:127.0.0.1:161:<username>:MD5:<authPswd>:DES:<privPswd>:mySwitch3:GigabitEthernet1/0/1&Bridge-Aggregation1
    #
    ```

    ​

### 监控采集说明

- `SuitAgent` `8.5`版本后的`agentSignName` `Tag`说明
  - 该版本及以后版本，已去掉原有的`agentSignName` `Tag`值的上报，请在`conf/authorization.properties`配置文件中配置每一个设备的`endpoint`名称来进行设备识别。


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