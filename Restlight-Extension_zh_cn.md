`Restlight`内置了常用的Filter（IP白名单、新建连接数限制、CPU过载保护）、Interceptor(访问日志、参数签名验证)和表单参数解析器，对应的扩展包分别为：


### Content

- [新建连接数限制](https://github.com/esastack/esa-restlight/wiki/Connection-Creation-Limit_zh_cn)
- [CPU Load保护](https://github.com/esastack/esa-restlight/wiki/CPU-Load-Pretection_zh_cn)
- [Access Log](https://github.com/esastack/esa-restlight/wiki/Access-Log_zh_cn)
- [跨域](https://github.com/esastack/esa-restlight/wiki/Cor-Origin_zh_cn)
- [文件及表单参数解析](https://github.com/esastack/esa-restlight/wiki/Multipart-Support_zh_cn)
- [签名认证](https://github.com/esastack/esa-restlight/wiki/Signature-Validation_zh_cn)
- [Xss过滤](https://github.com/esastack/esa-restlight/wiki/Xss-Support_zh_cn)

### 可以一次引入所有扩展能力

```xml

<dependency>
	<groupId>io.esastack</groupId>
	<artifactId>restlight-ext-starter</artifactId>
	<version>${restlight.version}</version>
</dependency>
```