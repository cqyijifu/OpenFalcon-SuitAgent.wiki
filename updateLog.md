### 升级日志

---

2017年05月09日

- 版本：12.4
  - 去除Docker的容器内进程情况采集
  - 修复非tomcat的java应用会采集所有的JMX数据的性能问题
  - 添加Java应用的GC数据采集。

---

2017年05月06日

- 版本：12.1
  - 修复：统一所有插件采集的上报时间戳，防止因采集过程的时间影响，造成dashboard绘图的不连续性。

---

2017年05月03日

- 版本：12.0
  - 修复：JMX采集，可能出现的不可用的counter上报
  - 新增：kafka监控支持

---

2017年04月30日

- 版本：11.8
  - 升级（针对对同种数据库同时连接多个数据库实例的情况，如同时监控两个以上的Mysql数据库）：优化数据库采集性能与稳定性，避免了配置多个数据库连接时，有一个数据库连接失败导致其他的连接同样不采集的情况；数据库指标采集的Tag添加连接的URL部分信息，以便区分多个相同数据库实例连接的情况。

---

2017年03月16日

- 版本：11.5
  - 添加：HTTP监控连接超时时间可配置，详见[Http说明](https://github.com/cqyijifu/OpenFalcon-SuitAgent/wiki/plugin_http)

---

2017年02月08日

- 版本：11
  - 修复：Java应用关闭后，不可用信息上报的类型可能出现的不准

---

2017年01月05日

- 版本：10.8
  - 修复：去除JMX指标采集的同步代码。这个会导致有多个Java应用时，可能会出现上报的时间间隔不严格一致。
  - 修复：Java应用监控每次采集固定上报时间，避免因一次采集时间过长导致上报时间不连贯，致使Dashboard图表出现断点
  - JMX指标获取超时时，不再阻断采集
  - 优化tomcat服务发现方法，排除tomcat stop进程

---

2017年01月04日

- 版本：10.7
  - 新增JMX监控，采集时，日志输出当前采集，`未采集到的`和`已采集到的`指标详情

    ```verilog
    如当出现指标采集超时可能会有如下日志输出（info.log）：

    2017-01-04 13:45:15  [ DefaultQuartzScheduler_Worker-2:785394 ] - [ INFO ]  Variability(2017-01-04 13:45:00) ：FalconReportObject(endpoint=macTest-2017-01-04, metric=availability, timestamp=1483508700, step=30, value=-1, counterType=GAUGE, tags=service=tomcat,service.type=jmx,metrics.type=availability,agentSignName=apache-tomcat-7.0.54, objectName=null)
    2017-01-04 13:45:15  [ DefaultQuartzScheduler_Worker-2:785394 ] - [ WARN ]  当前未采集到的指标(19)：[【metrics：OpenFileDescriptorCount，alias：operatingSystem-OpenFileDescriptorCount】, 【metrics：ThreadCount，alias：threading-ThreadCount】, 【metrics：currentThreadCount，alias：threadPool-CurrentThreadCount】, 【metrics：sessionTimeout，alias：threadPool-SessionTimeout】, 【metrics：FreeSwapSpaceSize，alias：operatingSystem-FreeSwapSpaceSize】, 【metrics：soTimeout，alias：threadPool-SoTimeout】, 【metrics：currentThreadsBusy，alias：threadPool-CurrentThreadsBusy】, 【metrics：PeakThreadCount，alias：threading-PeakThreadCount】, 【metrics：keepAliveTimeout，alias：threadPool.keepAliveTimeout】, 【metrics：CurrentThreadCpuTime，alias：threading-CurrentThreadCpuTime】, 【metrics：CurrentThreadUserTime，alias：threading-CurrentThreadUserTime】, 【metrics：ProcessCpuTime，alias：operatingSystem-ProcessCpuTime】, 【metrics：maxThreads，alias：threadPool.MaxThreads】, 【metrics：maxConnections，alias：threadPool-MaxConnections】, 【metrics：maxKeepAliveRequests，alias：threadPool-MaxKeepAliveRequests】, 【metrics：FreePhysicalMemorySize，alias：operatingSystem-FreePhysicalMemorySize】, 【metrics：DaemonThreadCount，alias：threading-DaemonThreadCount】, 【metrics：soTimeout，alias：threadPool-SoTimeout】, 【metrics：connectionCount，alias：threadPool-ConnectionCount】]
    2017-01-04 13:45:15  [ DefaultQuartzScheduler_Worker-2:785395 ] - [ WARN ]  当前已采集到的指标(0)：[]
    2017-01-04 13:45:15  [ DefaultQuartzScheduler_Worker-2:785395 ] - [ WARN ]  此次可能因监控值超时原因，堆内存的相关信息未能采集到。
    2017-01-04 13:45:15  [ DefaultQuartzScheduler_Worker-2:785395 ] - [ WARN ]  JDK版本小于8或可能因监控值采集超时原因，元空间内存的相关信息未能采集到
    2017-01-04 13:45:15  [ DefaultQuartzScheduler_Worker-2:785420 ] - [ INFO ]  push回执: HttpResult(status=200, result=success, responseTime=24)
    ```

    ```verilog
    如正常采集的情况下可能会有如下日志（info.log）：

    2017-01-04 13:45:30  [ DefaultQuartzScheduler_Worker-1:800565 ] - [ INFO ]  Variability(2017-01-04 13:45:30) ：FalconReportObject(endpoint=macTest-2017-01-04, metric=availability, timestamp=1483508730, step=30, value=1, counterType=GAUGE, tags=service=tomcat,service.type=jmx,metrics.type=availability,agentSignName=apache-tomcat-7.0.54, objectName=null)
    2017-01-04 13:45:30  [ DefaultQuartzScheduler_Worker-1:800567 ] - [ WARN ]  当前未采集到的指标(9)：[【metrics：soTimeout，alias：threadPool-SoTimeout】, 【metrics：maxConnections，alias：threadPool-MaxConnections】, 【metrics：connectionCount，alias：threadPool-ConnectionCount】, 【metrics：keepAliveTimeout，alias：threadPool.keepAliveTimeout】, 【metrics：maxThreads，alias：threadPool.MaxThreads】, 【metrics：currentThreadCount，alias：threadPool-CurrentThreadCount】, 【metrics：maxKeepAliveRequests，alias：threadPool-MaxKeepAliveRequests】, 【metrics：soTimeout，alias：threadPool-SoTimeout】, 【metrics：sessionTimeout，alias：threadPool-SessionTimeout】]
    2017-01-04 13:45:30  [ DefaultQuartzScheduler_Worker-1:800568 ] - [ WARN ]  当前已采集到的指标(10)：[【metrics：currentThreadsBusy，alias：threadPool-CurrentThreadsBusy】, 【metrics：ProcessCpuTime，alias：operatingSystem-ProcessCpuTime】, 【metrics：PeakThreadCount，alias：threading-PeakThreadCount】, 【metrics：FreePhysicalMemorySize，alias：operatingSystem-FreePhysicalMemorySize】, 【metrics：DaemonThreadCount，alias：threading-DaemonThreadCount】, 【metrics：CurrentThreadCpuTime，alias：threading-CurrentThreadCpuTime】, 【metrics：ThreadCount，alias：threading-ThreadCount】, 【metrics：OpenFileDescriptorCount，alias：operatingSystem-OpenFileDescriptorCount】, 【metrics：CurrentThreadUserTime，alias：threading-CurrentThreadUserTime】, 【metrics：FreeSwapSpaceSize，alias：operatingSystem-FreeSwapSpaceSize】]
    2017-01-04 13:45:30  [ DefaultQuartzScheduler_Worker-1:800617 ] - [ INFO ]  push回执: HttpResult(status=200, result=success, responseTime=44)
    ```

  - 修改JMX监控采集，当非为连接失败的不可用时（`availability`为`0`），继续上报已经采集到的监控指标（之前的方式是只要出现任何异常，都会中止此次采集，只上报一个不可用状态）

  - 修改JMX采集时，只load采集配置文件中配置的监控项（原来的方式是几乎load全部的监控项到内存中，再进行匹配采集）

  - 优化JMX采集的上报时间戳，防止因采集时间过程不一样，导致时间戳间隔不同，致使监控图出现断点的影响。

---

2017年01月03日

- 版本：10.06：

  - 10.5以后的版本，JMX可用性上报时，针对不可用的情况（`metrics`为`availability`），做了用值进行区分不同的情况，具体如下：

    | 不可用时的值 |           含义            |
    | :----: | :---------------------: |
    |   0    |         JMX连接失败         |
    |   -1   | 获取JMX值时有超时情况（不影响其他值的采集） |
    |   -2   |       获取JMX值发生异常        |
    |   -3   |       获取JMX对象集合超时       |
    |   -4   |      获取JMX对象集合发生异常      |
    |   -5   |          未知异常           |

    ​

---

2016年11月28日

- 版本：8.8：
  - 修复有多个tomcat时，采集发生断点，错报的bug

---

2016年11月23日

- 版本：8.2：
  - 修复tomcat监控，当tomcat不可用时，若本机有多个tomcat服务，缓存的tag（agentSignName）未区分不同的tomcat，导致tag值上报发生混乱的bug
  - 修复若tomcat服务器运行了springMVC的应用，扫描某些ObjectName可能会导致tomcat中的应用启动失败的问题

---

2016年11月21日

- 版本：7.11
  - 修复`Docker`监控，CPU采集时，时间解析的问题。
  - 修复docker容器id获取的问题

---

2016年11月16日

- 版本：7.8
  - ​    tcp ping http 添加【行默认tag】功能配置。使用方法见升级后的插件配置文件

---

2016年11月01日

- 版本：6.5
  - Java应用监控，添加非堆内存监控属性。
    - `NonHeapMemoryUsedRatio`：非堆内存使用率。当未设置max时，它的上报值为`-1`。
    - `NonHeapMemoryMax`：非堆内存的最大值。当未设置max时，将不会上报此值。
    - `NonHeapMemoryFree`：非堆内存的剩余空间。当未设置max时，将不会上报此值。
  - Java应用监控，Java8运行时添加`metaspace`内存监控
    - `MetaspaceMemoryCommitted`：元空间内存已提交值
    - `MetaspaceMemoryUsed`：元空间内存已使用值
    - `MetaspaceMemoryUsedRatio`：元空间内存使用率。当未设置max时，它的上报值为`-1`。
    - `MetaspaceMemoryMax`：元空间内存的最大值。当未设置max时，将不会上报此值。
    - `MetaspaceMemoryFree`：元空间内存的剩余空间。当未设置max时，将不会上报此值。

---

2016年10月26日

- 版本：
  - 添加`mongodb`数据库的监控

---

2016年10月25日

- 版本：5.0
  - `JMX`监控，去除`allUnVariability`监控项
  - `JMX`监控，修复java应用未启动时上报不准确的bug

---

2016年10月24日

- 版本：4.2
  - Web API 添加查看Version：`http://ip:port/version`

---

**2016年10月14日**

- 版本：4.0
  - Tcp、Ping、Http监控，添加支持自定义tag配置，具体参见各个插件的配置文件注释说明

---

**2016年10月13日**

- 版本：3.0
  - ​    添加 1，5，15分钟的系统负载 除 CPU 核数 的 监控值的插件（CpuLoadAvgByCpuCoreNumPlugin），只支持Linux系统。

---

**2016年10月12日**

- `SuitAgent`添加在线升级功能（也支持未在互联网环境的局域网升级）。从此以后，`SuitAgent`升级，只需要一条命令`./bin/agent.sh update`就可以升级啦。更新从此不再是麻烦事，一切升级操作，程序帮你自动搞定。如果是互联网环境，直接命令就可以升级，如果`SuitAgent`未联网，可参考`conf/agent.properties`配置文件中，关于自定义配置升级地址的说明（未联网升级可利用我开发的小工具方便升级：[SuitAgent-UpdateTool](https://github.com/cqyijifu/SuitAgent-UpdateToole)）。

---

**2016年09月26日**

- SuitAgent：
  - 添加最大线程数配置(`agent.properties`)

---

**BY：2016年09月23日**

- 交换机监控：
  - 交换机监控添加接口采集配置，防止出现因接口采集数据量过大出现的采集时间过长，导致数据上报问题
    - 接口数据上报类型改为COUNTER	
    - 优化交换机采集的配置格式
    - 优化SNMP采集性能

---

**BY：2016年09月19日**

- Oracle监控：改进优化Oracle的表空间统计
- Docker监控：
    - 优化自动发现`Docker`服务逻辑
    - 只支持本机`Docker`服务监控，配置文件无须配置地址
    - 摒弃`Remote API`的方式，采用`cAdvisor` + `docker command`方式，资源占用率更小，更加稳定。（只支持Linux系统，配置`cAdvisor`启动的监听端口在`dockerPlugin.properties`）
    - 自动探测监控本机的`cAdvisor`服务（`cAdvisor`以`Docker`容器的方式启动，[详情点击](https://github.com/google/cadvisor)），若本机已启动`cAdvisor`服务，则直接连接已启动的`cAdvisor`服务，否则会启动内置的`cAdvisor`服务
    - 不再要求被监控的`Docker`开启`Remote API`功能
- 其他细节优化

