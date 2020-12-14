## `Restlight4Spring`

`esa.restlight.spring.Restlight4Spring`为`Restlight`架构中的`Restlight for Srping`模块的入口类， 在`Restlight Core` 基础上增强了自动配置功能

- `Route`自动配置
- `Filter`自动配置
- `Controller`自动配置
- `ControllerAdvice`自动配置
- `HandlerInterceptor`自动配置
- `ExceptionHandler`自动配置
- `ArgumentResolver`自动配置
- `ArgumentResolverAdvice`自动配置
- `ReturnValueResolver`自动配置
- `ReturnValueResolverAdvice`自动配置
- `RequestSerializer`自动配置
- `ResposneSerializer`自动配置
- `Validator`自动配置
- ...

> **自动配置**是指`Restlight4Spring`会从`ApplicationContext`中获取对应类型的`bean`并配置到`Restlight`。

### 使用

引入依赖

```xml
<dependency>
	<groupId>io.esastack</groupId>
	<artifactId>restlight-spring</artifactId>
	<version>${restlight.version}</version>
</dependency>

<dependency>
	<groupId>io.esastack</groupId>
	<artifactId>restlight-springmvc-provider</artifactId>
	<version>${restlight.version}</version>
</dependency>
```

编写`Controller`并注入`Spring`

```java
// Spring容器扫描并注入
@Controller
@RequestMapping("/hello")
public class HelloController {

    @GetMapping(value = "/restlight")
    public String restlight() {
        return "Hello Restlight!";
    }
}
```

使用`Restlight4Spring`启动Server

```java
ApplicationContext context = ...
Restlight4Spring.forServer(context)
        .daemon(false)
        .server()
        .start();
```

启动并访问： http://localhost:8080/hello 即可看到输出：

```properties
Hello Restlight!
```

> 同理其他`Route`, `HandlerInterceptor`,`Filter`等也可直接注入到`Spring`并作为参数启动`Restlight4Spring`配置启动。

