## 使用不同的端口暴露健康检查接口

默认情况下健康检查的接口都将与`Restight`使用同一个HttpServer服务， 如果需要将健康检查接口与业务接口分别使用不同的端口则可以添加一下配置

```properties
#配置健康检查暴露的端口
management.server.port=8081
```

启动后看到日志打印

```properties
Started Restlight(Actuator) server in 386 millis on port:8081
```

> 注意： 独立端口启动后所有的`Filter`, 序列化， `ArgumentResolver`等扩展将与`Restlight`隔离