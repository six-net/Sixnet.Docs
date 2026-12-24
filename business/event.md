# 业务事件

业务事件用于在业务动作发生后触发解耦的处理逻辑。涉及的命名空间：`Sixnet.Development.Events`。

## 1. 定义事件

业务事件继承 `SixnetBaseEvent`（实现 `ISixnetEvent`）：

```csharp
using Sixnet.Development.Events;
using SixnetDev.Module.Entities.Sys;

public class UserUpdatedEvent : SixnetBaseEvent
{
    /// <summary>原始用户</summary>
    public User OldUser { get; set; }

    /// <summary>新用户</summary>
    public User NewUser { get; set; }
}
```

`ISixnetEvent` 含 `Id`、`CreateDate`（由 `SixnetBaseEvent` 自动生成）。

## 2. 发布事件

```csharp
await SixnetEventBus.PublishAsync(new UserUpdatedEvent
{
    NewUser = user,
    OldUser = oldUser
});
```

`SixnetEventBus` 发布方法：

| 方法 | 说明 |
|------|------|
| `PublishAsync(ISixnetEvent)` / `Publish(ISixnetEvent)` | 发布单个事件 |
| `PublishAsync(IEnumerable<ISixnetEvent>)` | 批量发布 |

## 3. 订阅事件

### 方式一：特性订阅（推荐）

用 `[SixnetEventHandler<TEvent>]` 标注处理类或处理方法：

```csharp
// 标注在类上
[SixnetEventHandler<UserUpdatedEvent>(async: true)]
public class UserUpdatedEventHandler : ISixnetEventHandler
{
    public SixnetEventHandlerOptions Options { get; set; }

    public Task Handle(ISixnetEvent eventData, CancellationToken cancellationToken)
    {
        var userEvent = eventData as UserUpdatedEvent;
        // 处理逻辑
        return Task.CompletedTask;
    }
}

// 标注在方法上
[SixnetEventHandler<UserUpdatedEvent>(async: true)]
public Task OnUserUpdatedAsync(UserUpdatedEvent userEvent)
{
    // 处理逻辑
    return Task.CompletedTask;
}
```

`SixnetEventHandlerAttribute<TEvent>(bool async, SixnetEventTriggerTime triggerTime)`：

| 参数 | 说明 |
|------|------|
| `async` | 是否异步处理 |
| `triggerTime` | 触发时机：`Immediately`（立即，默认）/ `WorkCompleted`（工作单元提交后） |

### 方式二：代码订阅

```csharp
// 订阅指定事件
SixnetEventBus.Subscribe<UserUpdatedEvent>(userEvent =>
{
    // 处理逻辑
});

// 订阅指定实体的全部事件
SixnetEventBus.SubscribeModelAll<User>(e =>
{
    // 处理逻辑
});

// 订阅指定实体的指定事件
SixnetEventBus.SubscribeModel<User, UserUpdatedEvent>(userEvent =>
{
    // 处理逻辑
});
```

## 4. 事件处理选项

`SixnetEventHandlerOptions`：

| 属性 | 说明 |
|------|------|
| `Async` | 是否异步 |
| `TriggerTime` | 触发时机（`Immediately` / `WorkCompleted`） |

> `WorkCompleted` 时机的事件会在 `SixnetUnitOfWork` 事务提交后触发，适合需要保证数据已落库的场景。
