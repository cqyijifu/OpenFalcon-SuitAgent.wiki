# Ping插件说明

### 运行说明

只要配置了`pingPlugin.properties`中的探测地址配置，就会启动监控。

### 配置说明

- 配置文件位置：[conf/plugin/pingPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/pingPlugin.properties)

- 配置项

  - step：采集周期，单位秒。【不支持动态配置生效】

  - address：需要被监控的HTTP地址。【支持动态配置生效】

    ```properties
    # 注:pluginActivateType属性在此插件将不起作用,只要配置了监控地址,就会触发监控启动

    # Ping地址探测监控,多个地址用英文逗号分隔,[tags] 为可选配置，用于指定自定义的上报tag于监控的地址上
    # 格式：（suffix为可选后缀）
    # address<suffix> = ip[tags]
    #
    # 【行默认tag】：每一行的第一个地址的tag为该行的 【行默认tag】，若第一个地址没有自定义tag，则该行无【行默认tag】
    # 每一行的tag值规律：ip 形式的：将会打上【行默认tag】；ip[] 形式的，代表该IP无tag，ip[tag=tagValue] 形式的，代表该地址将使用定义的tag，不使用【行默认tag】
    #
    # 例如 （192.168.56.110将会自动打上【行默认tag】,192.168.56.111 将会不会打上自定义的tag）
    #
    # address = 192.168.46.22[tag1=tag1Value;tag2=tag2Value],192.168.56.110,192.168.56.111[]
    # address.1 = 192.168.46.22[tag1=tag1Value;tag2=tag2Value],192.168.56.110
    ```

    ​

### 监控采集说明

- `availability`：可用性
- `pingAvgTime`：平均延时
- `pingSuccessRatio`：`ping`的成功比率（如`ping`了`5`次，只有`4`次成功，则该值为`0.8`）