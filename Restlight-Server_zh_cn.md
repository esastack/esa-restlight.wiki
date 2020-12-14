## `Restlite`

`esa.restlight.server.Restlite`为`Restlight`架构中的`Restlight Server`模块的入口类， 在`ESA HttpServer`  基础上丰富了更多的功能

- 引入业务线程池
- 基于`CompletableFuture`的响应式编程支持
- 线程调度
- `Filter`
- 请求路由（根据url, method, header等条件将请求路由到对应的Handler）

使用时引用依赖

```xml
<dependency>
	<groupId>io.esastack</groupId>
	<artifactId>restlight-server</artifactId>
	<version>${restlight.version}</version>
</dependency>
```

### Quick Start

```java
Restlite.forServer()
        .daemon(false)
        .deployments()
        .addRoute(route(get("/hello"))
                .handle((request, response) ->
                        response.sendResult("Hello Restlight!".getBytes(StandardCharsets.UTF_8))))
        .server()
        .start();
```

运行并访问： http://localhost:8080/hello  即可看到输出： 

```
Hello Restlight!
```

### 通过配置启动

```java
// configure for server
ServerOptions options = ServerOptionsConfigure.newOpts()
        .ioThreads(4)
        .coreBizThreads(8)
        .configured();
Restlite.forServer(options)
        .deployments()
        .addRoute(route)
        .server()
        .start();
```