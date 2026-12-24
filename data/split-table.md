分表

分表（Split Table）用于将一张逻辑表按规则拆分为多张物理表。涉及的命名空间：`Sixnet.Development.Entity`、`Sixnet.Development.Data.Database`、`Sixnet.Development.Data`、`Sixnet.Development.Queryable`。

## 1. 配置分表实体类

在实体上通过 `[SixnetEntity]` 特性声明分表类型：

```csharp
// 按月份分表（系统默认日期分表机制）
[SixnetEntity(TableName = "Sys_Log", SplitTableType = SixnetSplitTableType.Month)]
public class SysLog : SixnetIdEntity<long, SysLog>
{
    [SixnetEntityField(Description = "内容", DbLength = 500)]
    public string Content { get; set; }
    
    // 分表值字段：用于确定写入哪张分表
    [SixnetEntityField(Description = "分表值", DbRole = SixnetFieldRole.SplitValue, DbFeature = SixnetFieldDbFeature.NotNull)]
    public DateTimeOffset SplitValue { get; set; }
}

// 自定义分表
[SixnetEntity(TableName = "Sys_Data", SplitTableType = SixnetSplitTableType.Custom,
    SplitTableProviderName = "MySplitProvider")]
public class SysData : SixnetIdEntity<long, SysData>
{
    // 分表值字段：用于确定写入哪张分表
    [SixnetEntityField(Description = "分表值", DbRole = SixnetFieldRole.SplitValue, DbFeature = SixnetFieldDbFeature.NotNull)]
    public string SplitValue { get; set; }

    [SixnetEntityField(Description = "名称", DbLength = 100)]
    public string Name { get; set; }
}
```

`SixnetSplitTableType` 枚举：

| 枚举 | 值 | 说明 |
|------|-----|------|
| `None` | 0 | 不分表 |
| `Year` | 1 | 按年 |
| `Season` | 2 | 按季度 |
| `Month` | 3 | 按月 |
| `Week` | 4 | 按周 |
| `Day` | 5 | 按天 |
| `Custom` | 10000 | 自定义分表（配合 `SplitTableProviderName`） |

`[SixnetEntity]` 分表相关属性：

| 属性 | 说明 |
|------|------|
| `SplitTableType` | 分表类型 |
| `SplitTableProviderName` | 自定义分表 provider 名（`Custom` 时使用） |
| `AutoExpansionSplitNum` | 自动扩展分表数量 |

**分表值字段 `SixnetFieldRole.SplitValue`**：用 `DbRole = SixnetFieldRole.SplitValue` 标记「分表值字段」。对 `Custom` 分表实体，新增/修改/删除时框架会读取该字段的值作为分表值，从而确定写入哪张分表；该字段默认不可更新（属于默认不可更新角色字段）。

## 2. 系统默认分表机制

当 `SplitTableType` 为 `Year` / `Season` / `Month` / `Week` / `Day` 时，框架使用内置的日期分表 provider `SixnetDefaultDateSplitTableProvider`。

表名规则为 `RootTableName_yyyyMMdd`（按分表日期），分表日期取对应类型的起始日：

| 类型 | 分表日期 | 示例（RootTableName=`Sys_Log`，2026-01-15） |
|------|----------|---------------------------------------------|
| `Day` | 当天 | `Sys_Log_20260115` |
| `Week` | 当周周一 | `Sys_Log_20260112` |
| `Month` | 当月 1 日 | `Sys_Log_20260101` |
| `Season` | 当季首月 1 日 | `Sys_Log_20260101` |
| `Year` | 当年 1 月 1 日 | `Sys_Log_20260101` |

> `AutoExpansionSplitNum` 大于 0 时，会额外生成后续若干个分表（如按月自动扩展下几个月）。

分表 provider 的解析顺序：先按 `SplitTableProviderName` 查注册的自定义 provider，未命中再按 `SplitTableType` 取默认 provider（`Year/Season/Month/Week/Day` → 日期 provider）；两者都没有则抛出异常。

## 3. 自定义分表

实现 `ISixnetSplitTableProvider`，或继承 `SixnetBaseSplitTableProvider` 并重写抽象方法 `FigureOutTableNames`：

```csharp
public class MySplitTableProvider : SixnetBaseSplitTableProvider
{
    protected override List<SixnetDatabaseObjectName> FigureOutTableNames(
        SixnetResolveSplitTableNameParameter parameter)
    {
        var tableNames = new List<SixnetDatabaseObjectName>();
        foreach (var splitValue in parameter.SplitBehavior.SplitValues)
        {
            tableNames.Add(SixnetDatabaseObjectName.Create(
                $"{parameter.RootTableName.Name}_{splitValue}",
                SixnetDatabaseObjectType.Table,
                parameter.RootTableName.SchemaName));
        }
        return tableNames;
    }
}
```

注册 provider：

```csharp
options.ConfigureData(dataOptions =>
{
    dataOptions.AddSplitTableProvider("MySplitProvider", new MySplitTableProvider());
});
```

`ISixnetSplitTableProvider` 方法：

| 方法 | 说明 |
|------|------|
| `ResolveTableNames(SixnetResolveSplitTableNameParameter)` | 解析分表表名 |
| `GetTableNames(SixnetGetSplitTableNameParameter)` | 获取分表表名（含范围/过滤处理） |
| `FilterAllTableNames(SixnetFilterAllSplitTableNameParameter)` | 从所有表名中筛选分表 |
| `ChangeRootTableNames(...)` | 根表名变更时同步调整分表名 |

## 4. 数据操作中使用分表

### 4.1 查询

查询对象用 `SplitTable` 指定分表：

```csharp
// 单个分表值
var query = SixnetQuerier.Create<SysLog>()
    .SplitTable(DateTime.Now);

// 范围分表
var query2 = SixnetQuerier.Create<SysLog>()
    .SplitTable(startDate, endDate);

// 多个分表值
var query3 = SixnetQuerier.Create<SysLog>()
    .SplitTable(new List<DateTime> { d1, d2 }, SixnetSplitTableNameSelectionPattern.Precision);

// 自定义表名过滤
var query4 = SixnetQuerier.Create<SysLog>()
    .SplitTable((allTables, resolvedTables) => resolvedTables);
```

### 4.2 新增 / 修改 / 删除

- 新增数据时，会自动根据标记为`SixnetFieldRole.SplitValue`字段的值自动确定将数据保存到那个数据表。
- 修改和删除时，通过配置`SixnetDataOperationOptions.SplitTableBehavior` 来指定要操作的分表，也可以通过`ISixnetQueryable`查询对象设置分表信息执行链式修改和删除操作。
