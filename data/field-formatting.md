# 字段格式化

字段格式化指：在查询表达式（`Where` / `Select` / `OrderBy` / `GroupBy` 等）中使用 C# 方法、成员访问或运算符，框架在生成 SQL 时自动把它们翻译为数据库侧的函数/表达式。

涉及的命名空间：`Sixnet.Development.Queryable`（`SixnetDbFunc`、`SixnetSixnetFieldExtensions`）、`Sixnet.Development.Data.Field.Formatting`（`SixnetFieldFormatSetting`、`SixnetFieldFormatterNames`、`ISixnetFieldFormatter`）、`Sixnet.Development.Data`（`SixnetDataOptions.AddFieldFormatter`）。

## 1. 字段格式化解释

核心类型：

| 类型 | 说明 |
|------|------|
| `SixnetFieldFormatSetting` | 格式化设置，含 `Name`（格式化名称）、`Parameter`（参数）、`Child`（子格式化） |
| `SixnetFieldFormatterNames` | 内置格式化名称常量（`MAX`、`TO_LOWER`、`DATE_TIME_YEAR`、`MATH_ROUND` 等） |
| `ISixnetFieldFormatter` | 各数据库的格式化器，`Format(SixnetFormatFieldContext)` 把格式化名称翻译为 SQL |

## 2. 系统默认支持的格式化方式

以下表格中，SQL 列以 **SQL Server**（`SixnetSqlServerFieldFormatter`）为例。

### 2.1 字符串

| C# 方法 | SixnetFieldFormatterNames | SQL Server 处理 |
|----------|---------------------------|-----------------|
| `s.Trim()` / `s.Trim(chars)` | `TRIM` | `TRIM(s)` / `SUBSTRING(...)` |
| `s.TrimStart()` | `TRIM_START` | `LTRIM(s)` |
| `s.TrimEnd()` | `TRIM_END` | `RTRIM(s)` |
| `s.ToLower()` / `ToLowerInvariant()` | `TO_LOWER` | `LOWER(s)` |
| `s.ToUpper()` / `ToUpperInvariant()` | `TO_UPPER` | `UPPER(s)` |
| `s.Substring(start[, len])` | `SUB_STRING` | `SUBSTRING(s, ...)` |
| `s.Replace(a, b[, comparison])` | `STRING_REPLACE` | `REPLACE(s, ...)` |
| `s.PadLeft(n[, c])` | `STRING_PAD_LEFT` | `RIGHT(REPLICATE(...) + s, n)` |
| `s.PadRight(n[, c])` | `STRING_PAD_RIGHT` | `LEFT(s + REPLICATE(...), n)` |
| `s.IndexOf(...)` | `STRING_INDEX_OF` | `CHARINDEX(...)` |
| `s.IndexOfAny(...)` | `STRING_INDEX_OF_ANY` | `PATINDEX(...)` |
| `s.LastIndexOf(...)` | `STRING_LAST_INDEX_OF` | `LEN(s) - CHARINDEX(REVERSE(...))` |
| `s.LastIndexOfAny(...)` | `STRING_LAST_INDEX_OF_ANY` | `LEN(s) - PATINDEX(REVERSE(...))` |
| `s.Length` | `CHARLENGTH` | `LEN(s)` |
| `value.ToString()` | `TO_STRING` | `CAST(value AS NVARCHAR(...))` |

### 2.2 日期时间（DateTime / DateTimeOffset）

| C# 方法 / 成员 | SixnetFieldFormatterNames | SQL Server 处理 |
|----------------|---------------------------|-----------------|
| `dt.Date` | `DATE_TIME_DATE` | `CAST(dt AS DATE)` |
| `dt.Year` | `DATE_TIME_YEAR` | `DATEPART(YEAR, dt)` |
| `dt.Month` | `DATE_TIME_MONTH` | `DATEPART(MONTH, dt)` |
| `dt.Day` | `DATE_TIME_DAY` | `DATEPART(DAY, dt)` |
| `dt.DayOfYear` | `DATE_TIME_DAY_OF_YEAR` | `DATEPART(DAYOFYEAR, dt)` |
| `dt.DayOfWeek` | `DATE_TIME_DAY_OF_WEEK` | `DATEPART(WEEKDAY, dt) - 1` |
| `dt.Hour` | `DATE_TIME_HOUR` | `DATEPART(HOUR, dt)` |
| `dt.Minute` | `DATE_TIME_MINUTE` | `DATEPART(MINUTE, dt)` |
| `dt.Second` | `DATE_TIME_SECOND` | `DATEPART(SECOND, dt)` |
| `dt.Millisecond` | `DATE_TIME_MILLISECOND` | `DATEPART(MILLISECOND, dt)` |
| `dt.TimeOfDay` | `DATE_TIME_TIME_OF_DAY` | `CAST(dt AS TIME)` |
| `dt.ToUniversalTime()` / `dt.UtcDateTime` | `DATE_TIME_UTC` | `SWITCHOFFSET(dt, '+00:00')` |
| `dt.ToString(format)` | `DATE_TIME_FORMAT_STRING` | `FORMAT(dt, 'format')` |
| `dt.ToString()` | `TO_STRING` | `CAST(dt AS NVARCHAR(...))` |
| `dt.AddDays(n)` | `DATE_TIME_ADD_DAY` | `DATEADD(DAY, n, dt)` |
| `dt.AddMonths(n)` | `DATE_TIME_ADD_MONTH` | `DATEADD(MONTH, n, dt)` |
| `dt.AddYears(n)` | `DATE_TIME_ADD_YEAR` | `DATEADD(YEAR, n, dt)` |
| `dt.AddHours(n)` | `DATE_TIME_ADD_HOUR` | `DATEADD(HOUR, n, dt)` |
| `dt.AddMinutes(n)` | `DATE_TIME_ADD_MINUTE` | `DATEADD(MINUTE, n, dt)` |
| `dt.AddSeconds(n)` | `DATE_TIME_ADD_SECOND` | `DATEADD(SECOND, n, dt)` |
| `dt.AddMilliseconds(n)` | `DATE_TIME_ADD_MILLISECOND` | `DATEADD(MILLISECOND, n, dt)` |

### 2.3 时间间隔（TimeSpan，日期相减）

| C# 成员 | SixnetFieldFormatterNames | SQL Server 处理 |
|----------|---------------------------|-----------------|
| `ts.Days` | `TIME_SPAN_DAYS` | `DATEDIFF(DAY, ...)` |
| `ts.TotalDays` | `TIME_SPAN_TOTAL_DAYS` | `DATEDIFF_BIG(SECOND, ...) / 86400.0` |
| `ts.Hours` / `ts.TotalHours` | `TIME_SPAN_HOURS` / `TIME_SPAN_TOTAL_HOURS` | `DATEDIFF(...)` / `... / 3600.0` |
| `ts.Minutes` / `ts.TotalMinutes` | `TIME_SPAN_MINUTES` / `TIME_SPAN_TOTAL_MINUTES` | `DATEDIFF(...)` / `... / 60.0` |
| `ts.Seconds` / `ts.TotalSeconds` | `TIME_SPAN_SECONDS` / `TIME_SPAN_TOTAL_SECONDS` | `DATEDIFF(...)` / `... / 1000.0` |
| `ts.Milliseconds` / `ts.TotalMilliseconds` | `TIME_SPAN_MILLISECONDS` / `TIME_SPAN_TOTAL_MILLISECONDS` | `DATEDIFF(...)` / `... / 1000.0` |

### 2.4 聚合

`SixnetDbFunc` 静态方法与 `SixnetSixnetFieldExtensions` 扩展方法一一对应：

| SixnetDbFunc | DbXxx 扩展 | SixnetFieldFormatterNames | SQL Server |
|--------------|-----------|---------------------------|------------|
| `Max(x)` | `x.DbMax()` | `MAX` | `MAX(x)` |
| `Min(x)` | `x.DbMin()` | `MIN` | `MIN(x)` |
| `Avg(x)` | `x.DbAvg()` | `AVG` | `AVG(x)` |
| `Count(x)` | `x.DbCount()` | `COUNT` | `COUNT(x)` |
| `Sum(x)` | `x.DbSum()` | `SUM` | `SUM(x)` |
| `Distinct(x)` | `x.DbDistinct()` | `DISTINCT` | `DISTINCT x` |
| `IsNull(x)` | `x.DbIsNull()` | `IS_NULL` | `x IS NULL` |
| `NotNull(x)` | `x.DbNotNull()` | `NOT_NULL` | `x IS NOT NULL` |
| `JsonValue(x, path)` | `x.DbJsonValue(path)` | `JSON_VALUE` | `JSON_VALUE(x, path)` |
| `JsonObject(x, path)` | `x.DbJsonObject(path)` | `JSON_OBJECT` | `JSON_QUERY(x, path)` |

### 2.5 字符串输出

| SixnetDbFunc | DbXxx 扩展 | SixnetFieldFormatterNames | SQL Server |
|--------------|-----------|---------------------------|------------|
| `ToString(x, len)` | `x.DbToString(len)` | `TO_STRING` | `CAST(x AS NVARCHAR(len))` |
| `ToDateTimeString(x)` | `x.DbToDateTimeString()` | `DATE_TIME_STRING` | `CONVERT(VARCHAR(20), x, 120)` |
| `ToDateTimeWithMillisecondString(x)` | `x.DbToDateTimeWithMillisecondString()` | `DATE_TIME_WITH_MILLISECOND_STRING` | `CONVERT(VARCHAR(25), x, 121)` |
| `ToDateString(x)` | `x.DbToDateString()` | `DATE_STRING` | `CONVERT(VARCHAR(15), x, 23)` |
| `ToUSDateString(x)` | `x.DbToUSDateString()` | `US_DATE_STRING` | `CONVERT(VARCHAR(15), x, 101)` |
| `ToJapanDateString(x)` | `x.DbToJapanDateString()` | `JAPAN_DATE_STRING` | `CONVERT(VARCHAR(15), x, 111)` |

### 2.6 类型转换（System.Convert）

| C# 方法 | SixnetFieldFormatterNames | SQL Server 处理 |
|----------|---------------------------|-----------------|
| `Convert.ToInt32(x)` | `CONVERT_TO_INT` | `CAST(x AS INT)` |
| `Convert.ToInt16(x)` | `CONVERT_TO_INT_16` | `CAST(x AS SMALLINT)` |
| `Convert.ToInt64(x)` | `CONVERT_TO_INT_64` | `CAST(x AS BIGINT)` |
| `Convert.ToBoolean(x)` | `CONVERT_TO_BOOLEAN` | `CAST(x AS BIT)` |
| `Convert.ToByte(x)` | `CONVERT_TO_BYTE` | `CAST(x AS TINYINT)` |
| `Convert.ToChar(x)` | `CONVERT_TO_CHAR` | `CAST(x AS NCHAR(4000))` |
| `Convert.ToDateTime(x)` | `CONVERT_TO_DATE_TIME` | `CAST(x AS DATETIME)` |
| `Convert.ToDecimal(x)` | `CONVERT_TO_DECIMAL` | `CAST(x AS DECIMAL(20, 4))` |
| `Convert.ToDouble(x)` | `CONVERT_TO_DOUBLE` | `CAST(x AS FLOAT)` |
| `Convert.ToSByte(x)` | `CONVERT_TO_SBYTE` | `CAST(x AS SMALLINT)` |
| `Convert.ToSingle(x)` | `CONVERT_TO_SINGLE` | `CAST(x AS REAL)` |
| `Convert.ToUInt16(x)` | `CONVERT_TO_UINT_16` | `CAST(x AS INT)` |
| `Convert.ToUInt32(x)` | `CONVERT_TO_UINT_32` | `CAST(x AS INT)` |
| `Convert.ToUInt64(x)` | `CONVERT_TO_UINT_64` | `CAST(x AS BIGINT)` |

### 2.7 数学（System.Math）

| C# 方法 | SixnetFieldFormatterNames | SQL Server 处理 |
|----------|---------------------------|-----------------|
| `Math.Round(x[, digits])` | `MATH_ROUND` | `ROUND(x, digits)` |
| `Math.Abs(x)` | `MATH_ABS` | `ABS(x)` |
| `Math.Ceiling(x)` | `MATH_CEILING` | `CEILING(x)` |
| `Math.Floor(x)` | `MATH_FLOOR` | `FLOOR(x)` |
| `Math.Truncate(x)` | `MATH_TRUNCATE` | `ROUND(x, 0, 1)` |
| `Math.Sign(x)` | `MATH_SIGN` | `SIGN(x)` |
| `Math.Pow(x, y)` | `MATH_POW` | `POWER(x, y)` |
| `Math.Sqrt(x)` | `MATH_SQRT` | `SQRT(x)` |
| `Math.Exp(x)` | `MATH_EXP` | `EXP(x)` |
| `Math.Log(x[, b])` / `Log2(x)` / `Log10(x)` | `MATH_LOG` | `LOG(x, b)` |
| `Math.Cos(x)` / `Sin` / `Tan` | `MATH_COS` / `MATH_SIN` / `MATH_TAN` | `COS(x)` / `SIN(x)` / `TAN(x)` |
| `Math.Acos(x)` / `Asin` / `Atan` | `MATH_ACOS` / `MATH_ASIN` / `MATH_ATAN` | `ACOS(x)` / `ASIN(x)` / `ATAN(x)` |
| `Math.Atan2(y, x)` | `MATH_ATAN2` | `ATN2(...)` |

### 2.8 运算符

| C# 表达式 | SixnetFieldFormatterNames | SQL Server 处理 |
|-----------|---------------------------|-----------------|
| `a & b` | `AND` | `(a & b)` |
| `a \| b` | `OR` | `(a \| b)` |
| `a ^ b` | `XOR` | `(a ^ b)` |
| `~a` / `!a` | `NOT` | `(~a)` |
| `a + b` | `ADD`（数值）/ `STRING_CONCAT`（字符串） | `(a + b)` |
| `a - b` | `SUBTRACT` | `(a - b)` |
| `a * b` | `MULTIPLY` | `(a * b)` |
| `a / b` | `DIVIDE` | `(a / b)` |
| `a % b` | `MODULO` | `(a % b)` |
| `a << b` | `LEFT_SHIFT` | `(a << b)` |
| `a >> b` | `RIGHT_SHIFT` | `(a >> b)` |

## 3. 使用演示

### 3.1 三种书写方式

同一种格式化可以用三种方式书写：

```csharp
// 1. C# 系统方法：字符串转小写
var query1 = SixnetQuerier.Create<User>()
    .Where(u => u.AccountName.ToLower() == "admin");

// 2. SixnetDbFunc 静态方法：取最大值
var query2 = SixnetQuerier.Create<User>()
    .Select(u => SixnetDbFunc.Max(u.Id));

// 3. SixnetSixnetFieldExtensions 扩展方法：取最大值
var query3 = SixnetQuerier.Create<User>()
    .Select(u => u.Id.DbMax());
```

### 3.2 按分类演示

每类演示一个代表方法，同类其它方法见第 2 节表格。

**算术（`+` / `Add`）**：

```csharp
var query = SixnetQuerier.Create<User>()
    .Select(u => u.Id + 1);   // SQL: (Id + 1)
```

**字符串（`Trim` / `ToLower`）**：

```csharp
var query = SixnetQuerier.Create<User>()
    .Where(u => u.AccountName.Trim() == "admin");   // SQL: TRIM(AccountName) = 'admin'
```

**日期时间（`Year` / `AddDays`）**：

```csharp
var query = SixnetQuerier.Create<User>()
    .Where(u => u.CreateDate.Year == 2026);   // SQL: DATEPART(YEAR, CreateDate) = 2026
```

**数学（`Round`）**：

```csharp
var query = SixnetQuerier.Create<User>()
    .Select(u => Math.Round(u.Id, 2));   // SQL: ROUND(Id, 2)
```

**类型转换（`Convert.ToInt32`）**：

```csharp
var query = SixnetQuerier.Create<User>()
    .Select(u => Convert.ToInt32(u.Id));   // SQL: CAST(Id AS INT)
```

**聚合（`Max` / `DbMax` / `SixnetDbFunc.Max`）**：

```csharp
long maxId = await SixnetQuerier.Create<User>()
    .Select(u => SixnetDbFunc.Max(u.Id))   // 或 u.Id.DbMax()
    .ScalarAsync<long>().ConfigureAwait(false);   // SQL: MAX(Id)
```

**逻辑 / 位运算（`&` / `|`）**：

```csharp
var query = SixnetQuerier.Create<User>()
    .Select(u => u.AuthFailNum & 1);   // SQL: (AuthFailNum & 1)
```

### 3.3 结合正常查询

格式化直接内嵌在 `Where` / `Select` / `OrderBy` / `GroupBy` 表达式中，无需手动构造格式化设置：

```csharp
// Where：字符串转小写后比较
var q1 = SixnetQuerier.Create<User>()
    .Where(u => u.AccountName.ToLower().Contains("admin"));

// Select：投影带格式化字段
var q2 = SixnetQuerier.Create<User>()
    .Select(u => u.CreateDate.Date);

// OrderBy：按年份排序
var q3 = SixnetQuerier.Create<User>()
    .OrderBy(u => u.CreateDate.Year, true);

// GroupBy：按年份分组
var q4 = SixnetQuerier.Create<User>()
    .GroupBy(u => u.CreateDate.Year);
```

## 4. 自定义字段格式化

对于框架未内置的格式化，用 `SixnetDbFunc.DbFormat`（静态）或 `.DbFormat()`（扩展）指定自定义格式化名称，并实现、注册自定义格式化器。

### 4.1 使用 DbFormat

```csharp
// SixnetDbFunc 静态方法
var q1 = SixnetQuerier.Create<User>()
    .Select(u => SixnetDbFunc.DbFormat(u.Id, "MY_FORMATTER", 100));

// SixnetSixnetFieldExtensions 扩展方法
var q2 = SixnetQuerier.Create<User>()
    .Select(u => u.Id.DbFormat("MY_FORMATTER", 100));
```

`DbFormat<T>(value, formatterName, parameter)` 中 `formatterName` 为自定义格式化名称，`parameter` 为传给格式化器的参数。

### 4.2 实现 ISixnetFieldFormatter

自定义格式化器实现 `ISixnetFieldFormatter`：

```csharp
using Sixnet.Development.Data.Field.Formatting;

public class MyFieldFormatter : ISixnetFieldFormatter
{
    public string Format(SixnetFormatFieldContext context)
    {
        var fieldName = context.FieldName;
        var parameter = context.FormatSetting?.Parameter?.ToString();
        // 返回该字段在目标数据库的 SQL 片段
        return $"MY_FUNC({fieldName}, {parameter})";
    }
}
```

`SixnetFormatFieldContext` 提供 `FormatSetting`、`Server`、`FieldName`、`PropertyName`、`FieldLocation` 等上下文。

### 4.3 注册自定义格式化器

通过 `SixnetDataOptions.AddFieldFormatter` 注册（也可用 `Func<SixnetFormatFieldContext, string>` 委托重载）：

```csharp
options.ConfigureData(dataOptions =>
{
    // 接口方式
    dataOptions.AddFieldFormatter("MY_FORMATTER", new MyFieldFormatter());

    // 委托方式
    dataOptions.AddFieldFormatter("MY_FORMATTER2",
        context => $"MY_FUNC2({context.FieldName})");
});
```

注册后，`DbFormat(value, "MY_FORMATTER", parameter)` 中的 `MY_FORMATTER` 即会解析到 `MyFieldFormatter`。若名称未注册，会回退到数据库的默认格式化器，默认格式化器不识别该名称时会抛出异常。
