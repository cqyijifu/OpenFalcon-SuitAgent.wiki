# Docker插件说明



### 运行说明

无需配置地址，自动探测本机的`Docker`服务（确保`SuitAgent`运行用户能够指定`docker ps`命令）：若发现有命令`/usr/bin/docker`存在，就会启动`Docker`监控插件。并自动连接本机的`cAdvisor`服务或启动内置的`cAdvisor`服务(若本机无`cAdvisor`服务)。

> 注意：若出现采集异常，可能是`cAdvisor`版本不一样，导致数据采集的标准不同导致，尝试用使用内置的`cAdvisor`。



### 配置说明

- 配置文件位置：[conf/plugin/dockerPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/dockerPlugin.properties)
- 配置项
  - step：采集周期，单位秒。【不支持动态配置生效】
  - cadvisor.port：若本机无`cAdvisor`服务时，启动内置的`cAdvisor`服务时的http端口号。【不支持动态配置生效】

### 监控采集说明

- availability
  - `0`：Docker daemon 探测失败
  - `1`：Docker daemon 探测成功

- availability.container

  > 说明：在SuitAgent第一次运行Docker插件时，会将第一次检测到的容器名称保存到内存缓存中，在以后的每一次监控时，会上报内存缓存中的容器的可用性状态

  - `0`：容器已停止运行
  - `1`：容器正在运行

- availability.container.app

  > 说明：在SuitAgent第一次运行Docker插件时，会将第一次检测到的容器内的进程情况进行缓存到内存中，在以后的每一次监控时，会重新获取容器内的进程情况，若与第一次一致，则为可用

  - `0`：容器内应用运行不正常
  - `1`：容器内应用正常运行
  - `-1`：容器内的应用状态数据获取失败

- has_cpu : 是否有CPU使用权限

- total.cpu.usage.rate : CPU总使用率百分比

- user.cpu.usage.rate : CPU用户级别使用率百分比

- system.cpu.usage.rate : CPU系统级别使用率百分比

- has_memory : 是否有内存使用权限

- mem.size.usage : 当前已使用的内存大小（单位兆）

- mem.size.cache : 当前已缓存的内存大小（单位兆）

- mem.usage.rate : 内存已使用与容器总内存百分比

- mem.cache.rate : 内存缓存与容器总内存的百分比

- has_network : 是否有网络使用权限

- net.if.in.bytes : 网络IO流入字节数

- net.if.in.packets : 网络IO流入包数

- net.if.in.dropped : 网络IO流入丢弃数

- net.if.in.errors : 网络IO流入出错数

- net.if.out.bytes : 网络IO流出字节数

- net.if.out.packets : 网络IO流出包数

- net.if.out.dropped : 网络IO流出丢弃数

- net.if.out.errors : 网络IO流出出错数