# 邮件发送

邮件发送由 `Sixnet.Net.Email` 提供，`SixnetEmailer` 是发送入口，`ISixnetEmailProvider` 是发送后端（默认 SMTP）。涉及的命名空间：`Sixnet.Net.Email`。

## 1. 邮件发送配置

### 代码配置

```csharp
using Sixnet.Net.Email;

options.ConfigureEmail(emailOptions =>
{
    emailOptions.Account = new SixnetEmailAccount
    {
        SendPersonName = "发件人",
        SendEmailAddress = "sender@example.com",
        UserName = "sender@example.com",
        SmtpAddress = "smtp.example.com",
        Password = "<你的密码>",
        Port = "587",
        EnableSsl = true
    };
    emailOptions.UseSameAccount = true;
});
```

`SixnetEmailOptions` 配置项：

| 配置项 | 说明 |
|--------|------|
| `Account` | 邮件账号（`SixnetEmailAccount`） |
| `UseSameAccount` | 是否使用同一账号（默认 `true`） |
| `GetEmailAccount` | 按邮件选择账号（`Func<SixnetEmailInfo, SixnetEmailAccount>`） |
| `SendCallback` | 发送结果回调 |

`SixnetEmailAccount` 字段：`SendPersonName`、`SendEmailAddress`、`UserName`、`SmtpAddress`、`Password`、`Port`、`EnableSsl`。

### 配置文件

在 `appsettings.json` 的 `Sixnet:Email` 节配置：

```json
{
  "Sixnet": {
    "Email": {
      "UseSameAccount": true,
      "Account": {
        "SendPersonName": "发件人",
        "SendEmailAddress": "sender@example.com",
        "UserName": "sender@example.com",
        "SmtpAddress": "smtp.example.com",
        "Password": "<你的密码>",
        "Port": "587",
        "EnableSsl": true
      }
    }
  }
}
```

## 2. 邮件发送

### 2.1 简单发送

```csharp
using Sixnet.Net.Email;

var result = await SixnetEmailer.SendAsync("邮件标题", "邮件正文", "user@example.com");
```

### 2.2 完整邮件信息发送

```csharp
var email = new SixnetEmailInfo
{
    Subject = "主题",
    Title = "标题",
    Content = "<p>邮件正文</p>",
    Emails = new List<string> { "user@example.com" },
    BodyIsHtml = true
};

var results = await SixnetEmailer.SendAsync(new List<SixnetEmailInfo> { email });
```

### 2.3 指定账号发送

```csharp
var account = new SixnetEmailAccount
{
    SendPersonName = "发件人",
    SendEmailAddress = "sender@example.com",
    SmtpAddress = "smtp.example.com",
    UserName = "sender@example.com",
    Password = "<你的密码>",
    Port = "587",
    EnableSsl = true
};

var result = await SixnetEmailer.SendAsync(account, "标题", "正文", "user@example.com");
```

`SixnetEmailer.Send` 重载：按 `SixnetEmailInfo` 集合 / 简化参数（subject/title/content/addresses）/ 指定 `SixnetEmailAccount`，均含 `SendAsync` 异步版本。

`SixnetSendEmailResult` 返回：`Success`、`Message`、`Exception`、`EmailInfo`、`EmailAccount`。

## 3. 自定义和注册 Provider

实现 `ISixnetEmailProvider`：

```csharp
public class MyEmailProvider : ISixnetEmailProvider
{
    public List<SixnetSendEmailResult> Send(SixnetEmailAccount account, IEnumerable<SixnetEmailInfo> emails)
    {
        // 发送逻辑
        return new List<SixnetSendEmailResult>();
    }

    public Task<List<SixnetSendEmailResult>> SendAsync(SixnetEmailAccount account, IEnumerable<SixnetEmailInfo> emails)
    {
        return Task.FromResult(Send(account, emails));
    }
}
```

注册（框架默认 `SixnetDefaultEmailProvider`，自定义时注册 `ISixnetEmailProvider`）：

```csharp
options.ConfigureService(svc =>
{
    svc.AddSingleton<ISixnetEmailProvider, MyEmailProvider>();
});
```
