# 对象映射

对象映射用于在实体、DTO、请求/响应模型之间转换。Sixnet 封装 AutoMapper，提供 `SixnetMapper.ConfigureMap` 配置映射、`SixnetMapper.MapTo` 及 `SixnetObjectExtensions.MapTo` 扩展执行映射。涉及的命名空间：`Sixnet.Mapper`。

## 1. 映射配置

`SixnetMapper.ConfigureMap(Action<IMapperConfigurationExpression>)` 用于配置映射，配置语法遵循 AutoMapper（`CreateMap` / `ForMember` / `ReverseMap` 等）：

```csharp
using Sixnet.Mapper;

SixnetMapper.ConfigureMap(config =>
{
    config.CreateMap<User, UserDto>()
        .ForMember(d => d.Name, opt => opt.MapFrom(s => s.PersonName));

    config.CreateMap<UserDto, User>()
        .ForMember(d => d.PersonName, opt => opt.MapFrom(s => s.Name));
});
```

- 可多次调用 `ConfigureMap`，配置会累积，在 `SixnetMapper.BuildMapper()` 时统一生效。
- `IMapperConfigurationExpression` 为 AutoMapper 配置接口，`CreateMap<TSource, TDestination>()` 后可用 `ForMember`、`ForCtorParam`、`ReverseMap` 等链式配置。

## 2. 映射执行

```csharp
// 泛型
UserDto dto = SixnetMapper.MapTo<UserDto>(user);

// 按运行时类型
object dto2 = SixnetMapper.MapTo(typeof(UserDto), user);

// 异步（带关联数据加载）
UserDto dto3 = await SixnetMapper.MapToAsync<UserDto>(user).ConfigureAwait(false);
```

`SixnetMapper` 关键成员：

| 成员 | 说明 |
|------|------|
| `ConfigureMap(Action<IMapperConfigurationExpression>)` | 累积映射配置 |
| `BuildMapper()` | 构建当前映射器 |
| `Current` | 当前 `ISixnetMapper` |
| `SetMapper(ISixnetMapper)` | 设置自定义映射器 |
| `MapTo<TTarget>(object source)` | 泛型映射 |
| `MapTo<TTarget>(object source, ISixnetAssociationLoadable)` / `(params string[])` | 映射 + 加载关联数据 |
| `MapToAsync<TTarget>(...)` | 异步映射 |
| `MapTo(Type targetType, object source)` | 按类型映射 |

`ISixnetMapper` 契约：

```csharp
public interface ISixnetMapper
{
    TDestination MapTo<TDestination>(object sourceObject);
    object MapTo(Type destinationType, object source);
}
```

## 3. 扩展方法

`SixnetObjectExtensions`（位于 `System` 命名空间，无需额外 using）为 `object` 提供 `MapTo` / `MapToAsync` 扩展，内部调用 `SixnetMapper.MapTo` 并在需要时自动加载关联数据：

```csharp
// 基本映射
var dto = user.MapTo<UserDto>();

// 映射并加载关联数据（ISixnetAssociationLoadable）
var dto2 = await user.MapToAsync<UserDto>(filter).ConfigureAwait(false);

// 映射并加载关联数据（按属性名）
var dto3 = await user.MapToAsync<UserDto>(nameof(UserDto.Address)).ConfigureAwait(false);
```

扩展方法重载（`SixnetObjectExtensions`）：

| 方法 | 说明 |
|------|------|
| `MapTo<TTarget>(this object)` | 基本映射 |
| `MapTo<TTarget>(this object, ISixnetAssociationLoadable)` | 映射 + 关联加载 |
| `MapTo<TTarget>(this object, params string[] needLoadedPropertyNames)` | 映射 + 按属性名关联加载 |
| `MapToAsync<TTarget>(...)` | 异步版本 |

关联数据加载详见 [加载关联数据](business/association.md)。

## 4. 自定义映射器

实现 `ISixnetMapper` / `ISixnetMapperBuilder` 并通过 `SetMapper` 或 `SixnetApplicationOptions.MapperBuilder` 替换默认映射器：

```csharp
public class MyMapper : ISixnetMapper
{
    public TDestination MapTo<TDestination>(object sourceObject) { ... }
    public object MapTo(Type destinationType, object source) { ... }
}

// 方式一：直接设置
SixnetMapper.SetMapper(new MyMapper());

// 方式二：配置自定义构建器
options.ConfigureApp(appOptions =>
{
    appOptions.MapperBuilder = new MyMapperBuilder();
});
```

## 5. 约定映射的关系

框架默认使用 `ConventionMapperBuilder`（见 [初始化约定](conventions.md)），按命名约定自动建立 `实体 ↔ 领域模型 ↔ Dto ↔ Request/Response/ViewModel` 的映射。`SixnetMapper.ConfigureMap` 是在约定映射基础上的**补充/覆盖**，用于处理约定无法覆盖的字段映射。
