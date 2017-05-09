# JMX监控服务说明

### JMX可用性说明（针对`SuitAgent`版本`10.5`以后）

10.5以后的版本，JMX可用性上报时，针对不可用的情况（`metrics`为`availability`），做了用值进行区分不同的情况，具体如下：

| 不可用时的值 |           含义            |
| :----: | :---------------------: |
|   0    |         JMX连接失败         |
|   -1   | 获取JMX值时有超时情况（不影响其他值的采集） |
|   -2   |       获取JMX值发生异常        |
|   -3   |       获取JMX对象集合超时       |
|   -4   |      获取JMX对象集合发生异常      |
|   -5   |          未知异常           |



### JMX监控连接说明

`SuitAgent`支持两种JMX连接方式：

- 方式一：本地连接。无需目标Java应用任何的JMX配置，直接对VM进行本地JMX连接。需要目标应用和SuitAgent用相同的linux用户启动。

- 方式二：JMX Remote连接。需要目标Java应用在启动时，配置如下的JMX Remote连接信息

  ```properties
  -Dcom.sun.management.jmxremote 
  -Dcom.sun.management.jmxremote.port=4444 
  -Dcom.sun.management.jmxremote.ssl=false 
  -Dcom.sun.management.jmxremote.authenticate=false 
  ```

  **注意：**

`SuitAgent`默认使用JMX Remote方式进行Java的JMX连接。若配置`conf/agent.properties`文件中的`agent.jmx.localConnectSupport`为`true`。则开启本地连接，此时当Agent在连接JVM时,会首选attach本地的VirtualMachine,获取localConnectorAddress。此时目标Java应用不开启JVMRemote功能,也能够连接。但是需要注意的是，在测试中，发现在某些系统中(比如CentOS)，开启本地连接(设置为true)，会导致目标应用打印堆栈日，,导致目标应用的日志文件过于庞大。故设置此项为true时,请观察目标应用是否会打印堆栈日志，以避免日志文件过大，占用磁盘空间。



### JMX监控的属性，由以下三部分组成

- SuitAgent内置的JMX监控属性（每个监控的Java应用都会有的监控属性）
   - GC信息：metrics为`GC-`开头的监控指标属性
   - `HeapMemoryUsedRatio` - 堆内存使用比例
   - `HeapMemoryCommitted` - 堆内存已提交的大小
   - `NonHeapMemoryCommitted` - 非堆内存已提交的大小
   - `HeapMemoryFree` - 堆内存空闲空间大小
   - `HeapMemoryMax` - 堆内存最大的空间大小
   - `HeapMemoryUsed` - 堆内存已使用的空间大小
   - `NonHeapMemoryUsed` - 非堆内存已使用的空间大小
   - `NonHeapMemoryUsedRatio`：非堆内存使用率。当未设置max时，它的上报值为`-1`。
     - `NonHeapMemoryMax`：非堆内存的最大值。当未设置max时，将不会上报此值。
     - `NonHeapMemoryFree`：非堆内存的剩余空间。当未设置max时，将不会上报此值。
   - Java应用监控，`java8 runntime` 时添加元空间`metaspace`内存监控
     - `MetaspaceMemoryCommitted`：元空间内存已提交值
     - `MetaspaceMemoryUsed`：元空间内存已使用值
     - `MetaspaceMemoryUsedRatio`：元空间内存使用率。当未设置max时，它的上报值为`-1`。
     - `MetaspaceMemoryMax`：元空间内存的最大值。当未设置max时，将不会上报此值。
     - `MetaspaceMemoryFree`：元空间内存的剩余空间。当未设置max时，将不会上报此值。
- JMX 公共的监控属性自定义配置（每个监控的Java应用都会有的监控属性）
   - 定义于`conf/jmx/common.properties`文件，[详情](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/jmx/common.properties)。【不支持动态配置生效】
- 自定义的监控属性（只生效于特定的插件）
   - 每个插件自定义的属于自身的监控属性。【支持动态配置生效】


## Java应用的停机处理说明

正常情况下，若Java应用停机，则它的JMX连接将会不可用，此时，`SuitAgent`将会上报该应用不可用的监控报告，并且，在每一次重新获取监控值时，都会尝试重新连接此应用。

若该应用是被下线了，就是废弃了，那么岂不是会永远上报不可用状态？所以，`SuitAgent`有一个处理机制，在`SuitAgent`启动时，它会记录每一个Java应用的应用路径，如果该应用被发现停机了，它会检查该路径还是否存在有效，如果路径无效，`SuitAgent`将会清除此下线应用的监控信息，就不会上报不可用了

