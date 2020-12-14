`Restlight`内置了常用的Filter（IP白名单、新建连接数限制、CPU过载保护）、Interceptor(访问日志、参数签名验证)和表单参数解析器，对应的扩展包分别为：

```xml

<dependency>
	<groupId>io.esastack</groupId>
	<artifactId>restlight-ext-filter-starter</artifactId>
	<version>${restlight.version}</version>
</dependency>


<dependency>
	<groupId>io.esastack</groupId>
	<artifactId>restlight-ext-interceptor-starter</artifactId>
	<version>${restlight.version}</version>
</dependency>


<dependency>
	<groupId>io.esastack</groupId>
	<artifactId>restlight-ext-multipart-starter</artifactId>
	<version>${restlight.version}</version>
</dependency>
```

在使用某个内置扩展功能时需要引入对应的扩展包，**当使用多个内置扩展功能时可以直接引入组合的内置扩展包**，减少依赖引入：

```xml

<dependency>
	<groupId>io.esastack</groupId>
	<artifactId>restlight-ext-starter</artifactId>
	<version>${restlight.version}</version>
</dependency>
```