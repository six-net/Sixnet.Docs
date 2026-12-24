# 实体类配置

实体类通过继承基类 + 标注特性来声明数据库映射。涉及的命名空间：`Sixnet.Development.Entity`。

## 1. 实体基类

框架提供丰富的实体基类族，覆盖「Id / 自增 / 租户 / 归档 / 版本」等常见组合：

| 基类 | 说明 |
|------|------|
| `SixnetBaseEntity<T>` | 实体基类 |
| `SixnetIdEntity<TId, T>` | 带主键 Id的实体基类 |
| `SixnetAutoIdEntity<TId, T>` | 带自增主键Id实体基类 |
| `SixnetTenantIdEntity<TId, T>` | 带租户隔离和Id的实体基类 |
| `SixnetArchiveableIdEntity<TId, T>` | 带归档字段和Id的实体基类 （删除时自动归档，不会物理删除） |
| `SixnetVersioningArchiveableIdCreateUpdateDateEntity<TId, T>` | 带版本 + 归档 + 创建/更新时间的实体基类 |

以 `User` 实体为例：

```csharp
[SixnetEntity(TableName = "Sys_User", Module = "Sys", Description = "用户",
    Style = SixnetEntityStyle.SeparateVersioning)]
public class User : SixnetVersioningArchiveableAutoIdCreateUpdateDateEntity<long, User>
{
    [SixnetEntityField(Description = "账户名", DbFeature = SixnetFieldDbFeature.NotNull,
        DbLength = 50, Behavior = SixnetFieldBehavior.NotUpdate,
        Validators = [SixnetValidatorType.Required])]
    public string AccountName { get; set; }

    [SixnetEntityField(Description = "姓名", DbFeature = SixnetFieldDbFeature.NotNull, DbLength = 200)]
    public string PersonName { get; set; }
}
```

## 2. `[SixnetEntity]` 类特性

标注在实体类上：

| 属性 | 说明 |
|------|------|
| `TableName` | 表名 |
| `Module` | 所属模块 |
| `Schema` | 数据库 Schema |
| `Description` | 描述 |
| `Style` | 实体风格：`Physical`（普通）/ `Versioning`（版本）/ `SeparateVersioning`（分离版本表） |
| `SplitTableType` | 分表类型 |
| `SplitTableProviderName` | 分表 provider 名 |
| `PrimaryKeyStartValue` | 主键起始值 |

## 3. `[SixnetEntityField]` 字段特性

标注在属性上：

| 属性 | 说明 |
|------|------|
| `DbFieldName` | 数据库字段名（不填则默认属性名） |
| `Description` | 描述 |
| `DbRole` | 字段角色（`PrimaryKey` / `GeneratedId` / `Increment` / `Archive` / `Version` / `Isolation` / `HistoryTag` / `DefaultId`） |
| `DbFeature` | 数据库特性（如 `NotNull`） |
| `DbLength` / `DbPrecision` | 长度 / 精度 |
| `DbType` | 数据库类型 |
| `DbDefaultValue` | 默认值 |
| `Behavior` | 行为（如 `NotUpdate` 禁止更新） |
| `Validators` | 校验器（如 `SixnetValidatorType.Required`） |

其它常用特性：

- `[SixnetNotEntityField]`：标记非实体字段（不参与映射）。
- `[SixnetEntityIndex]`：声明索引。
- `[SixnetEntityRelationField]`：声明关联字段。

## 4. 实体运行时行为

`SixnetBaseEntity<T>` 提供以下可直接使用/重写的成员：

| 成员 | 说明 |
|------|------|
| `OnAdding` / `OnAddingAsync` | 新增前钩子（自动生成 Id等） |
| `SaveValidation` / `DeleteValidation` | 保存/删除校验（可重写） |
| `UpdateFrom(newData)` | 根据新对象生成差异的 `SixnetFieldsAssignment` |
| `GetValue` / `SetValue` / `GetAllValues` | 按属性名读写值 |
| `Clone` | 深拷贝 |

> 新增时，若主键标记了 `GeneratedId` 或 `Increment`，框架会自动生成 Id；主键为空时 `InitIdentityValue()` 会兜底初始化。
