# 高级查询

除基础查询外，Sixnet 还支持子查询、树形查询、集合运算、临时表与原始 SQL。涉及的命名空间：`Sixnet.Development.Data`、`Sixnet.Development.Data.Client`、`Sixnet.Development.Queryable`。

## 1. 子查询

子查询可作为条件或数据源使用：

```csharp
using var client = SixnetDataManager.GetClient(autoOpen: true);

// 子查询作为条件：查询角色为启用的用户
var roleIds = SixnetQuerier.Create<Role>()
    .Where(r => r.Status == RoleStatus.Enable)
    .Select(SixnetDataField.Create(nameof(Role.Id), typeof(Role)));

var query = SixnetQuerier.Create<User>()
    .Where(u => roleIds.Contains(u.Id));   // 用户 Id 在子查询结果中

List<User> users = await client.QueryAsync<User>(query).ConfigureAwait(false);
```

`ISixnetQueryable` 提供 `Contains` / `NotContains` / `Equal` / `NotEqual` / `GreaterThan` / `LessThan` 等条件比较方法，可接收子查询。

## 2. 树形查询 Tree

对「父 Id」结构的表（如地区 `Region.ParentId`）用 `Tree` 做树形递归查询：

```csharp
// 按字段对象
var query = SixnetQuerier.Create<Region>()
    .Tree(
        dataField:   SixnetDataField.Create(nameof(Region.Id), typeof(Region)),
        parentField: SixnetDataField.Create(nameof(Region.ParentId), typeof(Region)),
        direction:   SixnetTreeMatchingDirection.Down);   // Down: 向下递归子级

// 按表达式（泛型重载）
var query2 = SixnetQuerier.Create<Region>()
    .Tree(r => r.Id, r => r.ParentId, SixnetTreeMatchingDirection.Down);

List<Region> regions = await client.QueryAsync<Region>(query).ConfigureAwait(false);
```

`SixnetTreeMatchingDirection` 支持 `Down`（向下）/ `Up`（向上）等方向。

## 3. 集合运算 Union / UnionAll / Except / Intersect

```csharp
var q1 = SixnetQuerier.Create<User>().Where(u => u.Status == UserStatus.Running);
var q2 = SixnetQuerier.Create<User>().Where(u => u.Super == true);

var union = q1.Union(q2);          // 去重并集
var unionAll = q1.UnionAll(q2);    // 不去重并集
var except = q1.Except(q2);        // 差集
var intersect = q1.Intersect(q2);  // 交集

// 泛型重载：按表达式追加集合
var union2 = q1.Union<User>(u => u.Super == true);
var unionAll2 = q1.UnionAll<User>(u => u.Super == true);
var except2 = q1.Except<User>(u => u.Super == true);
var intersect2 = q1.Intersect<User>(u => u.Super == true);
```

`Union` / `UnionAll` / `Except` / `Intersect` 均提供 `ISixnetQueryable` 参数版本与 `Union<TTarget>(Expression<Func<TTarget,bool>>)` 表达式版本。

## 4. 数据源 / 临时表

把一个查询结果作为另一个查询的数据源，或转为临时表：

```csharp
var subQuery = SixnetQuerier.Create<User>()
    .Where(u => u.Status == UserStatus.Running)
    .AsSource();          // 作为数据源（子查询）

var outer = SixnetQuerier.Create<User>().From(subQuery);

// 转临时表
var temp = SixnetQuerier.Create<User>()
    .Where(u => u.Status == UserStatus.Running)
    .AsTempTable();
```

把内存集合转成临时表参与查询：

```csharp
var ids = new List<long> { 1, 2, 3 };
var query = SixnetQuerier.FromDatas(ids);
```

## 5. 执行SQL脚本

需要原生 SQL 时用 `SetScript`，或直接调用 `client.Execute` / `client.Query`：

```csharp
// 通过查询对象
var query = SixnetQuerier.Create<User>()
    .SetScript("SELECT * FROM Sys_User WHERE Status = @status",
        SixnetDataScriptType.Text,
        new { status = 1 });

// 通过数据客户端直接执行脚本
List<User> users = await client.QueryAsync<User>(
    "SELECT * FROM Sys_User WHERE Status = @status",
    new { status = 1 }).ConfigureAwait(false);
```
