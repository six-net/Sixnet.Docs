# 加载关联数据

关联数据加载用于在查询出主数据后，按需把关联对象填充到 DTO 的关联属性上。涉及的命名空间：`Sixnet.Development.Association`。

## 1. 声明关联关系

在 DTO 的关联属性上用 `[SixnetAssociating]` 特性声明关联，关联的 DTO 类型用 `[SixnetAssociatingEntity]` 声明对应的实体：

```csharp
// 关联实体
[SixnetEntity(TableName = "Sys_Address")]
public class Address : SixnetIdEntity<long, Address>
{
    [SixnetEntityField(Description = "名称", DbLength = 100)]
    public string Name { get; set; }
}

// 关联 DTO（声明对应实体）
[SixnetAssociatingEntity(typeof(Address))]
public class AddressDto
{
    public long Id { get; set; }
    public string Name { get; set; }
}

// 源 DTO
public class UserDto
{
    public long Id { get; set; }
    public long AddressId { get; set; }
    public string AccountName { get; set; }

    // 关联属性：identityPropertyNames 指定源侧的关联标识字段
    [SixnetAssociating(new[] { nameof(AddressId) })]
    public AddressDto Address { get; set; }
}
```

`[SixnetAssociating]` 参数：

| 参数 | 说明 |
|------|------|
| `identityPropertyNames` | 源侧关联标识字段名（对应关联实体/DTO 的同名字段） |
| `includeHistorical` | 是否包含历史版本数据（默认 `true`） |
| `includeArchived` | 是否包含归档数据（默认 `true`） |
| `associatedType` | 关联 DTO 类型（不填则取属性类型） |
| `associatedEntityType` | 关联实体类型（不填则从 `[SixnetAssociatingEntity]` 推断） |

## 2. 加载关联数据

### 2.1 设置需要加载的关联数据

**方式一：手动构造 `SixnetAssociationLoadable`**

```csharp
var loadable = new SixnetAssociationLoadable();
loadable.Need(nameof(UserDto.Address));                          // 单个属性
loadable.Need(nameof(UserDto.Address), nameof(UserDto.Role));    // 多个属性
```

`SixnetAssociationLoadable` 关键方法：`Need(params string[])`、`Need(IEnumerable<string>)`、`Need(ISixnetAssociationLoadable)`、`Allow(name)`、`GetDataNames()`。

**方式二：通过继承 `SixnetQueryableFilter` 的筛选器**

查询筛选参数 `SixnetQueryableFilter` 本身即 `SixnetAssociationLoadable`，可直接在筛选器上 `Need(...)` 声明需加载的关联：

```csharp
public class UserFilter : SixnetQueryableFilter
{
    public override ISixnetQueryable CreateQueryable(bool useForPaging = false)
    {
        return SixnetQuerier.Create<User>().Where(u => u.Id > 0);
    }
}

// 使用处：声明需要加载的关联属性
var filter = new UserFilter();
filter.Need(nameof(UserDto.Address));
```

### 2.2 执行关联数据加载

**方式一：手动调用 `SixnetAssociationManager.LoadDatas`**

```csharp
// 按属性名加载
await SixnetAssociationManager.LoadDatasAsync(users, nameof(UserDto.Address))
    .ConfigureAwait(false);

// 按 loadable 加载
var loadable = new SixnetAssociationLoadable();
loadable.Need(nameof(UserDto.Address));
await SixnetAssociationManager.LoadDatasAsync(users, loadable).ConfigureAwait(false);
```

`SixnetAssociationManager` 加载方法：

| 方法 | 说明 |
|------|------|
| `LoadDatas<T>(T data, ISixnetAssociationLoadable)` | 单个对象 |
| `LoadDatas<T>(IEnumerable<T>, ISixnetAssociationLoadable)` | 集合 |
| `LoadDatas<T>(IEnumerable<T>, params string[] propertyNames)` | 按属性名加载 |
| `LoadDatasAsync<T>(...)` | 异步版本 |

**方式二：通过映射/转换自动加载**

`MapTo` / `MapToAsync` 与 `ConvertTo` / `ConvertToAsync`（`SixnetPagingInfo`）在转换 DTO 时会自动加载关联数据，均支持传入 `ISixnetAssociationLoadable` 或 `params string[]`：

```csharp
// 对象映射（自动加载关联）
var userDto = await user.MapToAsync<UserDto>(filter).ConfigureAwait(false);   // loadable
var userDto2 = await user.MapToAsync<UserDto>(nameof(UserDto.Address)).ConfigureAwait(false);   // 属性名

// 分页转换（自动加载关联）
var userDtoPaging = await userPaging.ConvertToAsync<UserDto>(filter).ConfigureAwait(false);
var userDtoPaging2 = await userPaging.ConvertToAsync<UserDto>(nameof(UserDto.Address)).ConfigureAwait(false);
```

## 3. 自定义获取关联数据

对于需要自定义加载逻辑的关联，实现 `ISixnetAssociatedDataProvider<T>`：

```csharp
public class MyAddressDataProvider : ISixnetAssociatedDataProvider<AddressDto>
{
    public Task LoadAssociatedDatasAsync(SixnetLoadAssociatedDataContext context)
    {
        // 自定义加载关联数据
        return Task.CompletedTask;
    }
}
```

框架按关联 DTO 类型解析 `ISixnetAssociatedDataProvider<T>`；未找到时回退到默认 provider（基于关联实体按标识字段查询）。

> 若关联的 DTO 直接对应实体（DTO 即实体），框架内置 `ISixnetDefaultAssociatedDataProvider<,>` 会自动按标识字段批量查询填充。
