# 分布式锁

分布式锁由 `Sixnet.Threading.Locking` 提供，基于缓存实现（`SixnetCacher.String.Set` 的 `NotExists` 即 NX 语义）。涉及的命名空间：`Sixnet.Threading.Locking`。

## 1. 分布式锁配置

### 代码配置

```csharp
using Sixnet.Threading.Locking;

options.ConfigureLock(lockOptions =>
{
    lockOptions.DefaultExpirationSeconds = 60;
    lockOptions.LockObjects = new Dictionary<string, SixnetLockObjectSetting>
    {
        ["order"] = new SixnetLockObjectSetting
        {
            LockObjectName = "order",
            Remote = true,          // 使用远程缓存（如 Redis）
            ExpirationSeconds = 30
        }
    };
});
```

`SixnetLockOptions` 配置项：

| 配置项 | 说明 |
|--------|------|
| `LockObjects` | 按锁对象名配置（`SixnetLockObjectSetting`） |
| `DefaultExpirationSeconds` | 默认过期秒数（默认 `60`） |

`SixnetLockObjectSetting` 字段：

| 字段 | 说明 |
|------|------|
| `LockObjectName` | 锁对象名 |
| `Remote` | 是否使用远程缓存（`true` 用 Redis，`false` 用本地内存） |
| `ExpirationSeconds` | 过期秒数 |

### 配置文件

在 `appsettings.json` 的 `Sixnet:Lock` 节配置：

```json
{
  "Sixnet": {
    "Lock": {
      "DefaultExpirationSeconds": 60
    }
  }
}
```

## 2. 使用分布式锁

### 2.1 手动管理 GetLock / ReleaseLock

```csharp
using Sixnet.Threading.Locking;

var lockValue = SixnetLocker.GetLockValue();
var lockInstance = SixnetLocker.GetLock("order", "order:1", lockValue, 30);

if (lockInstance.HasValue)
{
    try
    {
        // 获取锁成功，执行业务
    }
    finally
    {
        lockInstance.Value.Release();
    }
}
```

`SixnetLockInstance` 提供 `Release()`（同步）/ `ReleaseAsync()`（异步）释放锁；也可直接用 `SixnetLocker.ReleaseLock(lockObject, lockName, lockValue)`。

### 2.2 自动管理 Execute

`Execute` 系列方法自动获取锁，并在 `finally` 中释放：

```csharp
// 无返回值
SixnetLocker.Execute(() =>
{
    // 业务逻辑
}, "order", "order:1");

// 有返回值
var result = SixnetLocker.Execute(() =>
{
    // 业务逻辑
    return "done";
}, "order", "order:1");
```

`Execute` 重载：`Execute(Action, string lockObject[, string lockName], int? expirationSeconds)`、`Execute<TResult>(Func<TResult>, ...)`，及异步版本 `ExecuteAsync`。
