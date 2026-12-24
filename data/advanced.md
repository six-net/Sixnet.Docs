# 其它数据操作

本节介绍数据操作的数据事件、批量操作等进阶能力。涉及的命名空间：`Sixnet.Development.Events`、`Sixnet.Development.Events.Data`。

## 1. 数据操作事件

数据库操作会触发一系列数据事件，可订阅以实现审计、级联等逻辑：

| 事件 | 触发时机 |
|------|----------|
| `SixnetAddingDataEvent` / `SixnetAddedDataEvent` | 新增前 / 后 |
| `SixnetUpdatingDataEvent` / `SixnetUpdatedDataEvent` | 更新前 / 后 |
| `SixnetDeletingDataEvent` / `SixnetDeletedDataEvent` | 删除前 / 后 |
| `SixnetCheckingDataEvent` / `SixnetCheckedDataEvent` | 校验前 / 后 |
| `SixnetQueryingDataEvent` / `SixnetQueriedDataEvent` | 查询前 / 后 |
| `SixnetGettingValueEvent` / `SixnetGotValueEvent` | 读取值前 / 后 |
| `SixnetCascadingDeletingDataEvent` | 级联删除 |

用 `[SixnetEventHandler<TEvent>]` 特性订阅：

```csharp
[SixnetEventHandler<SixnetAddedDataEvent>(async: false)]
public class UserAddedEventHandler : ISixnetEventHandler<SixnetAddedDataEvent>
{
    public Task HandleAsync(SixnetAddedDataEvent dataEvent)
    {
        // 处理新增后逻辑
        return Task.CompletedTask;
    }
}
```

也可在方法上标注特性订阅：

```csharp
[SixnetEventHandler<SixnetUpdatedDataEvent>(async: true)]
public Task OnUserUpdatedAsync(SixnetUpdatedDataEvent dataEvent)
{
    // ...
    return Task.CompletedTask;
}
```

`SixnetEventHandlerAttribute<TEvent>(bool async, SixnetEventTriggerTime triggerTime)` 的两个参数分别控制是否异步、触发时机（`Immediately` 立即 / `BeforeCommit` 提交前等）。

## 2. 批量操作

批量写入用集合重载（`Insert` / `Delete` 的 `IEnumerable<T>` 版本），大数据量用 `BulkInsert`（见 [新增数据](insert.md)），批量更新用 `SixnetFieldsAssignment` + 查询对象。
