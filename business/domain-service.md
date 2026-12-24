# 业务服务

业务服务（领域服务）封装对单一实体的查询与写入，分为**查询服务**（Query）与**命令服务**（Command）。涉及的命名空间：`Sixnet.Development.Domain.Service`、`Sixnet.Development.Domain.Model`。

## 1. 服务基类

| 基类 | 说明 |
|------|------|
| `SixnetBaseDomainService<TEntity>` | 基类，提供受保护的 `repository`（`ISixnetRepository<TEntity>`） |
| `SixnetBaseQueryService<TEntity>` | 查询服务，提供 `Get` / `GetList` / `GetPaging` / `GetAll` |
| `SixnetBaseCommandService<TEntity>` | 命令服务，提供 `Save` / `Update` / `Delete` 及可重写钩子 |

框架按命名约定自动注册服务（类名以 `Service` 结尾），业务服务无需手动 `AddScoped` / `AddTransient`。

## 2. 查询服务

继承 `SixnetBaseQueryService<T>`，实现查询接口，通过受保护的 `repository` 执行查询：

```csharp
public interface IUserQueryService : ISixnetQueryService<User>
{
    Task<bool> ExistAccountNameAsync(string accountName);
}

public class UserQueryService : SixnetBaseQueryService<User>, IUserQueryService
{
    public async Task<bool> ExistAccountNameAsync(string accountName)
    {
        return await repository.ExistsAsync(u => u.AccountName == accountName)
            .ConfigureAwait(false);
    }
}
```

内置查询方法（同步 + `…Async`）：

| 方法 | 说明 |
|------|------|
| `Get(queryable / filter / condition / id / id+version)` | 单条 |
| `GetList(queryable / filter / condition / ids)` | 列表 |
| `GetPaging(filter / queryable / condition, page, pageSize)` | 分页 |
| `GetAll(includeArchived)` | 全部 |

## 3. 命令服务

继承 `SixnetBaseCommandService<T>`，实现命令接口。核心是 `Save` / `SaveAsync`（自动判断新增或更新）：

```csharp
public interface IUserCommandService : ISixnetCommandService<User>
{
    Task<User> SaveAsync(User user);
}

public class UserCommandService : SixnetBaseCommandService<User>, IUserCommandService
{
    public Task<User> SaveAsync(User user)
    {
        return SaveAsync(user);   // 主键为空则新增，否则更新
    }
}
```

### 保存钩子

重写 `SaveDataBeforeAsync` / `SaveDataAfterAsync` 在保存前后插入业务逻辑：

```csharp
protected override async Task SaveDataBeforeAsync(
    SixnetSaveDataContext<User> context, Action<SixnetDataOperationOptions> configure = null)
{
    var newData = context.NewData;
    if (context.IsUpdate)
    {
        // 更新场景，可访问 context.OldData
        // 配置更新行为，例如不更新密码字段
        context.ConfigureUpdate(updateOptions =>
        {
            updateOptions.IgnoreFields(nameof(User.Password));
        });
    }
    else
    {
        // 新增场景，可以调整要保存的数据，例如密码加密等
        newData.Password = EncryptPassword(newData.Password);
    }
}

protected override async Task SaveDataAfterAsync(
    SixnetSaveDataContext<User> context, Action<SixnetDataOperationOptions> configure = null)
{
    // 保存成功后：发布业务事件
    await SixnetEventBus.PublishAsync(new UserUpdatedEvent
    {
        NewUser = context.NewData
    });
}
```

`SixnetSaveDataContext<T>` 关键成员：

| 成员 | 说明 |
|------|------|
| `SaveInfo` | 原始保存参数（`SixnetSaveDataInfo<T>`：`Data`、`IncludeArchived`） |
| `NewData` | 待保存数据 |
| `OldData` | 更新场景的原数据 |
| `IsUpdate` | 是否为更新 |
| `IncludeArchived` | 是否包含归档 |
| `ConfigureUpdate(Action<SixnetUpdateEntityOptions>)` | 配置差异更新选项 |

### 更新 / 删除

命令服务提供受保护的 `UpdateAsync` 与 `DeleteById` / `DeleteByIds`：

```csharp
// 更新
await UpdateAsync(u => u.Password == newPassword, u => u.Id == userId).ConfigureAwait(false);

// 删除
await DeleteByIdsAsync(ids).ConfigureAwait(false);
```

## 4. 业务编排与事务

命令/查询服务通常在业务层通过 `SixnetUnitOfWork` 编排，统一提交事务：

```csharp
public class UserBusiness(IUserCommandService userCommandService) : IUserBusiness
{
    public Task<UserDto> SaveAsync(SaveUserDto dto)
    {
        return SixnetUnitOfWork.ExecuteAsync(async wctx =>
        {
            var user = await userCommandService.SaveAsync(dto.MapTo<User>()).ConfigureAwait(false);
            await wctx.CommitAsync().ConfigureAwait(false);
            return user.MapTo<UserDto>();
        });
    }
}
```
