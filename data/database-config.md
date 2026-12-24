# 数据库配置

数据库配置在宿主启动时通过 `SixnetOptions.ConfigureData(...)` 完成，主要做两件事：**注册数据库 provider** 与 **配置连接服务器**。

涉及的命名空间：`Sixnet.Development.Data`、`Sixnet.Development.Data.Database`。

## 1. 注册数据库

provider 将 `SixnetDatabaseType` 映射到具体的 `ISixnetDatabaseProvider` 实现。**仅添加数据库 provider 项目引用不会启用它**，必须在此显式注册，否则运行时会抛出未提供数据提供程序异常。

```csharp
// 以 Web 宿主为例
SixnetWeb.Run(args, appOptions =>
{
    appOptions.ConfigureData(dataOptions =>
    {
        dataOptions.AddDatabaseProvider(
            SixnetDatabaseType.SQLServer, new SixnetSqlServerProvider());
    });
});
```

常用 provider 与包对应关系见 [项目配置](../configure-options.md)。`SixnetDatabaseType` 取值：`SQLServer`、`MySQL`、`Oracle`、`SQLite`、`PostgreSQL`、`DaMeng`、`Kingbase`。

> 可同时注册多个 provider：
>
> ```csharp
> options.ConfigureData(dataOptions =>
> {
>     dataOptions.AddDatabaseProvider(SixnetDatabaseType.SQLite, new SixnetSqliteProvider());
>     dataOptions.AddDatabaseProvider(SixnetDatabaseType.SQLServer, new SixnetSqlServerProvider());
> });
> ```

## 2. 配置连接服务器

连接服务器通过 `SixnetDataOptions.Servers` 配置，元素类型 `SixnetDatabaseServer`：

| 字段 | 类型 | 说明 |
|------|------|------|
| `Name` | `string` | 服务器名（多服务器时用于区分） |
| `Role` | `SixnetDatabaseServerRole` | `Default`（默认）/ `ReadOnly` |
| `ConnectionString` | `string` | 连接字符串 |
| `DatabaseType` | `SixnetDatabaseType` | 数据库类型 |
| `Encrypt` | `bool` | 连接串是否已加密 |

两种配置方式：**代码** 或 **配置文件（`appsettings.json` 的 `Sixnet:Data`）**，代码会覆盖配置文件中的同名值。

代码方式：

```csharp
appOptions.ConfigureData(dataOptions =>
{
    dataOptions.AddDatabaseProvider(
        SixnetDatabaseType.SQLServer, new SixnetSqlServerProvider());

    dataOptions.Servers = new List<SixnetDatabaseServer>
    {
        new SixnetDatabaseServer
        {
            Name = "main",
            Role = SixnetDatabaseServerRole.Default,
            DatabaseType = SixnetDatabaseType.SQLServer,
            ConnectionString = "<你的连接字符串>"
        }
    };
});
```

配置文件方式（`appsettings.json`）：

```json
{
  "Sixnet": {
    "Data": {
      "Servers": [
        {
          "Name": "main",
          "Role": "Default",
          "DatabaseType": "SQLServer",
          "ConnectionString": "<你的连接字符串>"
        }
      ]
    }
  }
}
```

## 3. 常用配置项

在 `ConfigureData` 中可配置的其它常用项（详见 [项目配置](../configure-options.md)）：

| 配置项 | 说明 |
|--------|------|
| `DefaultCommandTimeout` | 默认命令超时（秒） |
| `DefaultPagingSize` | 默认分页大小（默认 20） |
| `DisableLogicalDelete` | 禁用逻辑删除（`true` 时物理删除） |
| `DatabaseServerMatchPattern` | 服务器匹配模式（`Default` / `All`） |
| `DatabaseWordAndNamePattern` | 数据库对象命名模式（大小写/分隔符等） |

```csharp
appOptions.ConfigureData(dataOptions =>
{
    dataOptions.AddDatabaseProvider(SixnetDatabaseType.SQLServer, new SixnetSqlServerProvider());
    dataOptions.DefaultCommandTimeout = 86400;
    dataOptions.DefaultPagingSize = 50;
});
```
