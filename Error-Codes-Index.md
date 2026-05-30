# 错误码索引

所有错误码汇总表：

| 错误码 | 错误名称 | 描述 | HTTP 状态码 | 所属分类 |
|--------|----------|------|-------------|----------|
| `A0001` | `Bcrypt` | 密码校验异常 | 500 | unauthorized |
| `A0002` | `NoAuthorizeLayer` | 缺少Authorize鉴权中间件 | 500 | unauthorized |
| `A0003` | `AuthorizationAccessDeny` | 权限不足！要求用户权限等级不满足 | 401 | unauthorized |
| `A0004` | `AdminTokenNotFound` | Token 信息未找到 | 401 | unauthorized |
| `A0005` | `AdminTokenInvalid` | Token 已经失效 | 401 | unauthorized |
| `A0006` | `AdminTokenInfoNotFound` | Token 对应信息不存在 | 404 | unauthorized |
| `A0007` | `UserNotExist` | 指定用户不存在 | 404 | unauthorized |
| `A0008` | `ConflictUsername` | 用户名冲突 | 400 | unauthorized |
| `A0009` | `PasswordNoChange` | 密码未更改 | 400 | unauthorized |
| `A000A` | `PasswordWrong` | 密码校验错误 | 401 | unauthorized |
| `A000B` | `MobIdFieldNotFound` | Mob id 字段未找到 | 401 | unauthorized |
| `A000C` | `MobIdNotExist` | Mob id 不存在 | 401 | unauthorized |
| `A000D` | `NoMobIdLayer` | 缺少MobId鉴权中间件 | 500 | unauthorized |
| `A000E` | `UserDatabaseOperate` | Mongo用户表查询失败 | 401 | unauthorized |
| `C0001` | `RangeLimit` | 范围检查未通过 | 400 | checker |
| `C0002` | `Json` | Json请求解析异常 | 400 | checker |
| `C0003` | `JsonRejection` | Json请求解析异常 | 400 | checker |
| `C0004` | `PathRejection` | Path数据加载异常 | 400 | checker |
| `C0005` | `QueryRejection` | 请求的Query解析失败 | 400 | checker |
| `C0006` | `Bincode` | Bincode序列化/反序列化异常 | 400 | checker |
| `C0007` | `MultipartRejection` | 获取MultiPart异常 | 400 | checker |
| `C0008` | `Multipart` | 解析MultiPart异常 | 400 | checker |
| `C0009` | `NonZeroUnsigned` | 预期为0值取得非0值 | 400 | checker |
| `C000A` | `HasRem` | 值无法被整除 | 400 | checker |
| `C000B` | `JsonObj` | Json对象不符合预期 | 400 | checker |
| `C000C` | `BsonOid` | ObjectId反序列化失败 | 400 | checker |
| `C000D` | `VersionInvalid` | Version格式检查错误 | 400 | checker |
| `C000E` | `BsonSer` | Bson序列化异常 | 400 | checker |
| `C000F` | `LargeThen256` | 数据源超出256个 | 400 | checker |
| `C0010` | `PlatformNotFound` | 该平台不存在 | 400 | checker |
| `C0011` | `PlatFromNotSame` | Platform不一致 | 400 | checker |
| `C0012` | `MobPush` | MobPush异常 | 409 | checker |
| `C0013` | `CookieId` | CookieId错误 | 409 | checker |
| `C0014` | `UpdateCookieIdCacheFailure` | 更新饼id缓存失效 | 400 | checker |
| `C0015` | `MobIdNotExistInUser` | mobId不存在 | 400 | checker |
| `C0016` | `DatasourcesEmpty` | 数据源列表为空 | 400 | checker |
| `C0017` | `NoDeletePlatformHasDatasource` | 该平台下存在数据源，无法删除平台 | 409 | checker |
| `C0018` | `DatasourceCombExist` | 数据源组合已经存在 | 409 | checker |
| `C0019` | `SelfDelete` | 正在试图抹除自身存在 | 403 | checker |
| `C001A` | `MultiAllAvailable` | 存在多个可用的资源全可用的记录 | 500 | checker |
| `C001B` | `UserMobIdExist` | 用户Mob ID已经存在 | 409 | checker |
| `C001C` | `VersionIdExist` | 指定版本信息已经存在 | 409 | checker |
| `C001D` | `MansionIdExist` | 指定ID的饼学大厦已经存在 | 409 | checker |
| `C001E` | `VersionTooOld` | 新版本的版本号过旧 | 409 | checker |
| `C001F` | `FieldNotExist` | Field不存在 | 400 | checker |
| `C0020` | `UniqueKeyInvalid` | Unique key未找到 | 400 | checker |
| `C0021` | `UnknownMansionIdFormat` | 未知饼学大厦ID格式 | 400 | checker |
| `C0022` | `BadFraction` | 错误的Fraction值范围 | 400 | checker |
| `C0023` | `UnknownPredictType` | 未知的预期确信度等级 | 400 | checker |
| `C0024` | `WrongBv` | Bv号错误 | 400 | checker |
| `C0025` | `VersionFormat` | 版本号格式错误 | 400 | checker |
| `P0001` | `UrlParse` | Url解析异常 | 400 | parse |
| `P0002` | `ParseInt` | 数字转换异常 | 400 | parse |
| `P0003` | `Jwt` | Jwt解析异常 | 400 | parse |
| `P0004` | `ChronoParse` | 日期转换异常 | 400 | parse |
| `P0005` | `FromUtf8` | 字符串编码异常 | 500 | parse |
| `P0006` | `ToStr` | HTTP请求头内容解析异常 | 400 | parse |
| `P0007` | `InvalidHeaderValue` | 非法HTTP请求头内容 | 500 | parse |
| `P0008` | `BsonDe` | bson反序列化错误 | 400 | parse |
| `P0009` | `BsonUuid` | bson UUID解析异常 | 400 | parse |
| `P000A` | `NotConvertBitmap` | 无法正确转换成Bitmap | 400 | parse |
| `P000B` | `SerdeQs` | Query序列化/反序列化异常 | 400 | parse |
| `P000C` | `HmacInvalidLength` | HMAC加密长度错误 | 400 | parse |
| `F0001` | `ServicePanic` | 服务器发生未预期的异常 | 500 | serve |
| `F0002` | `ChannelClose` | 管道发生未预期关闭 | 500 | serve |
| `F0003` | `Join` | 任务执行异常 | 500 | serve |
| `S0001` | `RouteNotExist` | 该路由不存在，请检查请求路径 | 404 | not_found |
| `S0002` | `Reqwest` | 发起请求时异常 | 500 | not_found |
| `S0003` | `DatasourceNotFound` | 蹲饼器Datasource不存在 | 404 | not_found |
| `S0004` | `DatasourcesNotFound` | Datasources有不存在 | 404 | not_found |
| `S0005` | `NoneAllAvailable` | 没有可用的资源全可用的记录 | 404 | not_found |
| `S0006` | `VersionIdNoExist` | 指定版本信息不存在 | 404 | not_found |
| `S0007` | `NotVersion` | 还没有版本信息 | 404 | not_found |
| `S0008` | `ToolLinkNotFound` | 工具链接不存在 | 404 | not_found |
| `S0009` | `UserMobIdNotExist` | 用户Mob ID不存在 | 404 | not_found |
| `S000A` | `MansionNotFound` | 指定饼学大厦ID未找到 | 404 | not_found |
| `I0001` | `Io` | IO时出现异常 | 500 | io |
| `I0002` | `Fmt` | 格式化文本异常 | 500 | io |
| `L0001` | `Transport` | 与Grpc服务端建立连接失败 | 500 | logger_report |
| `L0002` | `TonicStatus` | Grpc service返回异常响应 | 500 | logger_report |
| `L0003` | `PushLogFailure` | Push log to qq channel failure | 500 | logger_report |
| `T0001` | `TcCloud` | 腾讯云响应异常 | 500 | tc_cloud |
| `Q0001` | `QiniuHttp` | 上传七牛云时出现异常 | 400 | qi_niu |
| `G0001` | `MongoDb` | MongoDB数据库异常 | 500 | mongo_db |
| `G0002` | `CollectionNotFound` | 指定集合不存在 | 500 | mongo_db |
| `R0001` | `Redis` | Redis数据库异常 | 500 | redis_db |
| `D0001` | `Db` | SQL数据库异常 | 500 | sea_orm |
| `00001` | `NotAn` |  | 200 | no_err |

