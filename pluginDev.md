# 插件开发

`SuitAgent`支持的插件一共以下几种：

- JDBC的监控服务，实现`com.yiji.falcon.agent.plugins.JDBCPlugin`接口  
- JMX的监控服务，实现`com.yiji.falcon.agent.plugins.JMXPlugin`接口  
- SNMP V3的监控服务，实现`com.yiji.falcon.agent.plugins.SNMPV3Plugin`接口  
- 探测监控服务，实现`com.yiji.falcon.agent.plugins.DetectPlugin`接口

若要开发自己的监控服务，想好自己的监控服务是哪种类型，参照`SuitAgent`目前已实现的插件结构，
在包`com.yiji.falcon.agent.plugins.plugin`下建立自己的插件目录，将插件类放在该目录中，
然后根据规则，在`src/main/resources_ext/conf/plugin/`目录下建立自己的插件配置文件即可。

可以参考[这篇文档](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/插件开发指南.md)进行插件开发

