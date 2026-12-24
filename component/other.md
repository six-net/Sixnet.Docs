# 其它工具组件

本章介绍若干常用的工具组件。涉及的命名空间：`Sixnet.Reflection`、`Sixnet.Expressions.Regular`、`Sixnet.Diagnostics`、`Sixnet.Algorithm.Filter`、`Sixnet.Algorithm.Selection`。

## 1. 反射相关

```csharp
using Sixnet.Reflection;

// 获取属性/字段
var member = SixnetReflecter.GetPropertyOrField(typeof(User), nameof(User.Id));

// 设置属性/字段值
SixnetReflecter.SetValue(user, nameof(User.Name), "admin");

// 调用方法
SixnetReflecter.InvokeMethod(user, "Reset");
```

`SixnetReflecter` 方法：

| 方法 | 说明 |
|------|------|
| `GetPropertyOrField(Type, string)` | 获取属性/字段 |
| `SetValue(instance, propertyOrFieldName, value)` | 设置值 |
| `InvokeMethod(instance, string methodName, params object[])` | 按方法名调用 |
| `InvokeMethod(instance, Func<Type, MethodInfo>, params)` | 按委托调用 |
| `IsCollectionType(Type)` | 是否集合类型 |
| `ResolveCollection(...)` / `GetCollectionContainsMethod(...)` | 集合处理 |

嵌套 `Expressions` 提供 `GenerateGettingValueLambdaExpression`、`GenerateSettingValueLambdaExpression` 等表达式生成。

## 2. 常用正则表达式

```csharp
using System.Text.RegularExpressions;
using Sixnet.Expressions.Regular;

bool isEmail = Regex.IsMatch("a@b.com", SixnetRegexPatterns.Email);
bool isMobile = Regex.IsMatch("13800000000", SixnetRegexPatterns.Mobile);
```

`SixnetRegexPatterns` 正则常量（按类别）：

| 类别 | 常量 |
|------|------|
| 整数 | `Integer` / `PositiveInteger` / `NegativeInteger` / `PositiveIntegerOrZero` / `NegativeIntegerOrZero` |
| 数字/分数 | `Number` / `Fraction` / `PositiveFraction` / `NegativeFraction` / `PositiveFractionOrZero` / `NegativeFractionOrZero` |
| 联系 | `Email` / `Phone` / `Mobile` / `QQ` / `PostCode` |
| 网络 | `Url` / `IPV4` |
| 文本 | `Letter` / `UpperLetter` / `LowerLetter` / `ContainsChinese` / `AllChinese` |
| 日期 | `Date` / `DateTime` |
| 文件/其它 | `ImageFie` / `CompressFile` / `Color` / `IdentityCard` / `UnionpayCard` |

## 3. 跟踪开关

```csharp
using Sixnet.Diagnostics;

// 开启框架日志跟踪
SixnetSwitches.TraceFramework();

// 判断是否跟踪框架日志
bool shouldTrace = SixnetSwitches.ShouldTraceFramework();

// 自定义开关
SixnetSwitches.Add("MySwitch", "Verbose");
bool trace = SixnetSwitches.ShouldTrace("MySwitch", System.Diagnostics.TraceEventType.Verbose);
SixnetSwitches.Remove("MySwitch");
```

`SixnetSwitches` 方法：

| 方法 | 说明 |
|------|------|
| `TraceFramework()` / `UntraceFramework()` | 开启/关闭框架跟踪日志 |
| `ShouldTraceFramework(Action<Switch>)` | 是否跟踪框架日志 |
| `ShouldTrace(switchName, TraceEventType)` | 是否输出跟踪 |
| `Add(switchName, switchValue)` / `Remove(switchName)` | 添加/移除开关 |
| `Listen` / `Unlisten` / `UnlistenAll` | 监听开关变化 |

## 4. 布隆过滤器

```csharp
using Sixnet.Algorithm.Filter;

// 按预期元素数和误判率构造
var filter = new SixnetBloomFilter(falsePositiveProbability: 0.01, expectedNumberOfElements: 10000);

filter.Add("user:1");
bool maybeContains = filter.Contains("user:1");   // 可能包含
bool notContains = filter.Contains("user:2");     // 一定不包含（若 false）

double fpRate = filter.GetFalsePositiveProbability();
```

`SixnetBloomFilter` 主要方法：`Add`、`Contains`、`ContainsAll`、`Clear`、`Count`、`Size`、`GetFalsePositiveProbability`、`ExpectedFalsePositiveProbability`。

## 5. 数据选取

```csharp
using Sixnet.Algorithm.Selection;

var selecter = new SixnetDataSelecter<string>(new[] { "a", "b", "c" });

var first = selecter.GetFirst();                     // 首个
var latest = selecter.GetLatest();                   // 最后一个
var random = selecter.GetByRandom();                 // 随机
var eq = selecter.GetByEquiprobableRandom();         // 等概率随机
var polling = selecter.GetByPolling();               // 轮询

// 按选取模式
var data = selecter.Get(SixnetSelectionMatchPattern.Polling);
```

`SixnetSelectionMatchPattern` 枚举：`First`、`Latest`、`Random`、`EquiprobableRandom`、`Polling`。

`SixnetShuffleNet<T>` 提供打乱（洗牌）取值：

```csharp
var shuffle = new SixnetShuffleNet<string>(new[] { "a", "b", "c" }, derange: true, loop: true);
var values = shuffle.TakeNextValues(2);   // 取 2 个值
shuffle.Reset();                          // 重置
```
