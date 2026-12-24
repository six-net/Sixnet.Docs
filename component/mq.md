# 消息队列

消息队列由 `Sixnet.MQ` 提供对三方消息队列（如 RabbitMQ、Kafka）的抽象封装，`Sixnet.MQ.Internal` 提供本地进程内队列实现。涉及的命名空间：`Sixnet.MQ`、`Sixnet.MQ.Internal`。

## 1. 消息队列配置

### 代码配置

```csharp
using Sixnet.MQ;

options.ConfigureMessageQueue(mqOptions =>
{
    // 注册消息队列 provider
    mqOptions.AddProvider(SixnetMessageQueueType.RabbmitMQ, rabbitMqProvider);

    // 默认端点
    mqOptions.Endpoint = new SixnetMessageQueueEndpoint
    {
        Server = new SixnetMessageQueueServer
        {
            Name = "main",
            Type = SixnetMessageQueueType.RabbmitMQ,
            Host = "127.0.0.1",
            Port = 5672,
            UserName = "guest",
            Password = "<你的密码>"
        },
        QueueNames = new List<string> { "order" }
    };

    // 注册主题处理器（进程内队列按 Topic 分发）
    mqOptions.AddHandler("order.created", message =>
    {
        // 处理消息
        return true;
    });
});
```

`SixnetMessageQueueOptions` 配置项：

| 配置项 | 说明 |
|--------|------|
| `Endpoint` | 默认消息队列端点（`SixnetMessageQueueEndpoint`） |
| `GetMessageQueueEndpoint` | 按消息选择端点 |
| `AutoConsumeInternalQueue` | 是否自动消费内部队列（默认 `true`） |
| `AutoCreateInternalQueue` | 是否自动创建内部队列（默认 `true`） |
| `EnableDefaultDomainMessageInternalQueue` | 是否启用默认领域消息内部队列 |
| `MandatoryCallback` | 强制回调 |
| `AddProvider(SixnetMessageQueueType, ISixnetMessageQueueProvider)` | 注册队列 provider |
| `AddHandler(string topic, handler)` | 注册主题处理器 |

### 配置文件

在 `appsettings.json` 的 `Sixnet:MessageQueue` 节配置：

```json
{
  "Sixnet": {
    "MessageQueue": {
      "AutoConsumeInternalQueue": true,
      "AutoCreateInternalQueue": true
    }
  }
}
```

> provider 实例需通过代码 `AddProvider` 注册，无法用 JSON 配置。

## 2. 发送消息

```csharp
using Sixnet.MQ;

var message = new SixnetQueueMessage
{
    Id = Guid.NewGuid().ToString(),
    Topic = "order.created",
    Content = "订单数据",
    Persistent = true
};

await SixnetMQ.EnqueueAsync(message);
```

## 3. 消费消息

```csharp
await SixnetMQ.ConsumeAsync(new SixnetConsumeParameter
{
    Server = new SixnetMessageQueueServer
    {
        Name = "main",
        Type = SixnetMessageQueueType.RabbmitMQ
    },
    Queues = new List<SixnetConsumeQueueEntry>
    {
        new SixnetConsumeQueueEntry
        {
            QueueName = "order",
            Count = 1,
            MessageHandler = content =>
            {
                // 处理消息内容
                return true;
            }
        }
    }
});
```

## 4. 中断消费

```csharp
await SixnetMQ.AbortConsumeAsync(new SixnetAbortConsumeParameter
{
    Server = new SixnetMessageQueueServer { Name = "main", Type = SixnetMessageQueueType.RabbmitMQ },
    QueueNames = new List<string> { "order" }
});
```

## 5. 添加队列

```csharp
await SixnetMQ.AddQueueAsync(new SixnetAddQueueParameter
{
    Server = new SixnetMessageQueueServer { Name = "main", Type = SixnetMessageQueueType.RabbmitMQ },
    Queues = new List<SixnetQueueInfo>
    {
        new SixnetQueueInfo { Name = "order" }
    }
});
```

## 6. 删除队列

```csharp
await SixnetMQ.DeleteQueueAsync(new SixnetDeleteQueueParameter
{
    Server = new SixnetMessageQueueServer { Name = "main", Type = SixnetMessageQueueType.RabbmitMQ },
    QueueNames = new List<string> { "order" },
    Scope = SixnetQueueScope.Queues
});
```

## 7. 进程内队列

进程内队列由 `Sixnet.MQ.Internal` 提供，基于 `Channel` 实现，无需外部消息中间件：

- `SixnetInternalQueue`：`Create(name)`、`Enqueue(...)`、`Consume(count)`、`AbortConsume()`、`Release()`。
- `SixnetInternalQueueManager`：管理内部队列（`AddQueue`、`DeleteQueue`、`Consume`、`AbortConsume` 等）。
- `SixnetMessageQueueType.Internal` 的 provider 为 `SixnetInternalMessageQueueProvider`。

进程内队列的消费按消息 `Topic` 分发到 `SixnetMessageQueueOptions.AddHandler` 注册的处理器：

```csharp
// 配置主题处理器
options.ConfigureMessageQueue(mqOptions =>
{
    mqOptions.AddHandler("order.created", async message =>
    {
        // 处理消息
        return true;
    });
});

// 发送消息到内部队列
await SixnetMQ.EnqueueAsync(new SixnetQueueMessage
{
    Topic = "order.created",
    Content = "订单数据"
});
```

`AutoConsumeInternalQueue`（默认 `true`）开启后，内部队列自动创建并消费；`AutoCreateInternalQueue` 控制是否自动创建。
