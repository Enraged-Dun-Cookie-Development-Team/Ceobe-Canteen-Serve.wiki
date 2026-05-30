# 解析异常 (P)

- 默认 HTTP 状态码: 400

| 错误码 | 错误名称 | 描述 | HTTP 状态码 |
|--------|----------|------|-------------|
| `P0001` | `UrlParse` | Url解析异常 | 400 |
| `P0002` | `ParseInt` | 数字转换异常 | 400 |
| `P0003` | `Jwt` | Jwt解析异常 | 400 |
| `P0004` | `ChronoParse` | 日期转换异常 | 400 |
| `P0005` | `FromUtf8` | 字符串编码异常 | 500 |
| `P0006` | `ToStr` | HTTP请求头内容解析异常 | 400 |
| `P0007` | `InvalidHeaderValue` | 非法HTTP请求头内容 | 500 |
| `P0008` | `BsonDe` | bson反序列化错误 | 400 |
| `P0009` | `BsonUuid` | bson UUID解析异常 | 400 |
| `P000A` | `NotConvertBitmap` | 无法正确转换成Bitmap | 400 |
| `P000B` | `SerdeQs` | Query序列化/反序列化异常 | 400 |
| `P000C` | `HmacInvalidLength` | HMAC加密长度错误 | 400 |

