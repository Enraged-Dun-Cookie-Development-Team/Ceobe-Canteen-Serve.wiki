# 权限认证异常 (A)

- 默认 HTTP 状态码: 401

| 错误码 | 错误名称 | 描述 | HTTP 状态码 |
|--------|----------|------|-------------|
| `A0001` | `Bcrypt` | 密码校验异常 | 500 |
| `A0002` | `NoAuthorizeLayer` | 缺少Authorize鉴权中间件 | 500 |
| `A0003` | `AuthorizationAccessDeny` | 权限不足！要求用户权限等级不满足 | 401 |
| `A0004` | `AdminTokenNotFound` | Token 信息未找到 | 401 |
| `A0005` | `AdminTokenInvalid` | Token 已经失效 | 401 |
| `A0006` | `AdminTokenInfoNotFound` | Token 对应信息不存在 | 404 |
| `A0007` | `UserNotExist` | 指定用户不存在 | 404 |
| `A0008` | `ConflictUsername` | 用户名冲突 | 400 |
| `A0009` | `PasswordNoChange` | 密码未更改 | 400 |
| `A000A` | `PasswordWrong` | 密码校验错误 | 401 |
| `A000B` | `MobIdFieldNotFound` | Mob id 字段未找到 | 401 |
| `A000C` | `MobIdNotExist` | Mob id 不存在 | 401 |
| `A000D` | `NoMobIdLayer` | 缺少MobId鉴权中间件 | 500 |
| `A000E` | `UserDatabaseOperate` | Mongo用户表查询失败 | 401 |

