# 数据拦截

数据拦截用于在数据命令（Insert / Update）执行前，自动对字段值进行修改/填充（例如创建时间、更新用户、版本号等）。涉及的命名空间：`Sixnet.Development.Data.Intercept`、`Sixnet.Development.Entity`。

拦截在 Insert / Update 数据命令开始时触发（由 `SixnetInterceptParameterDataCommandStartingHandler` 调用 `SixnetDataInterceptor.InterceptData`）。

## 1. 内置默认数据拦截

框架内置默认拦截，会按字段角色自动填充/修改以下字段：

| 字段角色（`SixnetFieldRole`） | 说明 | Insert | Update |
|------|------|--------|--------|
| `CreateDate` | 创建时间 | 自动填充 | — |
| `CreateUserId` | 创建用户 Id | 从当前用户填充 | — |
| `CreateUserName` | 创建用户名 | 从当前用户填充 | — |
| `CreateUserDisplayName` | 创建用户显示名 | 从当前用户填充 | — |
| `UpdateDate` | 更新时间 | 自动填充 | 自动填充 |
| `UpdateUserId` | 更新用户 Id | 从当前用户填充 | 从当前用户填充 |
| `UpdateUserName` | 更新用户名 | 从当前用户填充 | 从当前用户填充 |
| `UpdateUserDisplayName` | 更新用户显示名 | 从当前用户填充 | 从当前用户填充 |
| `Revision` | 版本号 | 初始化为 1（或时间） | 自增 |
| `Isolation` | 数据隔离 | 从当前会话隔离信息填充 | — |

> 上述时间/用户/隔离值取自当前会话上下文 `SixnetSessionContext.Current`；字段值是否被覆盖还受数据操作选项（`NotOverwrite`、字段不可更新）等约束。

### 1.1 移除默认拦截

通过 `SixnetDataInterceptor.RemoveDefaultDataInterceptor` 移除指定字段角色的默认拦截：

```csharp
using Sixnet.Development.Data.Intercept;
using Sixnet.Development.Entity;

// 不再自动填充/修改 UpdateUserName、UpdateUserDisplayName
SixnetDataInterceptor.RemoveDefaultDataInterceptor(
    SixnetFieldRole.UpdateUserName,
    SixnetFieldRole.UpdateUserDisplayName);
```

### 1.2 清空默认拦截

通过 `SixnetDataInterceptor.ClearDefaultDataInterceptor` 清空所有默认拦截：

```csharp
SixnetDataInterceptor.ClearDefaultDataInterceptor();
```

## 2. 自定义数据拦截

通过 `SixnetDataInterceptor.ConfigDataInterceptor` 注册自定义拦截器（可多次注册，累加执行），在 `SixnetInterceptDataContext` 中对字段值进行修改：

```csharp
using Sixnet.Development.Data.Intercept;

SixnetDataInterceptor.ConfigDataInterceptor(context =>
{
    var entityType = context.GetEntityType();
    var operationType = context.GetDataOperationType();   // Insert / Update

    if (entityType == typeof(User) && operationType == SixnetDataOperationType.Insert)
    {
        // 读取/设置字段新值
        if (!context.HasNewValue(nameof(User.Remark)))
        {
            context.SetNewValue(nameof(User.Remark), "自定义拦截填充");
        }
    }
});
```

`SixnetInterceptDataContext` 方法：

| 方法 | 说明 |
|------|------|
| `GetEntityType()` | 获取实体类型 |
| `GetDataOperationType()` | 获取操作类型（Insert/Update） |
| `HasNewValue(fieldName)` / `HasOldValue(fieldName)` | 是否已有新值/旧值 |
| `GetNewValue(fieldName)` / `GetOldValue(fieldName)` | 获取新值/旧值 |
| `SetNewValue(fieldName, value)` | 设置字段新值 |
