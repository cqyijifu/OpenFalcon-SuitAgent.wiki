# Oracle插件说明

### 运行说明

需要配置[conf/authorization.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/oraclePlugin.properties)配置中的Oracle连接信息，然后会根据配置的连接信息，以及插件的启动类型，进行监控。

**注意：**因采集需要，请注意分配给插件的连接账号的权限。

### 配置说明

该插件有三个关联的配置文件：

- `conf/plugin/oraclePlugin.properties`
  - step：采集周期，单位秒。【不支持动态配置生效】
  - pluginActivateType：插件的启动类型。有三个值可选：【不支持动态配置生效】
    - `DISABLED`：插件关闭
    - `FORCE`：强制启动。若服务不存在，则直接上报该服务不可用。
    - `AUTO`：自动发现启动。若服务存在则自动启动插件，若不存在，则不启动插件。


- `conf/authorization.properties`
  - 连接Oracle服务配置信息的配置文件【支持动态配置生效，详情请见[SuitAgent 动态配置](https://github.com/cqyijifu/OpenFalcon-SuitAgent/wiki/dynamicConfig)】
- `conf/plugin/oraclePluginMetricsConf.properties`
  - 自定义的监控sql查询语句。【支持动态配置生效】

    ```properties
    # Oracle 插件授权配置
    # 配置格式为:多个值用^隔开
    # url={url},user={user},pswd={pswd}^url={url},user={user},pswd={pswd}
    # 例如
    #
    # Oracle.jdbc.auth = url=jdbc:oracle:thin:@127.0.0.1:1521:orcl,user=sys as sysdba,pswd=oracle
    #
    ```

    ​

### 监控采集说明

- 插件内置的每个表空间的数据监控
  - ts.size
  - ts.size.max
  - ts.used
  - ts.used.percent
  - ts.used.real.percent
- 配置文件[oraclePluginMetricsConf.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/oraclePluginMetricsConf.properties)所配置的自定义的sql监控