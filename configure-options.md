# 配置选项

Sixnet 的配置分两层：

- **`SixnetOptions`**：通用配置基类，包含应用常用配置项，以及一组 `ConfigureXxx(...)` 回调用于定制框架各能力（数据、缓存、认证、日志等）。
- **`SixnetWebOptions`**：继承 `SixnetOptions`，在通用配置之上扩展 Web 应用相关配置（JWT、Swagger、路由、CORS、SPA 等）。

## 1. 配置方式总览

配置项有两种配置途径：

| 途径 | 用法 | 适用对象 |
|------|------|----------|
| 代码配置 | 直接给 `options.Xxx` 赋值，或调用 `options.ConfigureXxx(...)` | `SixnetOptions` / `SixnetWebOptions` 自身属性、以及所有 `ConfigureXxx` 子配置 |
| 配置文件配置 | 在 `appsettings.json` 的 `Sixnet` 根节下写子节 | 仅业务功能配置类（见第 3 节） |

关键规则：

- `SixnetOptions` / `SixnetWebOptions` **自身的属性只能通过代码配置**，不从配置文件绑定。
- 业务功能配置类（`SixnetDataOptions`、`SixnetJwtOptions` 等）**先**从 `appsettings.json` 的 `Sixnet:<节名>` 绑定，**再**应用代码里的 `ConfigureXxx` 回调。代码回调以 `PostConfigure` 方式注册，**后执行，因此代码配置会覆盖配置文件中的值**。
- 少数业务功能配置类（`SixnetApplicationOptions`、`SixnetLocalizationOptions`）以及 `ConfigureService`、`ConfigureHostBuilder`、生命周期回调只能通过代码配置，不走配置文件。

`appsettings.json` 中 `Sixnet` 根节骨架（节名与类属性名一致）：

```json
{
  "Sixnet": {
    "File": { },
    "Rsa": { },
    "Data": { },
    "Cache": { },
    "Email": { },
    "Sms": { },
    "Message": { },
    "MessageQueue": { },
    "Json": { },
    "Validation": { },
    "Authorization": { },
    "Authentication": { },
    "UnitOfWork": { },
    "Logging": { },
    "Entity": { },
    "Enum": { },
    "Lock": { }
  }
}
```

## 2. Sixnet通用配置

### 2.1 SixnetOptions自身配置项

以下属性只能通过代码赋值，不从配置文件绑定：

| 属性 | 类型 | 说明 |
|------|------|------|
| `Args` | `string[]` | 命令行参数 |
| `TraceFrameworkLog` | `bool` | 是否跟踪框架日志 |
| `NotAutoInitEntityId` | `bool` | 是否关闭自动初始化实体 Id |
| `NotAutoExecuteInitializable` | `bool` | 是否关闭自动执行 `ISixnetInitializable.Init()` |
| `NotAutoInitEntityValidation` | `bool` | 是否关闭自动初始化实体校验 |
| `Services` | `IServiceCollection` | 服务集合 |

### 2.2 ConfigureXxx 方法总览

| 方法 | 配置对象 | 配置文件节 | 说明 |
|------|----------|-----------|------|
| `ConfigureApp` | `SixnetApplicationOptions` | —（仅代码） | 应用配置（DI 容器、Mapper、默认服务注册等） |
| `ConfigureService` | `IServiceCollection` | —（仅代码） | 注册应用服务 |
| `ConfigureData` | `SixnetDataOptions` | `Sixnet:Data` | 数据库配置 |
| `ConfigureRSA` | `SixnetRsaOptions` | `Sixnet:Rsa` | RSA 密钥 |
| `ConfigureJwt` | `SixnetJwtOptions` | `Sixnet:Jwt` | 认证（JWT） |
| `ConfigureAuthorization` | `SixnetAuthorizationOptions` | `Sixnet:Authorization` | 授权 |
| `ConfigureLocalization` | `SixnetLocalizationOptions` | —（仅代码） | 本地化 |
| `ConfigureCache` | `SixnetCacheOptions` | `Sixnet:Cache` | 缓存 |
| `ConfigureLogging` | `SixnetLoggingOptions` | `Sixnet:Logging` | 日志（HTTP 请求日志） |
| `ConfigureFile` | `SixnetFileOptions` | `Sixnet:File` | 文件访问/上传 |
| `ConfigureJson` | `SixnetJsonSerializationOptions` | `Sixnet:Json` | JSON 序列化 |
| `ConfigureMessageQueue` | `SixnetMessageQueueOptions` | `Sixnet:MessageQueue` | 消息队列 |
| `ConfigureValidation` | `SixnetValidationOptions` | `Sixnet:Validation` | 校验 |
| `ConfigureUnitOfWork` | `SixnetUnitOfWorkOptions` | `Sixnet:UnitOfWork` | 工作单元（重试） |
| `ConfigureEntity` | `SixnetEntityOptions` | `Sixnet:Entity` | 实体 |
| `ConfigureEnum` | `SixnetEnumOptions` | `Sixnet:Enum` | 枚举输出 |
| `ConfigureLock` | `SixnetLockOptions` | `Sixnet:Lock` | 分布式锁 |
| `ConfigureEmail` | `SixnetEmailOptions` | `Sixnet:Email` | 邮件 |
| `ConfigureSms` | `SixnetSmsOptions` | `Sixnet:Sms` | 短信 |
| `ConfigureMessage` | `SixnetMessageOptions` | `Sixnet:Message` | 消息模板 |
| `ConfigureHostBuilder` | `IHostBuilder` | —（仅代码） | 定制主机构建器 |
| `ConfigureApplicationStarted` / `ConfigureApplicationStopping` / `ConfigureApplicationStopped` | `SixnetOptions` | —（仅代码） | 应用生命周期回调 |

> 说明：`ConfigureXxx` 方法均带一个 `bool toFirst = false` 参数，为 `true` 时把回调插入到已有回调之前执行。

### 2.3 选项读取方式

框架通过 `SixnetContainer.GetOptions<T>()` 读取子配置类，配合 `SetOptionsStyle<T>(SixnetOptionsStyle)` 可控制读取方式：

| 样式 | 枚举 | 说明 |
|------|------|------|
| Constant | `SixnetOptionsStyle.Constant` | 常量（默认），读取一次 |
| Snapshot | `SixnetOptionsStyle.Snapshot` | 快照，每次请求读取新快照 |
| Monitor | `SixnetOptionsStyle.Monitor` | 监视，实时响应配置变更 |

## 3. 业务功能配置

### 3.1 应用程序配置：SixnetApplicationOptions（仅代码）

通过 `ConfigureApp` 配置，不从配置文件绑定。

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `MapperBuilder` | `ISixnetMapperBuilder` | `ConventionMapperBuilder` | 对象映射构建器 |
| `DIContainer` | `ISixnetContainer` | `null` | 自定义依赖注入容器 |
| `FileMatchOptions` | `SixnetFileMatchOptions` | 新建实例 | 程序集文件匹配选项 |
| `RegisterDefaultService` | `bool` | `true` | 是否按命名约定注册默认服务 |
| `VirtualPath` | `string` | `null` | 虚拟路径 |

### 3.2 数据库配置：SixnetDataOptions（`Sixnet:Data`）

核心是 `Servers` 连接服务器列表与 `AddDatabaseProvider` 注册 provider。

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `Servers` | `List<SixnetDatabaseServer>` | `null` | 数据库服务器列表 |
| `DefaultCommandTimeout` | `int?` | `null` | 默认命令超时（秒） |
| `DefaultPagingSize` | `int` | `20` | 默认分页大小 |
| `DisableLogicalDelete` | `bool` | `false` | 禁用逻辑删除（为 `true` 时物理删除） |
| `DatabaseServerMatchPattern` | `SixnetDatabaseServerMatchPattern` | `Default` | 数据库服务器匹配模式（`Default`/`All`） |
| `DatabaseWordAndNamePattern` | `SixnetDatabaseWordAndNamePattern` | `Original` | 数据库对象命名模式 |
| `DatabaseWordAndNameSeparator` | `string` | `_` | 命名分隔符 |
| `AutoCreateSplitTable` | `bool` | `true` | 是否自动创建分表 |
| `IgnoreNonExistingSplitTable` | `bool` | `true` | 是否忽略不存在分表 |
| `InsertIncrementField` | `bool` | `false` | 是否允许插入自增字段 |
| `PagingTotalFieldName` / `PagingTotalSplitFieldName` | `string` | 内置值 | 分页总数字段名 |

`SixnetDatabaseServer` 字段：

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `Name` | `string` | 随机 GUID | 服务器名 |
| `Role` | `SixnetDatabaseServerRole` | `Default` | 角色（`Default`=0 / `ReadOnly`=2） |
| `ConnectionString` | `string` | `null` | 连接字符串 |
| `DatabaseType` | `SixnetDatabaseType` | `Others` | 数据库类型（`SQLServer`=110、`MySQL`=120、`Oracle`=130、`SQLite`=150、`PostgreSQL`=160、`DaMeng`=170、`Kingbase`=180） |
| `Encrypt` | `bool` | `false` | 连接串是否加密存储（解密后使用） |

配置文件示例：

```json
{
  "Sixnet": {
    "Data": {
      "DefaultCommandTimeout": 30,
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

> 注意：数据库 provider 实例（如 `SixnetSqlServerProvider`）无法用 JSON 配置，必须通过代码 `ConfigureData` 里的 `AddDatabaseProvider` 注册，否则运行时会抛 "provider not set"。

代码示例：

```csharp
options.ConfigureData(dataOptions =>
{
    dataOptions.AddDatabaseProvider(SixnetDatabaseType.SQLServer, new SixnetSqlServerProvider());
    dataOptions.DefaultCommandTimeout = 86400;
});
```

公开配置方法：

| 方法 | 说明 |
|------|------|
| `AddDatabaseProvider(SixnetDatabaseType, ISixnetDatabaseProvider)` | 注册数据库 provider |
| `ConfigureConnection(Func<SixnetDatabaseServer, IDbConnection>)` | 自定义数据库连接创建 |
| `ConfigureDataCommandServers(Func<SixnetDataCommand, List<SixnetDatabaseServer>>)` | 自定义命令服务器匹配 |
| `ConfigureDecryptDatabaseConnectionString(Expression<Func<SixnetDatabaseServer, string>>)` | 配置连接串解密方式 |
| `AddFieldFormatter(string, Func<SixnetFormatFieldContext, string>)` | 注册字段格式化器（委托） |
| `AddFieldFormatter(string, ISixnetFieldFormatter)` | 注册字段格式化器（接口） |
| `SubscribeCommandStartingEvent(params ISixnetDataCommandStartingEventHandler[])` | 订阅命令执行前事件 |
| `SubscribeCommandCallbackEvent(params ISixnetDataCommandCallbackEventHandler[])` | 订阅命令回调事件 |
| `ConfigureCustomFilter(Func<SixnetQueryableFilterContext, ISixnetQueryable>)` | 自定义查询过滤器 |
| `IgnoreRoleFilter(params SixnetFieldRole[])` | 忽略指定字段角色的过滤 |
| `AddFilter<TFilter>(ISixnetCondition)` / `AddFilter<TFilter>(Expression<Func<TFilter,bool>>)` | 添加实体数据过滤器 |
| `AddParameterHandler(SixnetDatabaseType, DbType, ISixnetDataCommandParameterHandler)` | 添加参数处理器 |
| `RemoveParameterHandler(SixnetDatabaseType, DbType)` | 移除参数处理器 |
| `SetBatchSetting(SixnetDatabaseType, SixnetDatabaseBatchSetting)` | 设置批量操作设置 |
| `SetDefaultIsolationLevel(SixnetDatabaseType, SixnetDataIsolationLevel)` | 设置默认隔离级别 |
| `ConfigureEntity(SixnetDatabaseType, Type, Action<SixnetEntitySetting>)` | 配置实体设置 |
| `AddSplitTableProvider(string, ISixnetSplitTableProvider)` | 注册分表 provider |
| `SetDatabaseDefaultSchema(SixnetDatabaseType, string)` | 设置默认 Schema |
| `ConfigureDatabaseSchema(Func<SixnetDataCommandExecutionContext, SixnetEntityConfiguration, string>)` | 自定义 Schema 解析 |

```csharp
options.ConfigureData(dataOptions =>
{
    dataOptions.AddDatabaseProvider(SixnetDatabaseType.SQLServer, new SixnetSqlServerProvider());

    // 注册字段格式化器
    dataOptions.AddFieldFormatter("SIXNET_FIELDCONVERSION_MYFUNC",
        context => $"MYFUNC({context.FieldName})");

    // 添加实体数据过滤器
    dataOptions.AddFilter<User>(u => u.Status == UserStatus.Running);

    // 设置默认隔离级别
    dataOptions.SetDefaultIsolationLevel(SixnetDatabaseType.SQLServer,
        SixnetDataIsolationLevel.ReadCommitted);

    // 设置默认 Schema
    dataOptions.SetDatabaseDefaultSchema(SixnetDatabaseType.SQLServer, "dbo");

    // 注册分表 provider
    dataOptions.AddSplitTableProvider("year", new YearSplitTableProvider());
});
```

### 3.3 RSA密钥配置：SixnetRsaOptions（`Sixnet:Rsa`）

| 配置项 | 类型 | 说明 |
|--------|------|------|
| `PublicKey` | `string` | RSA 公钥 |
| `PrivateKey` | `string` | RSA 私钥 |

```json
{
  "Sixnet": {
    "Rsa": {
      "PublicKey": "<你的公钥>",
      "PrivateKey": "<你的私钥>"
    }
  }
}
```

### 3.4 JWT认证配置：SixnetJwtOptions（`Sixnet:Jwt`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `ExpireSeconds` | `int` | `7200` | 令牌过期秒数 |
| `JwtValidIssuer` | `string` | `http://localhost:5000` | JWT 签发者 |
| `JwtValidAudience` | `string` | `api` | JWT 受众 |
| `JwtIssuerSigningKey` | `string` | 框架内置值 | JWT 签名密钥（生产环境务必覆盖） |
| `JwtClockSkewSeconds` | `int` | `-1` | JWT 时钟偏移秒数 |
| `JwtSecurityAlgorithms` | `string` | `null` | JWT 安全算法 |
| `Score` | `AuthenticationScore` | `Single` | 认证模式（单点/多点） |
| `IgnoreServerValidation` | `bool` | `false` | 是否忽略服务器校验 |

```json
{
  "Sixnet": {
    "Jwt": {
      "ExpireSeconds": 7200,
      "JwtValidIssuer": "<你的签发者>",
      "JwtValidAudience": "api",
      "JwtIssuerSigningKey": "<你的签名密钥>"
    }
  }
}
```

### 3.5 授权验证配置：SixnetAuthorizationOptions（`Sixnet:Authorization`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `Servers` | `List<string>` | `null` | 远程授权服务器 |
| `ServerSelectMode` | `SixnetSelectionMatchPattern` | `EquiprobableRandom` | 服务器选择模式 |
| `Remote` | `bool` | `false` | 是否启用远程授权校验 |
| `IgnoreAuthentication` | `bool` | `false` | 是否忽略认证 |
| `IgnoreDefaultAuthorize` | `bool` | `false` | 是否忽略默认授权 |
| `ValidationAdmin` | `bool` | `false` | 是否校验管理员 |
| `Authorize` / `AuthorizeAsync` | 委托 | 默认权限校验 | 自定义授权委托 |

```csharp
options.ConfigureAuthorization(authOptions =>
{
    authOptions.AuthorizeAsync = context =>
    {
        // 自定义授权逻辑
        return Task.FromResult(SixnetAuthorizationResult.SuccessResult());
    };
});
```

### 3.6 本地化配置：SixnetLocalizationOptions（仅代码）

通过 `ConfigureLocalization` 配置，不从配置文件绑定。

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `JsonResourcePath` | `string` | `Resources` | JSON 资源路径 |
| `AutoLocalizeThrowMessage` | `bool` | `true` | 是否自动本地化抛出的消息 |
| `ResourceSource` | `SixnetLocalizationResourceSource` | `JSON` | 资源来源（`Resx`=2 / `JSON`=4 / `Database`=8） |

```csharp
options.ConfigureLocalization(localOptions =>
{
    localOptions.ResourceSource = SixnetLocalizationResourceSource.Database;
});
```

### 3.7 缓存配置：SixnetCacheOptions（`Sixnet:Cache`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `KeyNameSplitChar` | `string` | `:` | 键名分隔符 |
| `NameValueSplitChar` | `string` | `$` | 名称与值分隔符 |
| `Encoding` | `Encoding` | UTF8 | 编码 |
| `ThrowOnMissingDatabase` | `bool` | `false` | 缺失数据库缓存时是否抛异常 |
| `Server` | `SixnetCacheServer` | `null` | 默认缓存服务器 |
| `LowercaseKey` | `bool` | `true` | 是否小写键名 |
| `UseInMemoryForDefault` | `bool` | `true` | 默认是否使用内存缓存 |

```json
{
  "Sixnet": {
    "Cache": {
      "KeyNameSplitChar": ":",
      "LowercaseKey": true,
      "UseInMemoryForDefault": true
    }
  }
}
```

公开配置方法：

| 方法 | 说明 |
|------|------|
| `AddCacheProvider(SixnetCacheServerType, ISixnetCacheProvider)` | 注册缓存 provider（框架默认注册内存缓存） |
| `GetCacheProvider(SixnetCacheServerType)` | 获取缓存 provider |
| `ConfigureCacheServer(Func<ISixnetCacheParameter, SixnetCacheServer>)` | 自定义缓存服务器选择 |
| `ConfigureGlobalPrefixs(Func<List<string>>)` | 配置全局键前缀 |
| `ConfigureCacheObjectPrefixs(Func<SixnetCacheObject, List<string>>)` | 配置对象键前缀 |

```csharp
options.ConfigureCache(cacheOptions =>
{
    cacheOptions.AddCacheProvider(SixnetCacheServerType.Redis, redisProvider);
    cacheOptions.ConfigureCacheServer(parameter => cacheServer);
    cacheOptions.ConfigureGlobalPrefixs(() => new List<string> { "app" });
});
```

### 3.8 日志配置：SixnetLoggingOptions（`Sixnet:Logging`）

HTTP 请求日志配置，子项 `Http`：

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `Http.RecordHeader` | `bool` | `true` | 是否记录请求头 |
| `Http.RecordRequestBody` | `bool` | `true` | 是否记录请求体 |
| `Http.RecordResponseBody` | `bool` | `true` | 是否记录响应体 |
| `Http.RecordBodyContentTypes` | `List<string>` | json/xml/text | 允许记录体的 Content-Type |
| `Http.RequestBodyLimitSize` | `int` | `-1` | 请求体大小上限（<0 不限） |
| `Http.ResponseBodyLimitSize` | `int` | `-1` | 响应体大小上限（<0 不限） |
| `Http.IgnorePaths` | `List<string>` | `["swagger"]` | 忽略的路径 |
| `Http.RecordRootPath` | `bool` | `false` | 是否记录根路径 |
| `Http.IgnoreMethods` | `List<string>` | `["OPTIONS"]` | 忽略的方法 |
| `Http.LogLevel` | `LogLevel` | `Information` | 日志级别 |
| `Http.Encoding` | `Encoding` | UTF8 | 编码 |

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

### 3.9 工作单元配置：SixnetUnitOfWorkOptions（`Sixnet:UnitOfWork`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `RetryTimes` | `int` | `1` | 重试次数 |
| `DisableDefaultSqlRetry` | `bool` | `false` | 是否禁用默认 SQL 重试 |
| `NotRetry` | `bool` | `false` | 是否完全不重试 |
| `ToRetry` | `Func<SixnetRetryContext, bool>` | `null` | 自定义是否重试 |

```csharp
options.ConfigureUnitOfWork(uowOptions =>
{
    uowOptions.ToRetry = context =>
    {
        // 自定义是否重试（如仅重试特定异常）
        return context.Exception is TimeoutException;
    };
});
```

### 3.10 JSON序列化配置：SixnetJsonSerializationOptions（`Sixnet:Json`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `ResolveNonPublic` | `bool` | `false` | 是否解析非公共成员 |
| `PropertyNamingPolicy` | `SixnetJsonPropertyNamingPolicy` | `CamelCase` | 属性命名策略 |
| `DictionaryKeyNamingPolicy` | `SixnetJsonPropertyNamingPolicy` | `CamelCase` | 字典键命名策略 |
| `DeserializeType` | `Type` | `null` | 反序列化目标类型 |
| `ConvertBigNumberToString` | `bool` | `true` | 大数字是否转字符串 |
| `DisableLocalConverter` | `bool` | `false` | 是否禁用本地化转换器 |
| `ConfigureSerializer` | `Action<JsonSerializerOptions>` | `null` | 自定义序列化器 |

扩展方法（`SixnetJsonSerializationOptionsExtensions`）：

| 方法 | 说明 |
|------|------|
| `ConvertToJsonSerializerOptions()` | 转为 `JsonSerializerOptions` |
| `MergeToJsonSerializerOptions(JsonSerializerOptions)` | 合并到现有 `JsonSerializerOptions` |

```csharp
options.ConfigureJson(jsonOptions =>
{
    jsonOptions.PropertyNamingPolicy = SixnetJsonPropertyNamingPolicy.CamelCase;
    jsonOptions.ConvertBigNumberToString = true;
});

// 转换为 System.Text.Json 的配置
var serializerOptions = SixnetContainer.GetOptions<SixnetJsonSerializationOptions>()
    .ConvertToJsonSerializerOptions();
```

### 3.11 数据验证配置：SixnetValidationOptions（`Sixnet:Validation`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `UseInheritance` | `bool` | `true` | 是否继承基类型的校验规则 |

### 3.12 数据实体配置：SixnetEntityOptions（`Sixnet:Entity`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `NotAutoGenerageId` | `bool` | `false` | 是否关闭自动生成 Id |
| `NotAutoStoreUploadedFile` | `bool` | `false` | 是否关闭自动存储上传文件 |

### 3.13 枚举配置：SixnetEnumOptions（`Sixnet:Enum`）

控制枚举项的输出格式。

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `NotStartByTypeName` | `bool` | `false` | 输出枚举项名时不以类型名开头 |
| `NotOutputDisplayName` | `bool` | `false` | 是否不输出显示名 |
| `UppercaseName` | `bool` | `false` | 是否大写项名 |
| `NotSeparateName` | `bool` | `false` | 是否不拆分名称 |
| `NameSeparateChar` | `string` | `null` | 名称拆分字符 |

### 3.14 锁配置：SixnetLockOptions（`Sixnet:Lock`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `LockObjects` | `Dictionary<string, SixnetLockObjectSetting>` | `null` | 锁对象设置 |
| `DefaultExpirationSeconds` | `int` | `60` | 默认过期秒数 |

### 3.15 文件访问配置：SixnetFileOptions（`Sixnet:File`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `Default` | `SixnetFileSetting` | 新建实例 | 默认文件访问设置 |
| `Files` | `Dictionary<string, SixnetFileSetting>` | `null` | 按文件对象名配置 |
| `UploadTempFolder` | `string` | 框架默认值 | 上传临时目录 |
| `UploadRootFolder` | `string` | 框架默认值 | 上传根目录 |
| `GetUploadProvider` | `Func<SixnetUploadParameter, ISixnetUploadProvider>` | `null` | 上传 provider 选择 |

```csharp
options.ConfigureFile(fileOptions =>
{
    fileOptions.GetUploadProvider = parameter =>
    {
        // 按参数选择上传 provider
        return new MyUploadProvider();
    };
});
```

### 3.16 邮件发送配置：SixnetEmailOptions（`Sixnet:Email`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `UseSameAccount` | `bool` | `true` | 是否使用同一账号 |
| `Account` | `SixnetEmailAccount` | `null` | 邮件账号 |
| `GetEmailAccount` | `Func<SixnetEmailInfo, SixnetEmailAccount>` | `null` | 按上下文选择账号 |
| `SendCallback` | `Action<IEnumerable<SixnetSendEmailResult>>` | `null` | 发送回调 |

```csharp
options.ConfigureEmail(emailOptions =>
{
    emailOptions.GetEmailAccount = emailInfo =>
    {
        // 按邮件信息选择账号
        return emailAccount;
    };
});
```

### 3.17 短信发送配置：SixnetSmsOptions（`Sixnet:Sms`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `UseSameAccount` | `bool` | `true` | 是否使用同一账号 |
| `Account` | `SmsAccount` | `null` | 短信账号 |
| `GetSmsAccount` | `Func<SmsParameter, SmsAccount>` | `null` | 按参数选择账号 |
| `SendCallback` | `Action<IEnumerable<SendSmsResult>>` | `null` | 发送回调 |

```csharp
options.ConfigureSms(smsOptions =>
{
    smsOptions.GetSmsAccount = smsParameter =>
    {
        // 按参数选择短信账号
        return smsAccount;
    };
});
```

### 3.18 模板消息配置：SixnetMessageOptions（`Sixnet:Message`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `KeywordMatchPattern` | `string` | `\$.*?\$` | 关键字匹配模式 |
| `HandleParameterName` | `Func<string, string>` | `name => $"${name}$"` | 参数名处理 |
| `GetMessageId` | `Func<string>` | 返回 GUID | 消息 Id 生成 |

### 3.19 消息队列配置：SixnetMessageQueueOptions（`Sixnet:MessageQueue`）

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `Endpoint` | `SixnetMessageQueueEndpoint` | `null` | 默认消息队列端点 |
| `GetMessageQueueEndpoint` | `Func<SixnetQueueMessage, SixnetMessageQueueEndpoint>` | `null` | 按消息选择端点 |
| `AutoConsumeInternalQueue` | `bool` | `true` | 是否自动消费内部队列 |
| `AutoCreateInternalQueue` | `bool` | `true` | 是否自动创建内部队列 |
| `EnableDefaultDomainMessageInternalQueue` | `bool` | `true` | 是否启用默认领域消息内部队列 |
| `MandatoryCallback` | `Func<SixnetQueueMessage, bool>` | `null` | 强制回调 |

公开配置方法：

| 方法 | 说明 |
|------|------|
| `AddProvider(SixnetMessageQueueType, ISixnetMessageQueueProvider)` | 注册消息队列 provider |
| `GetProvider(SixnetMessageQueueType)` | 获取消息队列 provider |
| `GetEndpoint(SixnetQueueMessage)` | 获取消息队列端点 |
| `AddHandler(string topic, Func<SixnetQueueMessage, Task<bool>>)` | 注册消息处理器（异步） |
| `AddHandler(string topic, Func<SixnetQueueMessage, bool>)` | 注册消息处理器（同步） |

```csharp
options.ConfigureMessageQueue(mqOptions =>
{
    mqOptions.AddProvider(SixnetMessageQueueType.RabbitMQ, rabbitMqProvider);
    mqOptions.AddHandler("user.updated", async message =>
    {
        // 处理消息
        return true;
    });
});
```

## 4. Web应用配置

`SixnetWebOptions` 继承 `SixnetOptions`，以下属性均为**代码配置**（不从配置文件绑定）。

### 4.1 自身属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `UseJwtAuthentication` | `bool` | `true` | 是否启用 JWT 认证 |
| `UseAuthorization` | `bool` | `true` | 是否启用授权 |
| `UseApiVersioning` | `bool` | `true` | 是否启用 API 版本 |
| `UseGlobalRoutePrefix` | `bool` | `true` | 是否使用全局路由前缀 |
| `UseSwagger` | `bool` | `true` | 是否启用 Swagger |
| `RemoveTagFromSwaggerOperationId` | `bool` | `false` | 是否从 Swagger OperationId 删除 tag 前缀 |
| `ApiRoutePrefix` | `string` | `api` | API 路由前缀 |
| `UseHttpsRedirection` | `bool` | `true` | 是否启用 HTTPS 重定向 |
| `UseDefaultCors` | `bool` | `true` | 是否使用默认 CORS 策略 |
| `LowercaseUrls` | `bool` | `true` | URL 是否小写 |
| `KebabCaseUrls` | `bool` | `true` | URL 是否 kebab-case |
| `UseHsts` | `bool` | `true` | 是否启用 HSTS |
| `UseStaticFile` | `bool` | `true` | 是否启用静态文件 |
| `UseHttpLogging` | `bool` | `true` | 是否启用 HTTP 日志中间件 |
| `WrapExceptionResult` | `bool` | `true` | 异常是否包装为 `SixnetResult` |
| `StaticFileOptions` | `StaticFileOptions` | `null` | 自定义静态文件选项 |
| `UseSixnetSessionContext` | `bool` | `true` | 是否启用 Sixnet 会话上下文 |
| `ExceptionPath` | `string` | `null` | 异常处理器路径 |
| `UseSpa` | `bool` | `false` | 是否启用 SPA |
| `RemoveDefaultModelValidator` | `bool` | `true` | 是否移除默认模型验证器 |
| `UseCustomModelValidator` | `bool` | `true` | 是否使用自定义模型验证器 |
| `UnifyActionResult` | `bool` | `true` | 是否统一 Action 返回结果 |
| `SpaRootPath` | `string` | `null` | SPA 静态文件根路径 |

### 4.2 Web 专用 ConfigureXxx 方法

| 方法 | 参数 | 说明 |
|------|------|------|
| `ConfigureMvc` | `Action<MvcOptions>, bool toFirst` | 定制 MVC 选项 |
| `ConfigureSwagger` | `Action<ApiVersionDescription, AspNetCoreOpenApiDocumentGeneratorSettings>, bool toFirst` | 定制 Swagger 文档 |
| `ConfigureApplicationBuilder` | `Action<IApplicationBuilder, IWebHostEnvironment>, bool toFirst` | 定制请求管道（设置后覆盖默认管道） |
| `ConfigureRequestLocalization` | `Action<RequestLocalizationOptions>, bool toFirst` | 定制请求本地化 |
| `ConfigureCors` | `Action<CorsPolicyBuilder>, bool toFirst` | 定制 CORS 策略 |
| `ConfigureSpaBuilder` | `Action<ISpaBuilder>, bool toFirst` | 定制 SPA 构建 |
| `ConfigureIsolationInfo` | `Func<HttpContext, SixnetIsolationInfo>` | 配置隔离信息 |
| `ConfigureWebHost` | `Action<ConfigureWebHostBuilder>` | 定制 Web 主机 |

## 5. 完整配置示例

以下示例演示配置文件与代码两种方式并用，以及代码覆盖配置文件的关系。

`appsettings.json`：

```json
{
  "Sixnet": {
    "Rsa": {
      "PublicKey": "<你的公钥>",
      "PrivateKey": "<你的私钥>"
    },
    "Data": {
      "DefaultCommandTimeout": 30,
      "Servers": [
        {
          "Name": "main",
          "Role": "Default",
          "DatabaseType": "SQLServer",
          "ConnectionString": "<你的连接字符串>"
        }
      ]
    },
    "Jwt": {
      "ExpireSeconds": 7200,
      "JwtValidIssuer": "<你的签发者>",
      "JwtValidAudience": "api",
      "JwtIssuerSigningKey": "<你的签名密钥>"
    },
    "Cache": {
      "KeyNameSplitChar": ":",
      "LowercaseKey": true,
      "UseInMemoryForDefault": true
    },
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

`Program.cs`（Web 宿主，代码覆盖配置文件中的部分值）：

```csharp
using Sixnet.Database.SqlServer;
using Sixnet.Development.Data;
using Sixnet.Localization;
using Sixnet.Web;

SixnetWeb.Run(args, appOptions =>
{
    // 覆盖配置文件中的 Data 配置（代码优先）
    appOptions.ConfigureData(dataOptions =>
    {
        dataOptions.AddDatabaseProvider(SixnetDatabaseType.SQLServer, new SixnetSqlServerProvider());
        dataOptions.DefaultCommandTimeout = 86400; // 覆盖 appsettings 中的 30
    });

    // 覆盖配置文件中的 RSA 配置
    appOptions.ConfigureRSA(rsaOptions =>
    {
        rsaOptions.PublicKey = "<代码中的公钥>";
        rsaOptions.PrivateKey = "<代码中的私钥>";
    });

    // 本地化（仅代码）
    appOptions.ConfigureLocalization(localOptions =>
    {
        localOptions.ResourceSource = SixnetLocalizationResourceSource.Database;
    });

    // Web 专用开关（仅代码）
    appOptions.RemoveTagFromSwaggerOperationId = false;
    appOptions.ApiRoutePrefix = "api";
});
```
