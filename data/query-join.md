# 联表查询

联表查询用 `SixnetQuerier.Create<TFirst, TSecond, ...>()` 创建多模型查询对象，通过 `InnerJoin` / `LeftJoin` / `RightJoin` 关联，用 `ISixnetDataClient.QueryMapping` 映射结果。涉及的命名空间：`Sixnet.Development.Data`、`Sixnet.Development.Data.Client`、`Sixnet.Development.Queryable`。

## 1. InnerJoin / LeftJoin / RightJoin

```csharp
using var client = SixnetDataManager.GetClient(autoOpen: true);

// 用户 关联 地址（User.AddressId -> Address.Id）
var query = SixnetQuerier.Create<User, Address>()
    .InnerJoin((u, a) => u.AddressId == a.Id)
    .Where((u, a) => u.Status == UserStatus.Running)
    .OrderBy(u => u.Id, true);

// LeftJoin / RightJoin 用法相同
var leftQuery = SixnetQuerier.Create<User, Address>()
    .LeftJoin((u, a) => u.AddressId == a.Id);
```

`InnerJoin` / `LeftJoin` / `RightJoin` 均有 `…If(predicate, ...)` 条件变体，用于按需拼接；也支持传入 `ISixnetQueryable` 作为第二表。

## 2. 映射查询结果 QueryMapping

用 `client.QueryMapping<T1, T2, TReturn>(queryable, func)` 把多表结果映射成目标对象：

```csharp
var query = SixnetQuerier.Create<User, Address>()
    .LeftJoin((u, a) => u.AddressId == a.Id);

List<UserAddressDto> results = await client.QueryMappingAsync<User, Address, UserAddressDto>(
    query,
    (user, address) => new UserAddressDto
    {
        UserId = user.Id,
        AccountName = user.AccountName,
        AddressName = address?.Name
    }).ConfigureAwait(false);
```

`QueryMapping` 支持最多 7 个源类型（`<T1, ..., T7, TReturn>`）。

也可直接在查询对象上链式映射（`ISixnetQueryable` 非泛型 `ToList<T1, T2, TReturn>(func)`）：

```csharp
List<UserAddressDto> results = await query.ToListAsync<User, Address, UserAddressDto>(
    (user, address) => new UserAddressDto
    {
        UserId = user.Id,
        AccountName = user.AccountName,
        AddressName = address?.Name
    }).ConfigureAwait(false);
```

## 3. 更多表关联

`SixnetQuerier.Create<T1, T2, T3, ...>()` 支持到 `T7`：

```csharp
var query = SixnetQuerier.Create<User, UserRole, Role>()
    .InnerJoin((u, ur) => u.Id == ur.UserId)
    .InnerJoin((u, ur, r) => ur.RoleId == r.Id)
    .Where((u, ur, r) => r.Status == RoleStatus.Enable);

List<UserRoleDto> results = await client.QueryMappingAsync<User, UserRole, Role, UserRoleDto>(
    query, (user, userRole, role) => new UserRoleDto
    {
        UserId = user.Id,
        RoleId = role.Id,
        RoleName = role.Name
    }).ConfigureAwait(false);
```

> 联表查询用到的实体关联字段（如 `AddressId`、`UserId`、`RoleId`）可在实体上用 `[SixnetEntityRelationField]` 声明，便于框架识别关联关系。
