### 升级日志

---

2017年01月04日

- 版本：10.7
  - JMX监控，采集时，日志输出当前此次采集，未采集到的配置监控指标详情和已采集到的配置指标详情
  - JMX采集时，只load采集配置文件中配置的监控项（原来的方式是几乎load全部的监控项到内存中，再进行匹配采集）
  - 优化JMX采集的上报时间戳，防止因采集时间过程不一样，导致时间戳间隔不同，致使监控图出现断点的影响。

---

2017年01月03日

- 版本：10.06：

  - 10.5以后的版本，JMX可用性上报时，针对不可用的情况（`metrics`为`availability`），做了用值进行区分不同的情况，具体如下：

    | 不可用时的值 |      含义       |
    | :----: | :-----------: |
    |   0    |    JMX连接失败    |
    |   -1   |   获取JMX值超时    |
    |   -2   |  获取JMX值发生异常   |
    |   -3   |  获取JMX对象集合超时  |
    |   -4   | 获取JMX对象集合发生异常 |
    |   -5   |     未知异常      |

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

