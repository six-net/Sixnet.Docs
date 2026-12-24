# 分页查询

分页查询通过 `ISixnetDataClient.QueryPaging` 执行，返回 `SixnetPagingInfo<T>`。涉及的命名空间：`Sixnet.Development.Data`、`Sixnet.Development.Data.Client`、`Sixnet.Development.Queryable`、`Sixnet.Model.Paging`。

## 1. 分页查询

```csharp
using var client = SixnetDataManager.GetClient(autoOpen: true);

// 表达式 + 页码
SixnetPagingInfo<User> paging = await client.QueryPagingAsync<User>(
    u => u.Status == UserStatus.Running, page: 1, pageSize: 20).ConfigureAwait(false);

// 查询对象 + 页码
var query = SixnetQuerier.Create<User>()
    .Where(u => u.Status == UserStatus.Running)
    .OrderBy(u => u.Id, true);

SixnetPagingInfo<User> paging2 = await client.QueryPagingAsync<User>(query, 1, 20)
    .ConfigureAwait(false);

// 查询对象 + 分页过滤器
var filter = new SixnetPagingFilter { Page = 1, PageSize = 20 };
SixnetPagingInfo<User> paging3 = await client.QueryPagingAsync<User>(query, filter)
    .ConfigureAwait(false);
```

## 2. 查询对象链式分页

`ISixnetQueryable<T>` 泛型版本提供链式 `ToPaging`：

```csharp
SixnetPagingInfo<User> paging = await SixnetQuerier.Create<User>()
    .Where(u => u.Status == UserStatus.Running)
    .OrderBy(u => u.Id, true)
    .ToPagingAsync(1, 20).ConfigureAwait(false);
```

`ToPaging` 由 `ISixnetModelQueryable<T>` 提供，重载：

| 重载 | 说明 |
|------|------|
| `ToPaging(SixnetPagingFilter)` | 分页过滤器 |
| `ToPaging(int page, int pageSize)` | 页码 + 页大小 |

> 非泛型 `ISixnetQueryable` 上对应 `ToPaging<T>(SixnetPagingFilter)` / `ToPaging<T>(int page, int pageSize)`（需显式指定返回类型 `T`）；泛型 `ISixnetQueryable<T>` 上可直接 `ToPaging(...)` 自动推断 `T`。

## 3. 分页结果

`SixnetPagingInfo<T>` 常用成员：

| 成员 | 说明 |
|------|------|
| `Items` / `Datas` | 当前页数据 |
| `TotalCount` | 数据总数 |
| `Page` | 当前页码 |
| `PageSize` | 页大小 |
| `PageCount` | 总页数 |

> 默认分页大小由 `SixnetDataOptions.DefaultPagingSize` 控制（默认 20），可在 [数据库配置](database-config.md) 中覆盖。
