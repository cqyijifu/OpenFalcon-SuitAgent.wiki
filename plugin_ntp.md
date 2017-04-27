# NTP插件说明

### 运行说明

只要配置了`yijiNTPPlugin.properties`中的探测地址配置，就会启动监控。

### 配置说明

- 配置文件位置：[conf/plugin/yijiNTPPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/yijiNTPPlugin.properties)

- 配置项

  - step：采集周期，单位秒。【不支持动态配置生效】

  - address：需要被监控的HTTP地址。【支持动态配置生效】

    ```properties
    # NTP 服务器地址 配置后,插件就会被激活,并使用 ntpdate IP 命令进行ntp监控
    #
    # 例如
    # address = 192.168.46.22
    #
    ```

    ​

### 监控采集说明

- `availability`：可用性
- `ntpOffset`：`当前服务器`与`NTP服务器`时间相差的`绝对值`

