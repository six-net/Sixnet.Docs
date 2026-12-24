# 日志

日志记录由 `Sixnet.Logging` 提供，`SixnetLogger` 是对 `ILoggerFactory` / `ILogger` 的封装，因此也可直接按 .NET 方式使用日志系统。涉及的命名空间：`Sixnet.Logging`。

## 1. 日志配置

### 代码配置

```csharp
using Sixnet.Logging;

options.ConfigureLogging(logOptions =>
{
    logOptions.Http = new SixnetHttpLogOptions
    {
        RecordRequestBody = true,
        RecordResponseBody = true,
        IgnorePaths = new List<string> { "swagger" }
    };
});
```

`SixnetLoggingOptions` 配置项（HTTP 请求日志 `Http`）：

| 配置项 | 说明 |
|--------|------|
| `Http.RecordHeader` | 是否记录请求头 |
| `Http.RecordRequestBody` | 是否记录请求体 |
| `Http.RecordResponseBody` | 是否记录响应体 |
| `Http.RecordBodyContentTypes` | 允许记录体的 Content-Type |
| `Http.RequestBodyLimitSize` / `ResponseBodyLimitSize` | 请求/响应体大小上限 |
| `Http.IgnorePaths` / `IgnoreMethods` | 忽略的路径/方法 |
| `Http.LogLevel` | 日志级别 |
| `Http.Encoding` | 编码 |

### 配置文件

在 `appsettings.json` 的 `Sixnet:Logging` 节配置：

```json
{
  "Sixnet": {
    "Logging": {
      "Http": {
        "RecordRequestBody": true,
        "RecordResponseBody": true,
        "IgnorePaths": [ "swagger" ]
      }
    }
  }
}
```

## 2. 记录日志

`SixnetLogger` 提供各级别日志方法，均带 `If` 条件重载：

| 级别 | 方法 |
|------|------|
| 跟踪 | `LogTrace` / `LogTraceIf` |
| 调试 | `LogDebug` / `LogDebugIf` |
| 信息 | `LogInformation` / `LogInformationIf` |
| 警告 | `LogWarning` / `LogWarningIf` |
| 错误 | `LogError` / `LogErrorIf` |
| 严重 | `LogCritical` / `LogCriticalIf` |
| 通用 | `LogIf(bool condition, LogLevel, ...)` |

每个级别支持以下重载形式：

| 重载 | 说明 |
|------|------|
| `(string message, params object[] args)` | 消息 + 参数 |
| `(EventId, string message, params object[] args)` | 带事件 Id |
| `(Exception, string message, params object[] args)` | 带异常 |
| `(EventId, Exception, string message, params object[] args)` | 事件 Id + 异常 |
| `(string loggerCategoryName, ...)` | 指定分类名 |
| `(Type loggerCategoryType, ...)` | 指定分类类型 |

```csharp
using Sixnet.Logging;

SixnetLogger.LogInformation("用户 {UserId} 登录成功", userId);
SixnetLogger.LogError(ex, "处理请求失败");
SixnetLogger.LogIf(amount < 0, LogLevel.Warning, "金额为负数: {Amount}", amount);
```

> `SixnetLogger` 内部封装 `ILoggerFactory` / `ILogger`，因此也可以直接注入/使用 `ILogger<T>` 按 .NET 方式记录日志，效果一致。

## 3. 集成 Serilog

在 `ConfigureService` 中把 Serilog 挂接到日志构建器：

```csharp
using Serilog;
using Sixnet.DependencyInjection;

options.ConfigureService(svc =>
{
    svc.AddLogging(logBuilder =>
    {
        var serilog = new LoggerConfiguration()
            .ReadFrom.Configuration(SixnetContainer.GetInstance<IConfiguration>())
            .CreateLogger();
        logBuilder.AddSerilog(serilog);
    });
});
```

配合 `appsettings.json` 的 `Serilog` 节：

```json
{
  "Serilog": {
    "WriteTo": [
      {
        "Name": "File",
        "Args": {
          "path": "logs/log.txt",
          "rollingInterval": "Day"
        }
      }
    ]
  }
}
```
