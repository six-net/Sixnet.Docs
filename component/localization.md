# 本地化

本地化用于按当前文化返回本地化文本，支持 JSON 文件、Resx、数据库三种资源来源。涉及的命名空间：`Sixnet.Localization`。

## 1. 本地化配置

### 代码配置

```csharp
using Sixnet.Localization;

options.ConfigureLocalization(localOptions =>
{
    localOptions.ResourceSource = SixnetLocalizationResourceSource.JSON;
    localOptions.JsonResourcePath = "Resources";
    localOptions.AutoLocalizeExceptionMessage = true;
});
```

`SixnetLocalizationOptions` 配置项：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `ResourceSource` | `JSON` | 资源来源：`Resx`=2 / `JSON`=4 / `Database`=8（可组合） |
| `JsonResourcePath` | `Resources` | JSON 资源文件根目录 |
| `AutoLocalizeExceptionMessage` | `true` | 抛出异常时是否本地化消息 |

> 当 `ResourceSource` 包含 `Database` 时，框架会自动加载数据库中 `SIXNET_LOCALIZATION_XX`（`XX` 为文化名，如 `zh` / `en`）相关本地化分表的数据（对应 `SixnetLocalizationEntity`，由 `SixnetDefaultLocalizationSplitTableProvider` 按文化分表）。

### 配置文件形式

以 JSON 资源文件（`ResourceSource = JSON`）为例，按 `JsonResourcePath` + 文化目录组织，文件内容为「资源键: 本地化文本」：

```json
{
  "user_account_name": "账户名",
  "user_password": "密码"
}
```

目录结构：

```
Resources/
├── zh/
│   └── User.json
├── en/
│   └── User.json
```

## 2. 本地化字符串

### 2.1 SixnetLocalizer

```csharp
using Sixnet.Localization;

// 当前文化
var text = SixnetLocalizer.GetString("user_account_name");

// 指定资源源类型
var text2 = SixnetLocalizer.GetString<UserResource>("user_account_name");

// 带参数
var text3 = SixnetLocalizer.GetString("user_welcome", "admin");

// 指定文化
var text4 = SixnetLocalizer.GetCultureString("en", "user_account_name");
```

`SixnetLocalizer` 方法：

| 方法 | 说明 |
|------|------|
| `GetString(string name)` / `GetString<TResourceSource>(...)` | 当前文化取字符串（未命中返回原 name） |
| `GetString(string name, params object[] arguments)` | 带参数 |
| `GetCultureString(CultureInfo culture, string name[, args])` | 指定文化（`CultureInfo`） |
| `GetCultureString(string cultureName, string name[, args])` | 指定文化（文化名） |

### 2.2 SixnetStringExtensions.Localize 扩展方法

`Localize`（位于 `System` 命名空间，无需额外 using）为 `string` 提供本地化扩展：

```csharp
// 当前文化
var text = "user_account_name".Localize();

// 带参数
var text2 = "user_welcome".Localize("admin");

// 指定资源源类型
var text3 = "user_account_name".Localize<UserResource>();
```

扩展方法：

| 方法 | 说明 |
|------|------|
| `Localize(this string value, params string[] args)` | 当前文化本地化 |
| `Localize<TResourceSource>(this string value, params string[] args)` | 指定资源源类型本地化 |
