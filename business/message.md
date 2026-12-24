# 业务消息

业务消息用于在业务处理过程中发送通知、事件等消息。涉及的命名空间：`Sixnet.Development.Message`。

## 1. 发送消息

```csharp
using Sixnet.Development.Message;

// 简单发送：主题 + 数据
await SixnetMessager.SendAsync("user.updated", new
{
    UserId = 1,
    AccountName = "admin"
});

// 指定发送时机
await SixnetMessager.SendAsync("user.updated", data, SixnetMessageSendTime.Immediately);
```

`SixnetMessageSendTime` 发送时机：

| 枚举 | 值 | 说明 |
|------|-----|------|
| `Immediately` | 2 | 立即发送 |
| `WorkCompleted` | 4 | 工作单元提交后发送（默认） |

## 2. 构造消息

```csharp
var message = new SixnetMessageInfo
{
    Subject = "user.updated",          // 消息主题
    Data = new { UserId = 1 },         // 消息数据
    SendTime = SixnetMessageSendTime.WorkCompleted
};

await SixnetMessager.SendAsync(new List<SixnetMessageInfo> { message });
```

`SixnetMessageInfo` 关键成员：

| 成员 | 说明 |
|------|------|
| `Subject` | 消息主题 |
| `Data` | 消息数据 |
| `SendTime` | 发送时机 |
| `Id` / `WorkId` / `CreateDate` | 消息标识 / 所属工作单元 / 创建时间 |

> 发送时机为 `WorkCompleted` 的消息会在当前 `SixnetUnitOfWork` 事务提交后统一发送；未处于工作单元时需先初始化消息箱（框架在工作单元创建时自动 `SixnetMessager.Init()`）。

## 3. 消息模板

用 `SixnetMessager.ResolveTemplate` 解析带占位符的模板：

```csharp
var result = SixnetMessager.ResolveTemplate(
    "用户 {AccountName} 已更新",
    new Dictionary<string, string> { { "{AccountName}", "admin" } });

// result.Value 即解析后的文本
```

模板占位符与参数名匹配规则由 `SixnetMessageOptions.KeywordMatchPattern` 控制（默认 `\$.*?\$`，可用 `ConfigureMessage` 配置），参数名可通过 `GetTemplateParameters` 统一转换为模板占位符格式。

## 4. 自定义消息处理器

实现 `ISixnetMessageProvider` 并注册，接管消息的实际发送：

```csharp
public class MyMessageProvider : ISixnetMessageProvider
{
    public void Send(SixnetSendMessageParameter parameter)
    {
        // 处理 parameter.Messages
    }

    public Task SendAsync(SixnetSendMessageParameter parameter)
    {
        // 处理 parameter.Messages
        return Task.CompletedTask;
    }
}
```

注册（框架按约定自动注册 `ISixnetMessageProvider` 实现；未注册时回退到内置 `SixnetDefaultMessageProvider`）：

```csharp
options.ConfigureService(svc =>
{
    svc.AddSingleton<ISixnetMessageProvider, MyMessageProvider>();
});
```
