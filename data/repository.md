# 仓储模式

仓储模式由 `Sixnet.Development.Repository` 提供，通过 `ISixnetRepository<TEntity>` 封装对单一实体的数据操作，支持表达式与查询对象两种条件方式。它是对 `ISixnetDataClient` 的一层便捷封装。

涉及的命名空间：`Sixnet.Development.Repository`、`Sixnet.DependencyInjection`。

## 1. 获取仓储

```csharp
using Sixnet.DependencyInjection;
using Sixnet.Development.Repository;

// 方式一：直接获取
var repository = SixnetContainer.GetRepository<User>();

// 方式二：构造函数注入
public class UserService
{
    private readonly ISixnetRepository<User> repository;
    public UserService(ISixnetRepository<User> repository)
    {
        this.repository = repository;
    }
}
```

## 2. 新增

```csharp
var user = new User { AccountName = "admin", Status = UserStatus.Running };

await repository.AddAsync(user).ConfigureAwait(false);                    // 单条
long id = await repository.AddReturnIdentityAsync<long>(user).ConfigureAwait(false);  // 返回主键
await repository.AddAsync(users).ConfigureAwait(false);                   // 批量
List<long> ids = await repository.AddReturnIdentitiesAsync<long>(users).ConfigureAwait(false);
```

## 3. 修改

```csharp
// 赋值表达式 + 条件表达式
await repository.UpdateAsync(u => u.Password == newPassword, u => u.Id == userId).ConfigureAwait(false);

// SixnetFieldsAssignment + 条件
var fields = SixnetFieldsAssignment.Create<User>(u => u.AuthFailNum == 0);
fields.SetNewValue<User>(u => u.Status == UserStatus.Running);
await repository.UpdateAsync(fields, u => u.Id == userId).ConfigureAwait(false);

// 按实体更新
await repository.UpdateAsync(user).ConfigureAwait(false);
```

## 4. 删除

```csharp
await repository.DeleteAsync(u => u.Id == userId).ConfigureAwait(false);   // 条件
await repository.DeleteAsync(user).ConfigureAwait(false);                  // 实体
await repository.DeleteAsync(users).ConfigureAwait(false);                 // 批量
```

## 5. 查询

```csharp
// 单条
User user = await repository.GetAsync(u => u.Id == userId).ConfigureAwait(false);

// 列表
List<User> users = await repository.GetListAsync(u => u.Status == UserStatus.Running)
    .ConfigureAwait(false);

// 查询对象
var query = SixnetQuerier.Create<User>().Where(u => u.Super == true);
List<User> supers = await repository.GetListAsync(query).ConfigureAwait(false);
```

## 6. 分页

```csharp
SixnetPagingInfo<User> paging = await repository.GetPagingAsync(
    u => u.Status == UserStatus.Running, page: 1, pageSize: 20).ConfigureAwait(false);

SixnetPagingInfo<User> paging2 = await repository.GetPagingAsync(
    SixnetQuerier.Create<User>().Where(u => u.Super == true), 1, 20).ConfigureAwait(false);
```

## 7. 聚合

```csharp
bool exists = await repository.ExistsAsync(u => u.AccountName == name).ConfigureAwait(false);
int count = await repository.CountAsync(u => u.Status == UserStatus.Running).ConfigureAwait(false);
long maxId = await repository.MaxAsync<long>(u => u.Id).ConfigureAwait(false);
long minId = await repository.MinAsync<long>(u => u.Id).ConfigureAwait(false);
int sum = await repository.SumAsync<int>(u => u.AuthFailNum).ConfigureAwait(false);
```

## 8. 转换查询对象

仓储调用 `AsQueryable` 返回 `ISixnetQueryable<T>`，可链式组织查询后执行：

```csharp
List<User> users = await repository.AsQueryable()
    .Where(u => u.Status == UserStatus.Running)
    .OrderBy(u => u.Id, true)
    .Take(10)
    .ToListAsync().ConfigureAwait(false);
```
