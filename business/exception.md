# 抛出异常

Sixnet 通过静态类 `SixnetThrower` 提供便捷的异常抛出方法，所有方法均为 `XxxIf(bool predicate, ...)` 形式——谓词为 `true` 时抛出对应异常。涉及的命名空间：`Sixnet.Exceptions`。

## 1. 抛出异常

### 1.1 基础异常

| 方法 | 抛出异常 |
|------|----------|
| `ThrowSixnetExceptionIf(predicate, message, args)` | `SixnetException` |
| `ThrowAppExceptionIf(predicate, message, args)` / `ThrowAppExceptionIf<TResource>(...)` | `SixnetApplicationException` |
| `ThrowArgNullIf(predicate, message)` | `ArgumentNullException` |
| `ThrowArgErrorIf(predicate, message)` | `ArgumentException` |
| `ThrowInvalidOperationIf(predicate, message)` | `InvalidOperationException` |
| `ThrowNotSupportIf(predicate, message)` | `NotSupportedException` |

```csharp
using Sixnet.Exceptions;

// 业务异常：登录名已存在
SixnetThrower.ThrowAppExceptionIf(hasAccountName, "账户名已存在");

// 参数为空
SixnetThrower.ThrowArgNullIf(parameter == null, "parameter");

// 参数错误
SixnetThrower.ThrowArgErrorIf(amount <= 0, "金额必须大于 0");

// 不支持的操作
SixnetThrower.ThrowNotSupportIf(featureEnabled, "不支持该功能");
```

### 1.2 泛型抛出

`ThrowIf<TException>(predicate, message, args)`（`where TException : Exception, new()`）与 `ThrowIf<TResource, TException>(...)`：

```csharp
SixnetThrower.ThrowIf<MyException>(predicate, "自定义异常消息");
```

### 1.3 预置业务异常

| 方法 | 说明 |
|------|------|
| `ThrowSaveFailedIf<T>(predicate, args)` | 保存失败 |
| `ThrowAddFailedIf<T>(predicate, args)` | 新增失败 |
| `ThrowGetDataFailedIf<T>(predicate, args)` | 获取数据失败 |
| `ThrowUpdateFailedIf<T>(predicate, args)` | 更新失败 |
| `ThrowDeleteFailedIf<T>(predicate, args)` | 删除失败 |
| `ThrowUnspecifiedIf<T>(predicate, args)` | 数据不存在 |
| `ThrowExistIf<T>(predicate, args)` | 数据已存在 |

这些方法使用预置资源键（如 `SixnetResourceKeys.save_data_failed`），缺省 `args` 时自动取类型名对应的资源键：

```csharp
SixnetThrower.ThrowGetDataFailedIf<User>(user == null);
SixnetThrower.ThrowExistIf<User>(hasUser, "账户名");
```

### 1.4 异常类型

| 类型 | 说明 |
|------|------|
| `SixnetException` | 框架通用异常 |
| `SixnetApplicationException` | 业务应用异常 |
| `SixnetSqlAlreadExistsException` | SQL 数据已存在异常 |

## 2. 异常消息本地化

`SixnetLocalizationOptions.AutoLocalizeExceptionMessage`（默认 `true`）决定抛出异常时是否对消息做本地化：

- `true`（默认）：`SixnetThrower` 在抛出前对消息执行 `message.Localize(args)` / `message.Localize<TResource>(args)`，把消息作为本地化资源键解析。
- `false`：消息原样作为异常消息抛出。

```csharp
options.ConfigureLocalization(localOptions =>
{
    localOptions.AutoLocalizeExceptionMessage = false;   // 关闭异常消息本地化
});
```

- 带 `args` 的消息按 `string.Format` 风格参数化，`Localize` 解析资源后填充参数。
- 带 `<TResource>` 的重载（如 `ThrowAppExceptionIf<TResource>(...)`）使用指定资源类型解析本地化消息，其余使用默认本地化器。
