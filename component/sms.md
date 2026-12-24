# 短信发送

短信发送由 `Sixnet.Net.Sms` 提供，`SixnetSms` 是发送入口，`ISixnetSmsProvider` 是发送后端。涉及的命名空间：`Sixnet.Net.Sms`。

## 1. 短信发送配置

### 代码配置

```csharp
using Sixnet.Net.Sms;

options.ConfigureSms(smsOptions =>
{
    smsOptions.Account = new SmsAccount
    {
        AccountName = "账号",
        Password = "<你的密码>",
        Sign = "签名"
    };
    smsOptions.UseSameAccount = true;
});
```

`SixnetSmsOptions` 配置项：

| 配置项 | 说明 |
|--------|------|
| `Account` | 短信账号（`SmsAccount`） |
| `UseSameAccount` | 是否使用同一账号（默认 `true`） |
| `GetSmsAccount` | 按参数选择账号（`Func<SmsParameter, SmsAccount>`） |
| `SendCallback` | 发送结果回调 |

`SmsAccount` 字段：`AccountName`、`Password`、`Sign`、`ConfigItems`。

### 配置文件

在 `appsettings.json` 的 `Sixnet:Sms` 节配置：

```json
{
  "Sixnet": {
    "Sms": {
      "UseSameAccount": true,
      "Account": {
        "AccountName": "账号",
        "Password": "<你的密码>",
        "Sign": "签名"
      }
    }
  }
}
```

## 2. 短信发送

### 2.1 简单发送

```csharp
using Sixnet.Net.Sms;

var result = await SixnetSms.SendAsync("验证码 123456", null, "13800000000");
```

### 2.2 带标签 / 主题发送

```csharp
var result = await SixnetSms.SendAsync("验证", "您的验证码是 {Code}", new { Code = "123456" }, "13800000000");
```

### 2.3 完整参数发送

```csharp
var parameter = new SendSmsParameter
{
    Mobiles = new List<string> { "13800000000" },
    Content = "您的验证码是 123456",
    Tag = "verify"
};

var result = await SixnetSms.SendAsync(parameter);
```

`SendSmsParameter` 字段：`Mobiles`、`Content`、`Subject`、`Tag`、`Properties`、`ContentFormat`、`CallbackInfo`、`Subcode`、`SendTime`。

`SendSmsResult` 返回：`Success`、`MessageId`、`BizId`、`FailMobiles`、`Code`、`Description` 等（继承 `SmsResult`）。

### 2.4 其它方法

| 方法 | 说明 |
|------|------|
| `Receive(ReceiveSmsParameter)` | 接收短信 |
| `GetSmsReport(GetSmsReportParameter)` | 获取发送报告 |
| `QueryBalance(QueryBalanceParameter)` | 查询余额 |
| `CheckBlack(CheckBlackParameter)` | 检查黑名单 |
| `CheckKeyword(CheckKeywordParameter)` | 检查关键字 |

以上方法均含指定 `SmsAccount` 重载与 `…Async` 异步版本。

## 3. 实现Provider

`SixnetSms` 默认无内置 provider，需实现并注册 `ISixnetSmsProvider`：

```csharp
public class MySmsProvider : ISixnetSmsProvider
{
    public SendSmsResult Send(SmsAccount account, SendSmsParameter parameter)
    {
        // 发送逻辑
        return SmsResult.SendSuccess<SendSmsResult>();
    }

    public Task<SendSmsResult> SendAsync(SmsAccount account, SendSmsParameter parameter)
    {
        return Task.FromResult(Send(account, parameter));
    }

    // 实现 Receive / GetSmsReport / QueryBalance / CheckBlack / CheckKeyword（各含同步/异步）
}
```

注册：

```csharp
options.ConfigureService(svc =>
{
    svc.AddSingleton<ISixnetSmsProvider, MySmsProvider>();
});
```
