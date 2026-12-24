# 会话上下文

会话上下文用于在请求/业务处理过程中携带当前用户、数据隔离、会话创建时间等信息。涉及的命名空间：`Sixnet.Session`、`Sixnet.Web.Middleware`。

## 1. 创建会话上下文

### 1.1 代码方式 SixnetSessionContext.Create

`SixnetSessionContext.Create` 创建（并激活）当前会话，返回 `SixnetSession`（可 `using` 释放，释放时清空 `Current`）：

```csharp
using Sixnet.Session;

using (var session = SixnetSessionContext.Create(s =>
{
    s.User = new SixnetUserInfo
    {
        Id = "1",
        Name = "admin",
        DisplayName = "管理员"
    };
    s.Isolation = new SixnetIsolationInfo
    {
        Id = "100",
        Code = "tenant-a",
        Name = "租户A"
    };
}))
{
    // 会话内可通过 SixnetSessionContext.Current 访问
    var user = SixnetSessionContext.Current?.User;
}
```

> 若当前已存在会话（`SixnetSessionContext.Current != null`），`Create` 直接返回当前会话，不覆盖。

`SixnetSession` 属性：

| 属性 | 类型 | 说明 |
|------|------|------|
| `User` | `SixnetUserInfo` | 当前用户 |
| `Isolation` | `SixnetIsolationInfo` | 数据隔离信息（租户） |
| `CreateDate` | `DateTimeOffset` | 会话创建时间 |
| `Info` | `object` | 其它信息 |

`SixnetUserInfo` 常用字段：`Id`、`Name`、`PersonName`、`DisplayName`、`IsAdmin`、`Roles`、`AppTag`、`Token`；方法 `GetUserFromClaims`/`GetUserFromPrincipal`/`GetClaims`/`GetId<TId>()`。

`SixnetIsolationInfo` 字段：`Id`、`Code`、`Name`；方法 `GetId<TId>()`。

### 1.2 Web 中间件方式 SixnetClaimSessionMiddleware

在 ASP.NET Core 请求管道中，`SixnetClaimSessionMiddleware` 每个请求从 JWT 的 `Claims` 构建用户，并调用 `SixnetWeb.Options.GetIsolationInfo(context)` 构建隔离信息，创建会话上下文：

```csharp
using Sixnet.Web.Middleware;

// 在请求管道中注册中间件
app.UseMiddleware<SixnetClaimSessionMiddleware>();

// 或通过 SixnetWebOptions 配置
options.ConfigureApplicationBuilder((app, env) =>
{
    app.UseMiddleware<SixnetClaimSessionMiddleware>();
    // ... 其它中间件
});
```

中间件内部逻辑：从 `HttpContext.User.Claims` 通过 `SixnetUserInfo.GetUserFromClaims(claims)` 得到用户，隔离信息通过 `SixnetWeb.Options?.GetIsolationInfo(context)` 得到（需配置 `SixnetWebOptions.ConfigureIsolationInfo`），并在 `using` 中执行后续管道。

## 2. 获取使用当前会话上下文信息

通过 `SixnetSessionContext` 静态方法读取当前会话：

```csharp
using Sixnet.Session;

// 当前用户
SixnetUserInfo user = SixnetSessionContext.GetUser();
long userId = SixnetSessionContext.GetUserId<long>();

// 当前隔离信息（租户）
SixnetIsolationInfo isolation = SixnetSessionContext.GetIsolation();
long tenantId = SixnetSessionContext.GetIsolationId<long>();

// 当前会话
SixnetSession session = SixnetSessionContext.Current;
DateTimeOffset createDate = session?.CreateDate ?? DateTimeOffset.Now;
```

`SixnetSessionContext` 方法：

| 方法 | 说明 |
|------|------|
| `Current` | 当前 `SixnetSession` |
| `Create(Action<SixnetSession> configure)` | 创建会话 |
| `GetUser()` | 当前用户 |
| `GetUserId<TId>()` | 当前用户 Id |
| `GetIsolation()` | 当前隔离信息 |
| `GetIsolationId<TId>()` | 当前隔离 Id |

### 数据拦截中的使用

数据拦截（`SixnetDataInterceptor`）在 Insert / Update 时读取当前会话上下文，自动填充创建/更新时间、创建/更新用户、隔离等字段：

```csharp
// 数据拦截中的典型用法（框架内部）
var userId = SixnetSessionContext.Current?.User?.Id;          // 创建/更新用户 Id
var userName = SixnetSessionContext.Current?.User?.Name;      // 创建/更新用户名
var isolationId = SixnetSessionContext.Current?.Isolation?.Id; // 隔离 Id
var createDate = SixnetSessionContext.Current?.GetCreateDateValue(field.DataType); // 创建时间
```

详见 [数据拦截](data/intercept.md)。
