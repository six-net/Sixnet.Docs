# 删除数据

删除数据通过 `ISixnetDataClient` 执行。若实体含归档字段（`Archive` 角色），框架会自动**逻辑删除（归档）**而非物理删除。涉及的命名空间：`Sixnet.Development.Data`、`Sixnet.Development.Data.Client`。

## 1. 按条件删除

```csharp
using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    // 按条件表达式删除
    int affected = await client.DeleteAsync<User>(u => u.Id == userId).ConfigureAwait(false);

    // 按查询对象删除
    var query = SixnetQuerier.Create<User>().Where(u => u.Status == UserStatus.Locked);
    int affected2 = await client.DeleteAsync(query).ConfigureAwait(false);

    await client.CommitAsync().ConfigureAwait(false);
}
```

## 2. 按实体删除

```csharp
using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    await client.DeleteAsync(user).ConfigureAwait(false);          // 单条
    await client.DeleteAsync(users).ConfigureAwait(false);         // 批量

    await client.CommitAsync().ConfigureAwait(false);
}
```

## 3. 逻辑删除 / 归档

实体的 `Archive` 字段角色控制删除行为：

- 若实体有 `Archive` 字段（如 `SixnetArchiveableXxx` 基类，含 `IsArchived`），删除时框架自动把 `IsArchived` 置为 `true`（逻辑删除），而非物理删除。
- 若实体无 `Archive` 字段，则执行物理删除。
- 配置 `SixnetDataOptions.DisableLogicalDelete = true` 可强制物理删除。

归档数据默认不参与查询，需要时用 `IncludeArchived()` 包含：

```csharp
var all = await client.QueryAsync<User>(
    SixnetQuerier.Create<User>().Where(u => u.Id > 0).IncludeArchived())
    .ConfigureAwait(false);
```

## 4. 级联删除

框架提供级联删除事件（`SixnetCascadingDeletingDataEvent`），可订阅以处理删除主数据时级联清理关联数据，详见 [数据事件](advanced.md)。

## 5. 事务中删除

```csharp
using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    await client.DeleteAsync<User>(u => u.Id == userId).ConfigureAwait(false);
    await client.DeleteAsync<UserRole>(ur => ur.UserId == userId).ConfigureAwait(false);
    await client.CommitAsync().ConfigureAwait(false);
}
```

## 6. 查询对象链式删除

`ISixnetQueryable` 提供链式 `Delete`，无需经过 `ISixnetDataClient`：

```csharp
int affected = await SixnetQuerier.Create<User>()
    .Where(u => u.Status == UserStatus.Locked)
    .DeleteAsync().ConfigureAwait(false);
```
