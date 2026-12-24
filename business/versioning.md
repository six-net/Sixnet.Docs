# 版本化数据

版本化数据表在每次修改时保留历史版本，支持回溯查询。涉及的命名空间：`Sixnet.Development.Entity`、`Sixnet.Development.Domain.Service`、`Sixnet.Development.Queryable`。

## 1. 配置版本化实体

实体声明 `Style = SixnetEntityStyle.Versioning`（同表版本）或 `SixnetEntityStyle.SeparateVersioning`（分离版本表），并继承版本化实体基类：

```csharp
[SixnetEntity(TableName = "Sys_User", Style = SixnetEntityStyle.SeparateVersioning)]
public class User : SixnetVersioningArchiveableAutoIdCreateUpdateDateEntity<long, User>
{
    [SixnetEntityField(Description = "账户名", DbLength = 50)]
    public string AccountName { get; set; }
}
```

`SixnetEntityStyle`：

| 枚举 | 值 | 说明 |
|------|-----|------|
| `Versioning` | 4 | 版本化（同表，旧版本标记历史） |
| `SeparateVersioning` | 8 | 分离版本化（主表 + 版本表） |

版本化实体基类（如 `SixnetVersioningArchiveableAutoIdCreateUpdateDateEntity`）自动带 `Version`（`SixnetFieldRole.Version`）、`IsHistorical`（`SixnetFieldRole.HistoryTag`）字段。

## 2. 维护版本

推荐版本化对象业务服务都继承服务基类 `SixnetBaseCommandService<>` 调用基类提供的`Save`，`Update`, `Delete`等方法会自动维护版本号与历史数据，业务层无需手动处理：

- **新增**：`Version` 置为 `1`，`IsHistorical` 为 `false`。
- **修改**：`Version` 自增，新版本 `IsHistorical` 为 `false`，旧版本标记为历史（`Versioning` 同表标记 / `SeparateVersioning` 写入版本表）。

```csharp
// 使用命令服务保存/更新，框架自动处理版本
await userCommandService.SaveAsync(newUser).ConfigureAwait(false);
await userCommandService.SaveAsync(updatedUser).ConfigureAwait(false);
```

## 3. 数据查询

### 查询当前版本

默认只查询当前版本（`IsHistorical = false`）：

```csharp
var current = await userQueryService.GetAsync(userId).ConfigureAwait(false);
```

### 查询历史版本

用 `IncludeHistorical()` 包含历史版本，或按版本号查询：

```csharp
// 包含全部历史版本
var allVersions = await repository.AsQueryable()
    .Where(u => u.Id == userId)
    .IncludeHistorical()
    .ToListAsync().ConfigureAwait(false);

// 查询指定版本
var versioned = await userQueryService.GetAsync(userId, version: 2).ConfigureAwait(false);
```

`ISixnetQueryService<T>` 的 `Get<TId>(TId id, long? version, bool includeArchived)` 支持按版本号取指定版本。
