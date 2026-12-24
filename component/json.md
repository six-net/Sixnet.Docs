# JSON 序列化

JSON 序列化由 `Sixnet.Serialization.Json` 提供，基于 `System.Text.Json` 封装。涉及的命名空间：`Sixnet.Serialization.Json`、`Sixnet.Serialization.Json.Converter`、`Sixnet.Serialization.Json.NamingPolicy`。

## 1. JSON 序列化配置

### 代码配置

```csharp
using Sixnet.Serialization.Json;

options.ConfigureJson(jsonOptions =>
{
    jsonOptions.PropertyNamingPolicy = SixnetJsonPropertyNamingPolicy.CamelCase;
    jsonOptions.DictionaryKeyNamingPolicy = SixnetJsonPropertyNamingPolicy.CamelCase;
    jsonOptions.ConvertBigNumberToString = true;
});
```

`SixnetJsonSerializationOptions` 配置项：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `PropertyNamingPolicy` | `CamelCase` | 属性命名策略 |
| `DictionaryKeyNamingPolicy` | `CamelCase` | 字典键命名策略 |
| `ConvertBigNumberToString` | `true` | 大数字（long/ulong/decimal）是否转字符串 |
| `ResolveNonPublic` | `false` | 是否解析非公共成员 |
| `DisableLocalConverter` | `false` | 是否禁用本地化转换器 |
| `DeserializeType` | `null` | 反序列化目标类型 |
| `ConfigureSerializer` | `null` | 自定义 `JsonSerializerOptions` 配置 |

### 配置文件

在 `appsettings.json` 的 `Sixnet:Json` 节配置：

```json
{
  "Sixnet": {
    "Json": {
      "PropertyNamingPolicy": "CamelCase",
      "DictionaryKeyNamingPolicy": "CamelCase",
      "ConvertBigNumberToString": true
    }
  }
}
```

## 2. 序列化 / 反序列化

```csharp
using Sixnet.Serialization.Json;

// 序列化
var json = SixnetJsonSerializer.Serialize(user);

// 反序列化
var user2 = SixnetJsonSerializer.Deserialize<User>(json);

// 带自定义配置（仅本次生效）
var json2 = SixnetJsonSerializer.Serialize(user, options =>
{
    options.PropertyNamingPolicy = SixnetJsonPropertyNamingPolicy.Original;
});
```

## 3. Converter

### 3.1 大数字转字符串

`ConvertBigNumberToString = true` 时自动注册以下 Converter，把大数字序列化为字符串（避免精度丢失）：

| Converter | 类型 |
|-----------|------|
| `LongJsonConverter` / `LongAllowNullJsonConverter` | `long` / `long?` |
| `ULongJsonConverter` / `ULongAllowNullJsonConverter` | `ulong` / `ulong?` |
| `DecimalJsonConverter` / `DecimalAllowNullJsonConverter` | `decimal` / `decimal?` |

### 3.2 文件全路径 SixnetFileFullPathJsonConverter

配合 `[SixnetFileFullPath]` 特性，序列化时把相对路径转为全路径：

```csharp
using Sixnet.Serialization.Json;

public class UserDto
{
    public long Id { get; set; }

    [SixnetFileFullPath("avatar")]
    public string Avatar { get; set; }
}
```

### 3.3 本地化 SixnetLocalStringJsonConverter

配合 `[SixnetLocalString]` 特性，序列化时把字符串本地化（受 `DisableLocalConverter` 控制）：

```csharp
public class UserDto
{
    [SixnetLocalString]
    public string Name { get; set; }
}
```

## 4. NamingPolicy

`SixnetJsonPropertyNamingPolicy` 枚举：

| 枚举 | 值 | 说明 |
|------|-----|------|
| `Default` | 0 | 默认 |
| `Original` | 2 | 原样（`SixnetOriginalJsonNamingPolicy`） |
| `CamelCase` | 4 | 驼峰（.NET `JsonNamingPolicy.CamelCase`） |
| `Uppercase` | 8 | 大写（`SixnetUppercaseJsonNamingPolicy`） |
| `Lowercase` | 16 | 小写（`SixnetLowercaseJsonNamingPolicy`） |

对应命名策略类（`Sixnet.Serialization.Json.NamingPolicy`）：

| 类 | 说明 |
|----|------|
| `SixnetOriginalJsonNamingPolicy` | 保持原名 |
| `SixnetUppercaseJsonNamingPolicy` | 转大写 |
| `SixnetLowercaseJsonNamingPolicy` | 转小写 |

```csharp
options.ConfigureJson(jsonOptions =>
{
    jsonOptions.PropertyNamingPolicy = SixnetJsonPropertyNamingPolicy.Uppercase;
    jsonOptions.DictionaryKeyNamingPolicy = SixnetJsonPropertyNamingPolicy.Original;
});
```
