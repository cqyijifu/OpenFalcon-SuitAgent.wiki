# TCP插件说明

### 运行说明

只要配置了[tcpPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/tcpPlugin.properties)中的探测地址配置，就会启动监控。

### 配置说明

- 配置文件位置：[conf/plugin/tcpPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/tcpPlugin.properties)

- 配置项

  - step：采集周期，单位秒。【不支持动态配置生效】

  - address：需要被监控的HTTP地址。【支持动态配置生效】

    ```properties
    # HTTP地址探测监控,多个值用英文逗号分隔,[tags] 为可选配置，用于指定自定义的上报tag于监控的地址上
    # 格式：（suffix为可选后缀）
    # address<suffix> = ip:port[tags]
    #
    # 【行默认tag】：每一行的第一个地址的tag为该行的 【行默认tag】，若第一个地址没有自定义tag，则该行无【行默认tag】
    # 每一行的tag值规律：ip:port 形式的：将会打上【行默认tag】；ip:port[] 形式的，代表该IP无tag，ip:port[tag=tagValue] 形式的，代表该地址将使用定义的tag，不使用【行默认tag】
    #
    #
    # 例如(未指定端口号则默认80端口)(www.baidu.com 将不会打上自定义tag，www.163.com 将会打上【行默认tag】)
    # address = 192.168.46.22:1234[tag1=tag1Value;tag2=tag2Value],www.baidu.com[],www.163.com
    # address.1 = 192.168.46.22:1234[tag1=tag1Value;tag2=tag2Value],www.baidu.com
    ```

    ​

### 监控采集说明

- `availability`：可用性
- `response.time`：响应时间