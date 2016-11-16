# JMX监控服务说明

## JMX监控的属性，由以下三部分组成

- SuitAgent内置的JMX监控属性（每个监控的Java应用都会有的监控属性）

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
   - 定义于`conf/jmx/common.properties`文件
- 自定义的监控属性（只生效于特定的插件）
   - 每个插件自定义的属于自身的监控属性


## Java应用的停机处理说明

正常情况下，若Java应用停机，则它的JMX连接将会不可用，此时，`SuitAgent`将会上报该应用不可用的监控报告，并且，在每一次重新获取监控值时，都会尝试重新连接此应用。

若该应用是被下线了，就是废弃了，那么岂不是会永远上报不可用状态？所以，`SuitAgent`有一个处理机制，在`SuitAgent`启动时，它会记录每一个Java应用的应用路径，如果该应用被发现停机了，它会检查该路径还是否存在有效，如果路径无效，`SuitAgent`将会清除此下线应用的监控信息，就不会上报不可用了

