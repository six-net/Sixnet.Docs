# 数据验证

数据验证用于校验对象字段，可在后端与前端复用同一套验证规则。涉及的命名空间：`Sixnet.Validation`。

## 1. 支持的验证类型

`SixnetValidatorType` 枚举列出了框架支持的内置验证类型：

| 验证类型 | 说明 |
|----------|------|
| `Required` | 必填 |
| `Email` | 邮箱 |
| `Url` | URL |
| `Phone` | 电话 |
| `CreditCard` | 信用卡 |
| `RegularExpression` | 正则表达式 |
| `StringLength` / `MaxLength` / `MinLength` | 字符串长度 / 最大长度 / 最小长度 |
| `Range` | 数值范围 |
| `Compare` | 比较（等于/不等于/大于/小于等） |
| `EnumType` | 枚举类型 |
| `Integer` | 整数 |
| `PositiveInteger` / `PositiveIntegerOrZero` | 正整数 / 正整数或零 |
| `NegativeInteger` / `NegativeIntegerOrZero` | 负整数 / 负整数或零 |
| `Fraction` | 分数 |
| `PositiveFraction` / `PositiveFractionOrZero` | 正分数 / 正分数或零 |
| `NegativeFraction` / `NegativeFractionOrZero` | 负分数 / 负分数或零 |
| `Number` | 数字 |
| `Color` | 颜色 |
| `Chinese` | 中文 |
| `PostCode` | 邮编 |
| `Mobile` | 手机号 |
| `IPV4` | IPv4 地址 |
| `Date` / `DateTime` | 日期 / 日期时间 |
| `Letter` / `UpperLetter` / `LowerLetter` | 字母 / 大写字母 / 小写字母 |
| `IdentityCard` | 身份证号 |
| `ImageFile` | 图片文件 |
| `CompressFile` | 压缩文件 |

## 2. 数据验证配置

### 2.1 SixnetValidations.Configure

用 `SixnetValidations.Configure` 通过配置对象 / JSON / 配置文件批量配置验证规则：

```csharp
// 配置对象
SixnetValidations.Configure(config =>
{
    config.Types = new List<SixnetTypeValidationSetting>
    {
        new SixnetTypeValidationSetting
        {
            TypeAssemblyQualifiedName = typeof(UserDto).AssemblyQualifiedName,
            Properties = new List<SixnetPropertyValidationSetting>
            {
                new SixnetPropertyValidationSetting
                {
                    Name = nameof(UserDto.AccountName),
                    Rules = new List<SixnetValidatorSetting>
                    {
                        new SixnetValidatorSetting { Type = SixnetValidatorType.Required }
                    }
                }
            }
        }
    };
});

// JSON / 配置文件（.snvc）
SixnetValidations.Configure(jsonString);
SixnetValidations.Configure("validations", "*.snvc");
```

### 2.2 Set validation 设置方法

`SixnetValidations` 提供一组设置方法（均以 `params SixnetValidationField<T>[]` 指定字段）：

```csharp
using Sixnet.Validation;

// 必填
SixnetValidations.Required(new SixnetValidationField<UserDto>
{
    Field = u => u.AccountName,
    ErrorMessage = "账户名不能为空"
});

// 邮箱
SixnetValidations.Email(new SixnetValidationField<UserDto>
{
    Field = u => u.Email,
    ErrorMessage = "邮箱格式错误"
});

// 长度
SixnetValidations.Length(50, 1, new SixnetValidationField<UserDto>
{
    Field = u => u.AccountName
});

// 范围
SixnetValidations.Range(typeof(int), 1, 100, new SixnetValidationField<UserDto>
{
    Field = u => u.Age
});

// 正则
SixnetValidations.RegularExpression(@"^\d+$", new SixnetValidationField<UserDto>
{
    Field = u => u.Code
});
```

`SixnetValidationField<T>` 关键成员：`Field`（`Expression<Func<T, dynamic>>`）、`ErrorMessage`、`Display`、`TipMessage`、`IgnoreUseScenarios`。

`Set validation` 方法较多，其余（`Equal` / `NotEqual` / `LessThan` / `GreaterThan` / `In` / `NotIn` / `EnumType` / `MaxLength` / `MinLength` / `Phone` / `Url` / `CreditCard` / `Integer` / `PositiveInteger` / … / `ImageFile` / `CompressFile`）用法一致，见第 1 节验证类型表。

### 2.3 SixnetValidations.For 链式配置

`SixnetValidations.For<T>(field, displayName)` 创建验证规则，结合 `SixnetValidationRuleExtensions` 链式配置：

```csharp
using Sixnet.Validation;

SixnetValidations.For<UserDto>(u => u.AccountName, "账户名")
    .Required("账户名不能为空")
    .MaxLength(50)
    .MinLength(1);

SixnetValidations.For<UserDto>(u => u.Email, "邮箱")
    .Email("邮箱格式错误");

SixnetValidations.For<UserDto>(u => u.Age, "年龄")
    .Range(typeof(int), 1, 120);
```

`ISixnetValidationRule<T>` 链式扩展方法（`SixnetValidationRuleExtensions`）：`Length`、`Email`、`Equal`、`NotEqual`、`LessThan`、`GreaterThan`、`In`、`NotIn`、`MaxLength`、`MinLength`、`Phone`、`Range`、`Required`、`Url`、`CreditCard`、`RegularExpression`、`Integer`、`PositiveInteger`、… `ImageFile`、`CompressFile`，均接受 `errorMessage`、`tip`、`ignoreScenarios` 参数。

### 2.4 实体字段特性 SixnetEntityFieldAttribute.Validators

实体字段可通过 `[SixnetEntityField(..., Validators = [...])]` 声明验证：

```csharp
[SixnetEntityField(Description = "账户名", DbFeature = SixnetFieldDbFeature.NotNull,
    DbLength = 50, Validators = [SixnetValidatorType.Required])]
public string AccountName { get; set; }
```

## 3. 执行数据验证

### 3.1 SixnetValidations.Validate

```csharp
List<SixnetValidationResult> results = SixnetValidations.Validate(userDto, "scenario");

foreach (var result in results)
{
    if (!result.Success)
    {
        Console.WriteLine($"{result.FieldName}: {result.Message}");
    }
}
```

`SixnetValidationResult` 成员：`Success`、`Message`、`FieldName`。

### 3.2 SixnetObjectExtensions.Validate 扩展方法

`Validate`（位于 `System` 命名空间）调用 `SixnetValidations.Validate`，有错误时抛出异常：

```csharp
// 有校验错误则抛异常
parameter.Validate(nameof(parameter));
```

## 4. 接入 .NET 模型验证

`SixnetWebOptions.UseCustomModelValidator`（默认 `true`）开启后，Sixnet 会在 MVC 模型验证中注册 `SixnetDataAnnotationsModelValidatorProvider`，将配置的数据验证应用到 ASP.NET Core 的模型验证机制中：

```csharp
SixnetWeb.Run(args, appOptions =>
{
    appOptions.UseCustomModelValidator = true;   // 默认开启
});
```

## 5. 返回前端验证规则

`SixnetValidations.GetAsyncValidatorRules` 系列方法返回前端可用的验证配置（async-validator 格式）：

```csharp
// 返回类型的验证规则
var rules = SixnetValidations.GetAsyncValidatorRules<UserDto>(required: true, "user");

// 自定义选项
var rules2 = SixnetValidations.GetAsyncValidatorRules(options =>
{
    options.ModelType = typeof(UserDto);
    options.Required = true;
    options.KeyPrefixs = new List<string> { "user" };
});
```

`SixnetAsyncValidatorRule` 字段（对应 async-validator）：`Required`、`Type`、`Pattern`、`Min`、`Max`、`Len`、`Enum`、`Message`、`Trigger`。

`SixnetAsyncValidatorRuleOptions` 选项：`ModelType`、`Required`、`KeyPrefixs`、`AllowNullFieldNames`、`Trigger`、`FieldTriggers`、`LongAsString`。
