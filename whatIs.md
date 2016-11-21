# 什么是SuitAgent

这是一个获取各种系统的监控数据的Agent。
其中内置了OpenFalcon的社区组件:`FalconAgent`,因所有的监控数据都必须要上报到`FalconAgent`，所以为了部署方便和管理，`SuitAgent`集成了`FalconAgent`（使用go1.7.3编译）。

若`agent.falcon.push.url`配置为本地地址（`127.0.0.1` or `localhost` or `0.0.0.0`）,则启动时会同时启动自带的`FalconAgent`，关闭时也会同时关闭`FalconAgent`。

若`agent.falcon.push.url`配置的是局域网地址（非以上的三个地址），就不会启动内置的`FalconAgent`。

