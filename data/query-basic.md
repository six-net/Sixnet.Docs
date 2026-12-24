# 基本查询

查询通过 `ISixnetDataClient` 执行，查询对象用 `SixnetQuerier.Create<T>()` 构建。涉及的命名空间：`Sixnet.Development.Data`、`Sixnet.Development.Data.Client`、`Sixnet.Development.Queryable`、`Sixnet.Development.Data.Field`。

获取数据客户端：

```csharp
using Sixnet.Development.Data;
using Sixnet.Development.Data.Client;

// 只读查询：autoOpen 表示自动打开连接
using var client = SixnetDataManager.GetClient(autoOpen: true);
```

## 1. 条件 Where / WhereIf

`ISixnetQueryable` 提供条件拼接，泛型版本支持表达式：

```csharp
// 表达式条件
var query = SixnetQuerier.Create<User>()
    .Where(u => u.Status == UserStatus.Running)
    .WhereIf(roleId.HasValue, u => u.Id == roleId.Value);   // 条件成立才追加

var users = await client.QueryAsync<User>(query).ConfigureAwait(false);

// 直接条件表达式查询
var users2 = await client.QueryAsync<User>(u => u.Status == UserStatus.Running)
    .ConfigureAwait(false);
```

`Where` 重载：

| 重载 | 说明 |
|------|------|
| `ISixnetQueryable.Where(ISixnetCondition)` | 非泛型，条件对象 |
| `ISixnetQueryable<T>.Where(Expression<Func<T, bool>>, connector)` | 泛型，表达式，`connector` 默认 `And` |
| `ISixnetQueryable<T>.WhereIf(bool, Expression<...>, connector)` | 泛型，条件成立才追加 |

## 2. 排序 OrderBy

```csharp
var query = SixnetQuerier.Create<User>()
    .Where(u => u.Status == UserStatus.Running)
    .OrderBy(u => u.Id, true);    // 第二个参数 true = 降序
```

`OrderBy` 重载：

| 重载 | 说明 |
|------|------|
| `ISixnetQueryable.OrderBy(ISixnetField, bool desc)` | 非泛型，按字段 |
| `ISixnetQueryable<T>.OrderBy(Expression<Func<T, object>>, bool desc)` | 泛型，按表达式 |

## 3. 查询字段 Select

`Select` 有三种形式：按字段数组投影、按单字段表达式投影、以及投影为数据源/临时表。

```csharp
// 按字段数组（非泛型）
ISixnetQueryable q = SixnetQuerier.Create<User>()
    .Select(
        SixnetDataField.Create(nameof(User.Id), typeof(User)),
        SixnetDataField.Create(nameof(User.AccountName), typeof(User)));

// 按字段数组（泛型，保持链式类型）
var query = SixnetQuerier.Create<User>()
    .Select(SixnetDataField.Create(nameof(User.AccountName), typeof(User)));

// 按单字段表达式投影
var idQuery = SixnetQuerier.Create<User>()
    .Select<long>(u => u.Id);

// 投影为数据源 / 临时表（返回类型变为 TResult）
var source = SixnetQuerier.Create<User>().SelectAsSource(u => u.Id);
var temp = SixnetQuerier.Create<User>().SelectAsTempTable(u => u.Id);
```

`Select` 重载：

| 重载 | 返回类型 |
|------|----------|
| `ISixnetQueryable.Select(params ISixnetField[])` | `ISixnetQueryable` |
| `ISixnetQueryable<T>.Select(params ISixnetField[])` | `ISixnetQueryable<T>` |
| `ISixnetQueryable<T>.Select<TResult>(Expression<Func<T, TResult>>)` | `ISixnetQueryable<T>` |
| `ISixnetQueryable<T>.SelectAsSource<TResult>(Expression<...>)` | `ISixnetQueryable<TResult>` |
| `ISixnetQueryable<T>.SelectAsTempTable<TResult>(Expression<...>)` | `ISixnetQueryable<TResult>` |

## 4. 去重 Distinct

```csharp
var query = SixnetQuerier.Create<User>()
    .Select(SixnetDataField.Create(nameof(User.Status), typeof(User)))
    .Distinct();

var statuses = await client.QueryAsync<User>(query).ConfigureAwait(false);
```

`Distinct()` 无参，非泛型返回 `ISixnetQueryable`，泛型返回 `ISixnetQueryable<T>`。

## 5. 取前 N 条 / 跳过 Take

```csharp
var query = SixnetQuerier.Create<User>()
    .OrderBy(u => u.Id, true)
    .Take(10);            // 前 10 条
// .Take(10, 20)          // 跳过 20 条后取 10 条
```

## 6. 聚合 Count / Exists / Max / Min / Sum / Avg

通过 `ISixnetDataClient` 执行聚合：

```csharp
bool exists = await client.ExistsAsync<User>(u => u.AccountName == name).ConfigureAwait(false);
int count = await client.CountAsync<User>(u => u.Status == UserStatus.Running).ConfigureAwait(false);
long maxId = await client.MaxAsync<User, long>(u => u.Id, u => u.Id > 0).ConfigureAwait(false);
long minId = await client.MinAsync<User, long>(u => u.Id, u => u.Id > 0).ConfigureAwait(false);
int sum = await client.SumAsync<User, int>(u => u.AuthFailNum, u => u.Id > 0).ConfigureAwait(false);
```

也可基于查询对象：

```csharp
var query = SixnetQuerier.Create<User>().Where(u => u.Super == true);
int count = await client.CountAsync(query).ConfigureAwait(false);
long max = await client.MaxAsync<long>(query).ConfigureAwait(false);
```

## 7. 分组 GroupBy / Having

```csharp
var query = SixnetQuerier.Create<User>()
    .GroupBy(nameof(User.Status))                     // 按字段名分组
    .Having(SixnetQuerier.Create<User>()
        .Count(u => u.Id) > 10);                      // 分组后过滤
```

`GroupBy` 重载：

| 重载 | 说明 |
|------|------|
| `GroupBy(params string[] fieldNames)` | 按字段名 |
| `GroupBy(params ISixnetField[] fields)` | 按字段对象 |
| `GroupBy(Expression<Func<T, object>> fields)` | 泛型，按表达式 |

## 8. 获取单条 / 列表

```csharp
// 单条
User user = await client.QueryFirstAsync<User>(u => u.Id == userId).ConfigureAwait(false);
User first = await client.QueryFirstAsync<User>(
    SixnetQuerier.Create<User>().Where(u => u.Status == UserStatus.Running)).ConfigureAwait(false);

// 列表
List<User> users = await client.QueryAsync<User>(u => u.Status == UserStatus.Running)
    .ConfigureAwait(false);
```

## 9. 过滤器 Filter

```csharp
var query = SixnetQuerier.Create<User>()
    .Where(u => u.Id > 0)
    .IgnoreFilter<TFilter>() // 忽略指定类型的数据过滤器
    .IncludeArchived()      // 包含已归档数据
    .IgnoreIsolation();     // 忽略租户隔离
```

## 10. 链式数据操作

`ISixnetQueryable`提供一组链式执行方法，可直接在查询对象上执行，不必经过 `ISixnetDataClient`：

```csharp
// 列表
List<User> users = await SixnetQuerier.Create<User>()
    .Where(u => u.Status == UserStatus.Running)
    .ToListAsync().ConfigureAwait(false);

// 单条
User first = await SixnetQuerier.Create<User>()
    .Where(u => u.Super == true)
    .FirstAsync().ConfigureAwait(false);

// 是否存在 / 数量
bool any = await SixnetQuerier.Create<User>()
    .Where(u => u.Super == true).AnyAsync().ConfigureAwait(false);
int count = await SixnetQuerier.Create<User>().CountAsync().ConfigureAwait(false);

// 聚合（表达式字段）
long maxId = await SixnetQuerier.Create<User>().MaxAsync<long>(u => u.Id).ConfigureAwait(false);
long minId = await SixnetQuerier.Create<User>().MinAsync<long>(u => u.Id).ConfigureAwait(false);
int sum = await SixnetQuerier.Create<User>().SumAsync<int>(u => u.AuthFailNum).ConfigureAwait(false);

// 分页
SixnetPagingInfo<User> paging = await SixnetQuerier.Create<User>()
    .Where(u => u.Status == UserStatus.Running)
    .ToPagingAsync(1, 20).ConfigureAwait(false);
```

链式执行方法一览：

| 方法 | 说明 |
|------|------|
| `ToList()` / `ToListAsync()` | 返回列表（泛型 `ISixnetQueryable<T>` 上返回 `List<T>`；非泛型为 `ToList<T>()`） |
| `First()` / `FirstAsync()` | 返回第一条 |
| `Any()` / `AnyAsync()` | 是否存在数据 |
| `Count()` / `CountAsync()` | 数据数量 |
| `Max<TValue>(expr)` / `Min` / `Sum` / `Avg` | 聚合（表达式字段）；非泛型 `Max<TValue>()` 作用于已 `Select` 的字段 |
| `Scalar<TValue>()` / `ScalarAsync<TValue>()` | 标量值（作用于已 `Select` 的字段） |
| `ToPaging()` / `ToPagingAsync()` | 分页 |
| `Update(expr)` / `UpdateAsync(expr)` | 链式更新（见 [修改数据](update.md)） |
| `Delete()` / `DeleteAsync()` | 链式删除（见 [删除数据](delete.md)） |

非泛型 `ISixnetQueryable` 的链式方法带类型参数（`ToList<T>()` / `First<T>()` / `ToPaging<T>()`），泛型 `ISixnetQueryable<T>` 继承的 `ISixnetModelQueryable<T>` 提供无类型参数的重载（`ToList()` / `First()` / `ToPaging()`）。
