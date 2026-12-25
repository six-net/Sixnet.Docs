# 快速上手

本文演示如何创建项目并使用 Sixnet 初始化应用。演示三类宿主：Web API、桌面（WinForms）和控制台，它们的初始化方式略有不同。可以通过[示例应用](samples.md)来快速了解框架的使用

## 1. 准备工作

- 安装 .NET SDK（框架目标框架为 `net8.0` 及以上）。
- 桌面（WinForms）应用需要 `net8.0-windows`，并安装 Windows 桌面工作负载。

引入核心包：

```bash
dotnet add package Sixnet
```

按宿主和数据库需求补充包：

| 包 | 说明 |
|----|----|
| `Sixnet` | 框架核心基础库 |
| `Sixnet.Web` | ASP.NET Core 应用配置和扩展（Web 宿主使用） |
| `Sixnet.Database.SqlServer` | 提供对 SQL Server 数据库的访问 |
| `Sixnet.Database.MySQL` | 提供对 MySQL 数据库的访问（基于 MySql.Data） |
| `Sixnet.Database.MySqlConnector` | 提供对 MySQL 数据库的访问（基于 MySqlConnector） |
| `Sixnet.Database.Oracle` | 提供对 Oracle 数据库的访问 |
| `Sixnet.Database.PostgreSQL` | 提供对 PostgreSQL 数据库的访问 |
| `Sixnet.Database.SQLite` | 提供对 SQLite 数据库的访问 |
| `Sixnet.Database.DaMeng` | 提供对达梦数据库的访问 |
| `Sixnet.Database.Kingbase` | 提供对人大金仓数据库的访问 |

> 注意：仅添加数据库包的项目引用**不会**在运行时启用该数据库 provider，必须在 `ConfigureData` 中显式注册（见下文各示例）。

## 2. 初始化入口总览

三种宿主对应不同的初始化入口：

| 宿主 | 入口 API | 配置对象 |
|------|----------|----------|
| Web API | `SixnetWeb.Run` / `SixnetWeb.RunAsync` | `SixnetWebOptions` |
| 桌面（WinForms） | `SixnetApp.Run` / `SixnetApp.RunAsync` | `SixnetOptions` |
| 控制台 | `SixnetApp.Run` / `SixnetApp.RunAsync` | `SixnetOptions` |

- `SixnetApp` 提供同步 `Run` 与异步 `RunAsync` 两种重载，各支持两种配置形式：传入 `Action<SixnetOptions>` 回调，或直接传入 `SixnetOptions` 对象。
- `SixnetWebOptions` 继承 `SixnetOptions`，在通用配置之上额外提供 Web 相关配置，默认启用 JWT 认证、授权、API 版本、Swagger、全局路由前缀 `api`、kebab-case 路由等。

## 3. Web API 应用

项目类型使用 `Microsoft.NET.Sdk.Web`，目标框架 `net8.0`。最小 `csproj` 示例：

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Sixnet" />
    <PackageReference Include="Sixnet.Web" />
    <PackageReference Include="Sixnet.Database.SqlServer" />
  </ItemGroup>

</Project>
```

初始化入口使用 `SixnetWeb.Run`，示例：

```csharp
using Serilog;
using Sixnet.Database.SqlServer;
using Sixnet.DependencyInjection;
using Sixnet.Development.Data;
using Sixnet.Diagnostics;
using Sixnet.Localization;
using Sixnet.Web;

SixnetWeb.Run(args, appOptions =>
{
    // 依赖服务配置
    appOptions.ConfigureService(svc =>
    {
        // 接入 Serilog 日志
        svc.AddLogging(logBuilder =>
        {
            var serilog = new LoggerConfiguration()
                .ReadFrom.Configuration(SixnetContainer.GetInstance<IConfiguration>())
                .CreateLogger();
            logBuilder.AddSerilog(serilog);
        });
    });

    // 数据库配置：注册数据库 provider
    appOptions.ConfigureData(dataOptions =>
    {
        dataOptions.AddDatabaseProvider(SixnetDatabaseType.SQLServer, new SixnetSqlServerProvider());
    });

    // Swagger OperationId 不删除 tag 前缀
    appOptions.RemoveTagFromSwaggerOperationId = false;
});
```

`SixnetWebOptions` 常用开关（默认值多为 `true`）：

| 属性 | 说明 |
|------|------|
| `UseSwagger` | 是否启用 Swagger（默认 `true`） |
| `UseAuthorization` | 是否启用授权（默认 `true`） |
| `UseApiVersioning` | 是否启用 API 版本（默认 `true`） |
| `UseGlobalRoutePrefix` | 是否使用全局路由前缀（默认 `true`） |
| `ApiRoutePrefix` | API 路由前缀，默认 `api` |
| `RemoveTagFromSwaggerOperationId` | 是否从 Swagger OperationId 删除 tag 前缀 |
| `LowercaseUrls` / `KebabCaseUrls` | URL 是否小写 / kebab-case |

## 4. 桌面（WinForms）应用

项目类型使用 `Microsoft.NET.Sdk`，目标框架 `net8.0-windows`，并启用 Windows Forms。最小 `csproj` 示例：

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net8.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Sixnet" />
  </ItemGroup>

</Project>
```

初始化入口使用 `SixnetApp.Run`，示例：

```csharp
using Sixnet;
using Sixnet.Database.SQLite;
using Sixnet.Database.SqlServer;
using Sixnet.Development.Data;

namespace MyApp
{
    internal static class Program
    {
        [STAThread]
        static void Main()
        {
            SixnetApp.Run(args =>
            {
                // 主流程：框架初始化完成后执行 UI 启动
                ApplicationConfiguration.Initialize();
                Application.Run(new MainForm());
            }, options =>
            {
                // 跟踪框架日志
                options.TraceFrameworkLog = true;

                // 依赖服务配置
                options.ConfigureService(svc =>
                {
                    // 可在此注册额外的控制器、服务等
                });

                // 数据库配置
                options.ConfigureData(dataOptions =>
                {
                });
            });
        }
    }
}
```

## 5. 控制台应用

项目类型使用 `Microsoft.NET.Sdk`，目标框架 `net8.0`。最小 `csproj` 示例：

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Sixnet" />
  </ItemGroup>

</Project>
```

初始化入口使用 `SixnetApp.RunAsync`，示例：

```csharp
using Sixnet;

await SixnetApp.RunAsync(args =>
{
    // 框架初始化完成后，在这里编写业务逻辑
    Console.WriteLine("Hello, Sixnet!");
}, options =>
{
    // 在此进行框架配置
});
```

## 6. 常用配置速览

`SixnetOptions` 提供一组 `ConfigureXxx(...)` 回调用于定制框架能力，常用项如下：

| 方法 | 说明 |
|------|------|
| `ConfigureService(Action<IServiceCollection>)` | 注册应用服务 |
| `ConfigureData(Action<SixnetDataOptions>)` | 配置数据库（注册 provider、超时等） |
| `ConfigureRSA(Action<SixnetRsaOptions>)` | 配置 RSA 密钥 |
| `ConfigureLocalization(Action<SixnetLocalizationOptions>)` | 配置本地化 |
| `ConfigureLogging(Action<SixnetLoggingOptions>)` | 配置日志 |
| `ConfigureApp(Action<SixnetApplicationOptions>)` | 配置应用 |
| `ConfigureCache(Action<SixnetCacheOptions>)` | 配置缓存 |
| `ConfigureAuthentication` / `ConfigureAuthorization` | 配置认证 / 授权 |
| `ConfigureApplicationStarted` / `ConfigureApplicationStopping` / `ConfigureApplicationStopped` | 应用生命周期回调 |

常用开关属性：

| 属性 | 说明 |
|------|------|
| `TraceFrameworkLog` | 是否跟踪框架日志 |
| `NotAutoInitEntityId` | 是否关闭自动初始化实体 Id |
| `NotAutoExecuteInitializable` | 是否关闭自动执行 `ISixnetInitializable.Init()` |
| `NotAutoInitEntityValidation` | 是否关闭自动初始化实体校验 |

补充说明：

- 框架选项从 `appsettings.json` 的 `Sixnet` 根节绑定。
- 框架按命名约定自动注册服务：名称以 `Service`、`Business`、`Repository` 等结尾的具体类型会自动注册，默认生命周期为 Singleton，通常无需手动 `AddScoped` / `AddTransient`。

## 7. 常用操作

| 操作 | 说明 |
|------|------|
| `SixnetContainer.GetInstance` | 获取注册的依赖服务实例 |
| `SixnetContainer.GetRepository` | 获取默认仓储对象实例 |
| `SixnetContainer.GetOptions` | 获取选项配置 |