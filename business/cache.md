# 缓存操作

Sixnet 提供统一的缓存抽象与操作入口：`SixnetCacher`（操作）、`SixnetCacheOptions`（配置）、`ISixnetCacheProvider`（各后端实现，如内存 `MemoryProvider`、Redis `SixnetRedisProvider`）。涉及的命名空间：`Sixnet.Cache`、`Sixnet.Cache.Redis`。

## 1. 缓存配置

### 代码配置

```csharp
using Sixnet.Cache;
using Sixnet.Cache.Redis;

options.ConfigureCache(cacheOptions =>
{
    // 注册缓存 provider（框架默认注册内存缓存）
    cacheOptions.AddCacheProvider(SixnetCacheServerType.Redis, new SixnetRedisProvider());

    // 默认缓存服务器（Redis）
    cacheOptions.Server = new SixnetCacheServer
    {
        Type = SixnetCacheServerType.Redis,
        Name = "main",
        EndPoints = new List<SixnetCacheEndPoint>
        {
            new SixnetCacheEndPoint { Host = "127.0.0.1", Port = 6379 }
        },
        Database = "0",
        Password = "<你的密码>"
    };
});
```

`SixnetCacheOptions` 配置项：

| 配置项 | 说明 |
|--------|------|
| `AddCacheProvider(SixnetCacheServerType, ISixnetCacheProvider)` | 注册缓存 provider |
| `Server` | 默认缓存服务器（`SixnetCacheServer`） |
| `KeyNameSplitChar` | 键名分隔符（默认 `:`） |
| `NameValueSplitChar` | 名称与值分隔符（默认 `$`） |
| `LowercaseKey` | 是否小写键名（默认 `true`） |
| `UseInMemoryForDefault` | 默认是否使用内存缓存（默认 `true`） |
| `ConfigureCacheServer(...)` | 自定义缓存服务器选择 |
| `ConfigureGlobalPrefixs(...)` / `ConfigureCacheObjectPrefixs(...)` | 全局/对象键前缀 |

`SixnetCacheServer` 关键字段：`Type`、`Name`、`EndPoints`（`SixnetCacheEndPoint`：`Host`/`Port`）、`Database`、`UserName`、`Password`、`SSL`、`ConnectTimeout`、`SyncTimeout` 等。

### 配置文件

在 `appsettings.json` 的 `Sixnet:Cache` 节配置：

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

> 注意：provider 实例（如 `SixnetRedisProvider`）无法用 JSON 配置，必须通过代码 `AddCacheProvider` 注册。

## 2. 缓存数据操作

`SixnetCacher` 按数据类型提供操作，缓存键用 `SixnetCacheKey`（可 `AddName` 组合、隐式转字符串）、`SixnetCacheObject`（`ObjectName` 分组）。

### 2.1 数据对象

```csharp
using Sixnet.Cache;

var key = new SixnetCacheKey("user", userId.ToString());

// 存储对象
SixnetCacher.Store(key, user);

// 读取对象
var user2 = SixnetCacher.Get<User>(key);

// 批量读取
var users = SixnetCacher.GetList<User>(new[] { key1, key2 });
```

### 2.2 字符串 String

```csharp
// 设置
SixnetCacher.String.Set(key, "value");

// 读取
var value = SixnetCacher.String.Get(key);
```

`SixnetCacher.String` 其余方法：`SetRange`、`SetBit`、`Length`、`Increment`、`Decrement`、`Append`、`GetWithExpiry`、`GetSet`、`GetRange`、`GetBit`、`BitPosition`、`BitOperation`、`BitCount`。

### 2.3 列表 List

```csharp
// 尾部追加
SixnetCacher.List.RightPush(new SixnetListRightPushParameter
{
    Key = key,
    Values = new List<string> { "a", "b" }
});
```

`SixnetCacher.List` 其余方法：`LeftPush`、`RightPopLeftPush`、`LeftPop`、`RightPop`、`Trim`、`SetByIndex`、`GetByIndex`、`Remove`、`InsertBefore`、`InsertAfter`、`Range`、`Length`。

### 2.4 哈希 Hash

```csharp
// 设置字段
SixnetCacher.Hash.Set(new SixnetHashSetParameter
{
    Key = key,
    Items = new Dictionary<string, dynamic> { { "name", "admin" } }
});
```

`SixnetCacher.Hash` 其余方法：`Get`、`GetAll`、`Delete`、`Exist`、`Length`、`Keys`、`Values`、`Increment`、`Decrement`、`Scan`。

### 2.5 集合 Set

`SixnetCacher.Set` 方法：`Add`、`Remove`、`Members`、`Contains`、`Length`、`Pop`、`Move`、`RandomMember`、`RandomMembers`、`Combine`、`CombineAndStore`。

### 2.6 有序集合 Sorted set

`SixnetCacher.SortedSet` 方法：`Add`、`Remove`、`Score`、`Rank`、`RangeByRank`、`RangeByScore`、`RangeByValue`、`Length`、`LengthByValue`、`Increment`、`Decrement`、`CombineAndStore`。

### 2.7 键 Key

`SixnetCacher.Key` 方法：`Expire`、`Delete`、`DeleteByPattern`、`Exist`、`Type`、`TimeToLive`、`Rename`、`Persist`、`Move`、`Migrate`、`GetKeys`、`Scan`、`Sort`、`SortAndStore`、`Dump`、`Restore`、`KeyRandom`。

### 2.8 服务器 Server

`SixnetCacher.Server` 方法：`GetAllDataBase`、`GetKeys`、`ClearData`、`GetKeyDetail`、`GetServerConfiguration`、`SaveServerConfiguration`。

> 除 `Data` 与 `String` 的简化重载外，多数操作通过 `SixnetXxxParameter` 参数对象调用（含 `Key`、`Expiration` 等公共属性），方法返回 `SixnetXxxResult`。

## 3. 使用 Redis

引入 `Sixnet.Cache.Redis`，注册 `SixnetRedisProvider`，并在程序启动后调用 `SixnetRedisManager.Connect` 初始化连接：

```csharp
options.ConfigureCache(cacheOptions =>
{
    cacheOptions.AddCacheProvider(SixnetCacheServerType.Redis, new SixnetRedisProvider());
});

// 程序启动后
options.ConfigureApplicationStarted(sixnetOptions =>
{
    // 连接缓存服务器（读取 SixnetCacheOptions.Server 配置）
    SixnetRedisManager.Connect();
});
```

`SixnetRedisManager.Connect` 重载：

| 重载 | 说明 |
|------|------|
| `Connect()` / `Connect(bool)` | 使用 `SixnetCacheOptions.Server` 连接 |
| `Connect(SixnetCacheOptions, bool)` | 指定缓存选项 |
| `Connect(string serverName, string host, bool)` | 按主机（默认 6379）连接 |
| `Connect(string serverName, string host, int port, bool)` | 按主机 + 端口连接 |
| `Connect(SixnetCacheServer, IEnumerable<SixnetCacheEndPoint>, bool)` | 按服务器 + 端点连接 |

另提供 `EnableSlidingExpiration()` / `DisableSlidingExpiration()` 控制滑动过期。

## 4. 自定义缓存 Provider

实现 `ISixnetCacheProvider`（含同步/异步两套方法，覆盖 String/List/Hash/Set/Sorted set/Sort/Key/Server，方法形如 `Xxx(SixnetCacheServer server, SixnetXxxParameter parameter)` 返回 `SixnetXxxResult`），再通过 `AddCacheProvider` 注册：

```csharp
public class MyCacheProvider : ISixnetCacheProvider
{
    // 需实现 String/List/Hash/Set/SortedSet/Key/Server 各操作（同步 + 异步）
    public SixnetStringSetResult StringSet(SixnetCacheServer server, SixnetStringSetParameter parameter) { ... }
    public Task<SixnetStringSetResult> StringSetAsync(SixnetCacheServer server, SixnetStringSetParameter parameter) { ... }
    // ...
}

options.ConfigureCache(cacheOptions =>
{
    cacheOptions.AddCacheProvider(SixnetCacheServerType.Redis, new MyCacheProvider());
});
```

> `ISixnetCacheProvider` 方法较多，实际开发建议继承已有的 `MemoryProvider` 或 `SixnetRedisProvider` 复用，仅重写需要定制的部分，而非从零实现整个接口。
