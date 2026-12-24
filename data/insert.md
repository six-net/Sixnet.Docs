# 新增数据

新增数据通过 `ISixnetDataClient` 执行。写操作用 `useTransaction: true` 获取客户端，操作完成后 `Commit` 提交。涉及的命名空间：`Sixnet.Development.Data`、`Sixnet.Development.Data.Client`。

## 1. 新增单条 / 批量

```csharp
using Sixnet.Development.Data;
using Sixnet.Development.Data.Client;

var user = new User
{
    AccountName = "admin",
    PersonName = "管理员",
    Status = UserStatus.Running
};

using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    // 新增单条
    await client.InsertAsync(user).ConfigureAwait(false);

    // 批量新增
    var users = new List<User> { user1, user2 };
    await client.InsertAsync(users).ConfigureAwait(false);

    await client.CommitAsync().ConfigureAwait(false);
}
```

## 2. 返回自增 / 生成主键

```csharp
using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    // 返回单个主键
    long id = await client.InsertReturnIdentityAsync<User, long>(user).ConfigureAwait(false);

    // 批量返回主键
    List<long> ids = await client.InsertReturnIdentitiesAsync<User, long>(users)
        .ConfigureAwait(false);

    await client.CommitAsync().ConfigureAwait(false);
}
```

> 新增时框架会自动处理：主键生成（`GeneratedId` / `Increment` 角色）、创建时间、上传路径等（见 [实体类配置](entity.md) 的运行时行为）。

## 3. 批量插入

大数据量场景可用 `BulkInsert`：

```csharp
using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    await client.BulkInsertAsync(users).ConfigureAwait(false);
    await client.CommitAsync().ConfigureAwait(false);
}
```

## 4. 事务中新增

写操作建议包裹事务（见 [数据库事务](transaction.md)）：

```csharp
using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    await client.InsertAsync(user).ConfigureAwait(false);
    await client.InsertAsync(role).ConfigureAwait(false);
    await client.CommitAsync().ConfigureAwait(false);
}
```
