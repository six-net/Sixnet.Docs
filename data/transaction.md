# 数据库事务

Sixnet 提供两种事务控制方式：直接使用 `ISixnetDataClient` 管理事务，或使用 `SixnetUnitOfWork`（工作单元）。涉及的命名空间：`Sixnet.Development.Data`、`Sixnet.Development.Data.Client`、`Sixnet.Development.Work`。

## 1. ISixnetDataClient 事务

用 `SixnetDataManager.GetClient(useTransaction: true)` 获取带事务的客户端，操作完成后 `Commit` 提交，异常时 `Rollback` 回滚：

```csharp
using Sixnet.Development.Data;
using Sixnet.Development.Data.Client;

using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    try
    {
        await client.InsertAsync(newUser).ConfigureAwait(false);
        await client.InsertAsync(newRole).ConfigureAwait(false);

        await client.CommitAsync().ConfigureAwait(false);   // 提交事务
    }
    catch
    {
        client.Rollback();                                  // 回滚事务
        throw;
    }
}
```

也可显式 `Open()` 后操作，最后 `Close()`；同步版本用 `Commit()` / `Rollback()`。

`GetClient` 可指定隔离级别：

```csharp
using var client = SixnetDataManager.GetClient(
    useTransaction: true,
    isolationLevel: SixnetDataIsolationLevel.Serializable);
```

## 2. SixnetUnitOfWork 工作单元

`SixnetUnitOfWork` 提供 `Execute` / `ExecuteAsync` / `Execute<T>` / `ExecuteAsync<T>`，在委托内完成多步写操作后调用 `wctx.CommitAsync()` 提交：

```csharp
using Sixnet.Development.Work;

await SixnetUnitOfWork.ExecuteAsync(async wctx =>
{
    await userCommandService.SaveAsync(newUser).ConfigureAwait(false);
    await roleCommandService.SaveAsync(newRole).ConfigureAwait(false);

    await wctx.CommitAsync().ConfigureAwait(false);   // 提交事务
});
```

带返回值：

```csharp
var result = await SixnetUnitOfWork.ExecuteAsync(async wctx =>
{
    var user = await userCommandService.SaveAsync(newUser).ConfigureAwait(false);
    await wctx.CommitAsync().ConfigureAwait(false);
    return user;
});
```

### 指定服务器 / 隔离级别

```csharp
await SixnetUnitOfWork.ExecuteAsync(new[] { "main" }, async wctx =>
{
    // 在服务器 "main" 上执行
    await wctx.CommitAsync().ConfigureAwait(false);
}, setting => setting.IsolationLevel = SixnetDataIsolationLevel.Serializable);
```

`SixnetUnitOfWorkSetting` 支持 `IsolationLevel`、`AutoCommit`、`RetryTimes`、`NotRetry` 等设置。

### 手动管理工作单元

除 `Execute` 系列外，也可用 `using` + `SixnetUnitOfWork.Create()` 手动管理工作单元生命周期：

```csharp
using (var work = SixnetUnitOfWork.Create())
{
    // 工作单元内的数据操作自动挂到 work.DataClient 上
    await userCommandService.SaveAsync(newUser).ConfigureAwait(false);
    await roleCommandService.SaveAsync(newRole).ConfigureAwait(false);

    await work.CommitAsync().ConfigureAwait(false);   // 提交事务
}
```

`SixnetUnitOfWork.Create` 重载：

| 重载 | 说明 |
|------|------|
| `Create(SixnetDataIsolationLevel? isolationLevel)` | 默认服务器 + 指定隔离级别 |
| `Create(IEnumerable<string> databaseServerConfigNames, isolationLevel)` | 指定服务器名 |
| `Create(IEnumerable<SixnetDatabaseServer> servers, isolationLevel)` | 指定服务器对象 |

返回的 `ISixnetWork` 提供：

| 成员 | 说明 |
|------|------|
| `DataClient` | 当前工作单元的事务数据客户端 |
| `Commit()` / `CommitAsync()` | 提交事务 |
| `Rollback()` | 回滚事务 |
| `SubscribeCommitSuccessEvent(...)` | 订阅提交成功事件 |

```csharp
using (var work = SixnetUnitOfWork.Create(new[] { "main" }, SixnetDataIsolationLevel.Serializable))
{
    var dataClient = work.DataClient;
    await dataClient.InsertAsync(newUser).ConfigureAwait(false);
    await work.CommitAsync().ConfigureAwait(false);
}
```

> 相对而言，`Execute` / `ExecuteAsync` 会自动处理提交与释放，是推荐方式；`Create` + `using` 适合需要手动控制提交/回滚时机或订阅工作单元事件的场景。

### 工作单元与数据客户端的关系

当处于 `SixnetUnitOfWork` 工作单元中时，`SixnetUnitOfWork.Current.DataClient` 即当前事务的数据客户端。此时在工作单元范围内执行的数据操作会自动挂到该客户端上，统一提交或回滚。因此工作单元适合编排多步骤、跨服务的写操作。

> 重试策略可在 `ConfigureUnitOfWork`（`SixnetUnitOfWorkOptions`）中全局配置，也可在 `SixnetUnitOfWorkSetting` 中按次指定。
