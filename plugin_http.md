# Http插件说明

### 运行说明

只要配置了`httpPlugin.properties`中的探测地址配置，就会启动监控。

### 配置说明

- 配置文件位置：[conf/plugin/httpPlugin.properties](https://github.com/cqyijifu/OpenFalcon-SuitAgent/blob/master/src/main/resources_ext/conf/plugin/httpPlugin.properties)

- 配置项

  - step：采集周期，单位秒。【不支持动态配置生效】

  - http.connect.timeout：连接超时时间，超过此时间将上报不可用，默认10秒【支持动态配置生效】

  - http.read.timeout：连接读超时时间，超过此时间将上报不可用，默认10秒【支持动态配置生效】

  - address：需要被监控的HTTP地址。【支持动态配置生效】

    ```properties
    # HTTP地址探测监控,[tags] 为可选配置，用于指定自定义的上报tag于监控的地址上
    # 地址格式(多个值用英文逗号分隔)（suffix为可选后缀）:
    # address<suffix> = method:protocol:url[tags],method:protocol:url
    #
    # 【行默认tag】：每一行的第一个地址的tag为该行的 【行默认tag】，若第一个地址没有自定义tag，则该行无【行默认tag】
    # 每一行的tag值规律：method:protocol:url 形式的：将会打上【行默认tag】；method:protocol:url[] 形式的，代表该IP无tag，method:protocol:url[tag=tagValue] 形式的，代表该地址将使用定义的tag，不使用【行默认tag】
    #
    #
    # 说明
    # method 		请求方法,如 get , post
    # protocol		请求协议,如 http , https
    # url			具体的网址
    # tags			自定义标签，如tag1=tag1Value;tag2=tag2Value
    #
    # 例如(http:www.163.com 将不会打上自定义tag，www.1633.com 将会打上【行默认tag】)
    # address = get:https:www.baidu.com[tag1=tag1Value;tag2=tag2Value],get:http:www.163.com[],get:http:www.1633.com
    # address.1 = get:http:www.163.com
    ```


### 监控采集说明

- `availability`：可用性
- `response.code`：响应码
- `response.time`：响应时间