# 编译

构建工具:maven
Java版本：jdk 1.8

选择对应的版本进行编译:

```properties
- linux-64 : mvn clean package -Plinux-64 -Dmaven.test.skip=true
- linux64-noJar : mvn clean package -Plinux64-noJar -Dmaven.test.skip=true
- osx-noJar : mvn clean package -Posx-noJar -Dmaven.test.skip=true
```

编译后，在target目录下可看到编译后的压缩包，解压缩，改改配置，即可使用

版本说明:

- linux-64 : linux-64位自带Jre运行环境。不需要目标系统安装java
- osx-noJar : 苹果系统。需要安装java环境
- linux64-noJar : linux-64位系统。需要目标系统安装个java环境


修改相关配置后,直接启动`SuitAgent`即可

