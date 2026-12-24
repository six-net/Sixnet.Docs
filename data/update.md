# 修改数据

修改数据通过 `ISixnetDataClient` 执行，用赋值表达式或 `SixnetFieldsAssignment` 指定要更新的字段，再配合条件表达式/查询对象。涉及的命名空间：`Sixnet.Development.Data`、`Sixnet.Development.Data.Client`、`Sixnet.Development.Data.Field`。

## 1. 按表达式更新

用 `u => u.字段 == 新值` 表示「字段 = 新值」：

```csharp
using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    // 按条件更新：把用户 Id 为 userId 的密码改为 newPassword
    int affected = await client.UpdateAsync<User>(
        u => u.Password == newPassword,      // 赋值表达式
        u => u.Id == userId).ConfigureAwait(false);   // 条件表达式

    await client.CommitAsync().ConfigureAwait(false);
}
```

## 2. 按自定义字段更新

`SixnetFieldsAssignment` 支持组合多个字段的赋值：

```csharp
var updateFields = SixnetFieldsAssignment.Create<User>(u => u.AuthFailNum == user.AuthFailNum);
updateFields.SetNewValue<User>(u => u.Status == UserStatus.Locked);   // 追加一个字段

using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    await client.UpdateAsync<User>(updateFields, u => u.Id == user.Id).ConfigureAwait(false);
    await client.CommitAsync().ConfigureAwait(false);
}
```

也可用字符串字段名 + 值：

```csharp
var assignment = SixnetFieldsAssignment.Create();
assignment.SetNewValue(nameof(User.Status), UserStatus.Locked);
assignment.SetNewValue(nameof(User.AuthFailNum), 0);

await client.UpdateAsync<User>(assignment, u => u.Id == userId).ConfigureAwait(false);
```

## 3. 按查询对象更新

```csharp
var query = SixnetQuerier.Create<User>().Where(u => u.Status == UserStatus.Running);

using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    await client.UpdateAsync(u => u.Status == UserStatus.Locked, query).ConfigureAwait(false);
    await client.CommitAsync().ConfigureAwait(false);
}
```

## 4. 按实体更新

传入实体对象按主键更新：

```csharp
using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    await client.UpdateAsync(user).ConfigureAwait(false);
    await client.CommitAsync().ConfigureAwait(false);
}
```

## 5. 按实体差异更新

`SixnetBaseEntity<T>` 提供 `UpdateFrom` / `UpdateFromAsync`，对比当前实体与新数据，生成**只包含变化字段**的 `SixnetFieldsAssignment`，适合「先取后改」的差异更新场景：

```csharp
// 1. 取旧数据
User currentData;
using (var queryClient = SixnetDataManager.GetClient(autoOpen: true))
{
    currentData = await queryClient.QueryFirstAsync<User>(u => u.Id == userId).ConfigureAwait(false);
}

// 2. 克隆出新数据并修改
var newData = currentData.Clone();
newData.PersonName = "新姓名";

// 3. 生成差异赋值（只含变化字段，且会把变化写回 currentData）
var assignment = currentData.UpdateFrom(newData);

// 4. 提交
using (var client = SixnetDataManager.GetClient(useTransaction: true))
{
    await client.UpdateAsync<User>(assignment, u => u.Id == userId).ConfigureAwait(false);
    await client.CommitAsync().ConfigureAwait(false);
}
```

- `UpdateFromAsync(newData, configure)` 是异步版本，返回 `Task<SixnetFieldsAssignment>`。
- `GetUpdatedFields(newData, configure)` / `GetUpdatedFieldsAsync(...)` 只计算差异赋值，**不写回当前实体**。
- 返回的 `SixnetFieldsAssignment` 含 `NewValues`（新值）与 `OldValues`（旧值），可用于审计或乐观锁校验。

### 参数配置 SixnetUpdateEntityOptions

`UpdateFrom` / `UpdateFromAsync` / `GetUpdatedFields` 均可传入 `Action<SixnetUpdateEntityOptions>` 定制差异计算：

| 配置项 | 类型 | 说明 |
|--------|------|------|
| `IncludeUnupdatableFields` | `bool` | 是否包含标记为不可更新（`Behavior = NotUpdate`）的字段，默认忽略 |
| `IncludeDefaultIgnoredRoleFields` | `bool` | 是否包含默认忽略的角色字段（主键、版本、历史标记等），默认忽略 |
| `IgnoreFields(params string[])` | 方法 | 忽略指定字段名 |

```csharp
var assignment = currentData.UpdateFrom(newData, updateOptions =>
{
    updateOptions.IncludeUnupdatableFields = true;        // 包含不可更新字段
    updateOptions.IgnoreFields(nameof(User.Password));    // 忽略密码字段
});
```

## 6. 查询对象链式更新

`ISixnetQueryable<T>` 提供链式 `Update`，无需经过 `ISixnetDataClient`：

```csharp
// 表达式赋值（泛型 ISixnetModelQueryable<T>.Update，Where 链式指定条件）
int affected = await SixnetQuerier.Create<User>()
    .Where(u => u.Id == userId)                        // 条件
    .UpdateAsync(u => u.Password == newPassword).ConfigureAwait(false);   // 赋值

// SixnetFieldsAssignment（非泛型 ISixnetQueryable.Update）
var fields = SixnetFieldsAssignment.Create<User>(u => u.AuthFailNum == 0);
int affected2 = SixnetQuerier.Create<User>()
    .Where(u => u.Status == UserStatus.Locked)
    .Update(fields);
```
