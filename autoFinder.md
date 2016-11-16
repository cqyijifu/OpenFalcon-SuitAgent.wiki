# 自动发现功能说明

- zookeeper

  无需配置，可自动发现

- tomcat

  无需配置，可自动发现

- elasticSearch

  无需配置，可自动发现

- logstash

  无需配置，可自动发现

- standalone应用(java -jar 方式的Jar包运行)

  需要配置`conf/plugin/standaloneJarPlugin.properties`配置文件的`jmxServerName`或`jmxServerDir`，
  然后SuitAgent会自动发现已配置的standalone应用

- Oracle

  需要配置`conf/authorization.properties`配置中的Oracle连接信息，然后会根据配置的连接信息，进行自动发现Oracle应用，并监控

- Mysql

  需要配置`conf/authorization.properties`配置中的Mysql连接信息，然后会根据配置的连接信息，进行自动发现Mysql应用，并监控

- SNMP V3 交换机

  需要配置`conf/authorization.properties`配置中的交换机的SNMP V3的连接信息，然后会根据配置的连接信息，进行自动发现交换机并监控。

- HTTP监控

  只要配置了被探测的地址，就会触发监控服务

- Ping监控

  只要配置了被探测的地址，就会触发监控服务

- TCP监控

  只要配置了被探测的地址，就会触发监控服务

- NTP监控

  只要配置了NTP服务器地址，就会触发监控服务

- Docker监控

  无需配置地址，自动探测本机的`Docker`服务：若发现有命令`/usr/bin/docker`存在，就会启动`Docker`监控插件。并自动连接本机的`cAdvisor`服务或启动内置的`vAdvisor`服务

- MongoDB监控

  无需配置地址，自动探测本机的`mongodb`服务：若发现有命令`mongo`存在，就会启动监控插件。

