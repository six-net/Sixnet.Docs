# 编码与 ID 生成

编码与 ID 生成由 `Sixnet.Code` 提供，包括 GUID、随机数、雪花序列号、数字位数、缓存自增 ID 等。涉及的命名空间：`Sixnet.Code`。

## 1. GUID相关

```csharp
using Sixnet.Code;

var guid = SixnetGuidHelper.GetGuid();                 // Guid
var guidLong = SixnetGuidHelper.GetGuidInt64();        // Guid -> long
var guidInt = SixnetGuidHelper.GetGuidInt32();         // Guid -> int
var uniqueCode = SixnetGuidHelper.GetGuidUniqueCode(); // Guid -> 唯一码字符串
var code = SixnetGuidHelper.GetGuidUniqueCode(16, "U"); // 指定长度 + 前缀
```

`SixnetGuidHelper` 方法：

| 方法 | 说明 |
|------|------|
| `GetGuid()` | 生成 `Guid` |
| `GetGuidInt64()` | Guid → `long` |
| `GetGuidInt32()` | Guid → `int` |
| `GetGuidUniqueCode()` | Guid → 唯一码字符串 |
| `GetGuidUniqueCode(int length, string prefix)` | 指定长度/前缀的唯一码 |

## 2. 随机数

```csharp
var num = SixnetRandomNumberHelper.GetRandomNumber(100);          // 0~100
var num2 = SixnetRandomNumberHelper.GetRandomNumber(100, 10);     // 10~100
var num3 = SixnetRandomNumberHelper.GetRandomNumberByLength(6);   // 位数<=6
```

`SixnetRandomNumberHelper` 方法：

| 方法 | 说明 |
|------|------|
| `GetRandomNumber(int maximum, int minimum = 0)` | 指定范围随机数 |
| `GetRandomNumberByLength(int maxLength, bool constraintMaxLength)` | 指定位数随机数 |

## 3. 雪花序列号

基于雪花算法的序列号生成：

```csharp
// 注册生成器（数据中心 Id / 工作 Id 范围 1-31）
SixnetSerialNumber.AddGenerator(new[] { "order" }, dataCenterId: 1, workerId: 1);

// 生成序列号
long sn = SixnetSerialNumber.GenerateSerialNumber("order");   // 按组
long sn2 = SixnetSerialNumber.GenerateSerialNumber<Order>();  // 按类型
```

`SixnetSerialNumber` 方法：

| 方法 | 说明 |
|------|------|
| `AddGenerator(IEnumerable<string> groups, long dataCenterId, long workerId, ...)` | 注册生成器 |
| `AddGenerator<T>(long dataCenterId, long workerId, ...)` | 按类型注册 |
| `GenerateSerialNumber(string group = "")` | 生成序列号（未注册 group 用默认生成器） |
| `GenerateSerialNumber<T>()` | 按类型生成 |

## 4. 数字位数

```csharp
var max = SixnetNumberHelper.GetMaximum(5);   // 5 位数最大值 99999
var min = SixnetNumberHelper.GetMinimum(5);   // 5 位数最小值 10000
```

## 5. 缓存自增ID

基于缓存自增的 ID（Long/Int）：

```csharp
// 单个 long id
long id = await SixnetObjectIdHelper.GetLongIdAsync<Order>();

// 批量 long ids
List<long> ids = await SixnetObjectIdHelper.GetLongIdsAsync<Order>(10);

// 单个 int id
int intId = await SixnetObjectIdHelper.GetIntIdAsync<Order>();
```

`SixnetObjectIdHelper` 方法：

| 方法 | 说明 |
|------|------|
| `GetLongId<TObject>(fieldName)` / `GetLongIds<TObject>(size, fieldName)` | 单个/批量 long |
| `GetIntId<TObject>(fieldName)` / `GetIntIds<TObject>(size, fieldName)` | 单个/批量 int |
| `GetLongIds(Action<SixnetObjectIdOptions>)` / `GetIntIds(...)` | 按 `SixnetObjectIdOptions` 配置 |
| `InitObjectIds(List<ObjectIdEntry>)` / `InitAppObjectIds()` | 初始化 ID 起始值 |

`SixnetObjectIdOptions`（`ObjectName`/`FieldName`/`Size`）与 `ObjectIdEntry`（`ObjectName`/`FieldName`/`Value`）。

## 6. JWT Token

JWT Token 由 `SixnetJwtToken`（`Sixnet.Token.Jwt`）提供，基于 `Microsoft.IdentityModel.JsonWebTokens`。

```csharp
using System.Security.Claims;
using Sixnet.Token.Jwt;

// 生成 token（按 Claim）
var token = await SixnetJwtToken.CreateAsync(new[]
{
    new Claim(SixnetJwtClaimTypes.Id, "1"),
    new Claim(SixnetJwtClaimTypes.Name, "admin")
});
string accessToken = token.AccessToken;
string refreshToken = token.RefreshToken;
int expSeconds = token.ExpSeconds;

// 刷新 token（校验并重新生成）
var newToken = await token.RefreshAsync();

// 销毁当前用户 token
SixnetJwtToken.DestroyCurrentUser();
```

`SixnetJwtToken` 方法：

| 方法 | 说明 |
|------|------|
| `Create(IEnumerable<Claim>, configure)` / `CreateAsync` | 按 Claim 生成 token |
| `Create(SixnetUserInfo, configure)` / `CreateAsync` | 按用户信息生成 token |
| `Refresh(configure)` / `RefreshAsync` | 校验并重新生成 token |
| `Destroy(SixnetUserInfo, configure)` / `DestroyAsync` | 销毁指定用户 token |
| `DestroyCurrentUser()` / `DestroyCurrentUserAsync()` | 销毁当前用户 token |

返回的 `SixnetJwtToken` 含 `AccessToken`、`RefreshToken`、`ExpSeconds`。

`SixnetJwtSetting`（生成/校验时可用 `configure` 覆盖）字段：`TokenExpirationSeconds`、`ValidIssuer`、`ValidAudience`、`IssuerSigningKey`、`SecurityAlgorithms`、`Score`、`ClockSkewSeconds`。

`SixnetJwtClaimTypes` 提供标准 Claim 类型常量（`Id`、`Name`、`Email`、`Role`、`Subject` 等）。

> token 默认配置来自 `SixnetJwtOptions`（`Sixnet:Jwt`，见 [配置选项](../configure-options.md)），`SixnetJwtToken.Create` 内部读取该配置。
