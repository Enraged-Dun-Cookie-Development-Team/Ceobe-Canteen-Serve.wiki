# 日志上报异常 (L)

- 默认 HTTP 状态码: 500

| 错误码 | 错误名称 | 描述 | HTTP 状态码 |
|--------|----------|------|-------------|
| `L0001` | `Transport` | 与Grpc服务端建立连接失败 | 500 |
| `L0002` | `TonicStatus` | Grpc service返回异常响应 | 500 |
| `L0003` | `PushLogFailure` | Push log to qq channel failure | 500 |

