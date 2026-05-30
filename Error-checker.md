# 数据检查异常 (C)

- 默认 HTTP 状态码: 400

| 错误码 | 错误名称 | 描述 | HTTP 状态码 |
|--------|----------|------|-------------|
| `C0001` | `RangeLimit` | 范围检查未通过 | 400 |
| `C0002` | `Json` | Json请求解析异常 | 400 |
| `C0003` | `JsonRejection` | Json请求解析异常 | 400 |
| `C0004` | `PathRejection` | Path数据加载异常 | 400 |
| `C0005` | `QueryRejection` | 请求的Query解析失败 | 400 |
| `C0006` | `Bincode` | Bincode序列化/反序列化异常 | 400 |
| `C0007` | `MultipartRejection` | 获取MultiPart异常 | 400 |
| `C0008` | `Multipart` | 解析MultiPart异常 | 400 |
| `C0009` | `NonZeroUnsigned` | 预期为0值取得非0值 | 400 |
| `C000A` | `HasRem` | 值无法被整除 | 400 |
| `C000B` | `JsonObj` | Json对象不符合预期 | 400 |
| `C000C` | `BsonOid` | ObjectId反序列化失败 | 400 |
| `C000D` | `VersionInvalid` | Version格式检查错误 | 400 |
| `C000E` | `BsonSer` | Bson序列化异常 | 400 |
| `C000F` | `LargeThen256` | 数据源超出256个 | 400 |
| `C0010` | `PlatformNotFound` | 该平台不存在 | 400 |
| `C0011` | `PlatFromNotSame` | Platform不一致 | 400 |
| `C0012` | `MobPush` | MobPush异常 | 409 |
| `C0013` | `CookieId` | CookieId错误 | 409 |
| `C0014` | `UpdateCookieIdCacheFailure` | 更新饼id缓存失效 | 400 |
| `C0015` | `MobIdNotExistInUser` | mobId不存在 | 400 |
| `C0016` | `DatasourcesEmpty` | 数据源列表为空 | 400 |
| `C0017` | `NoDeletePlatformHasDatasource` | 该平台下存在数据源，无法删除平台 | 409 |
| `C0018` | `DatasourceCombExist` | 数据源组合已经存在 | 409 |
| `C0019` | `SelfDelete` | 正在试图抹除自身存在 | 403 |
| `C001A` | `MultiAllAvailable` | 存在多个可用的资源全可用的记录 | 500 |
| `C001B` | `UserMobIdExist` | 用户Mob ID已经存在 | 409 |
| `C001C` | `VersionIdExist` | 指定版本信息已经存在 | 409 |
| `C001D` | `MansionIdExist` | 指定ID的饼学大厦已经存在 | 409 |
| `C001E` | `VersionTooOld` | 新版本的版本号过旧 | 409 |
| `C001F` | `FieldNotExist` | Field不存在 | 400 |
| `C0020` | `UniqueKeyInvalid` | Unique key未找到 | 400 |
| `C0021` | `UnknownMansionIdFormat` | 未知饼学大厦ID格式 | 400 |
| `C0022` | `BadFraction` | 错误的Fraction值范围 | 400 |
| `C0023` | `UnknownPredictType` | 未知的预期确信度等级 | 400 |
| `C0024` | `WrongBv` | Bv号错误 | 400 |
| `C0025` | `VersionFormat` | 版本号格式错误 | 400 |

