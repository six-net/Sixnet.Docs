# 初始化约定配置

框架在应用启动时按**命名约定**自动完成两类注册，开发者通常无需手写 DI 注册或映射配置：

- **依赖注入自动注册**：扫描约定类型，自动注册服务。
- **对象映射自动注册**：按命名约定自动注册对象映射。

## 1. 约定类型发现

扫描的约定类型来源为：

- 入口程序集的类型；
- 匹配 `SixnetApplicationOptions.FileMatchOptions` 的 DLL 程序集类型。

约定文件匹配默认使用 `SixnetFileMatchPattern.Convention`，即文件名包含 `.Modules.` 或 `.Module.` 的程序集会被纳入扫描（如 `SixnetTest.Module.dll`）。

## 2. 依赖注入自动注册

非接口、非抽象且**类型全名以 `Service` / `Business` / `Repository` 结尾**（忽略大小写）的类型，取该类型「直接实现且非基类接口」的接口, 自动注册。

```csharp
// 命名约定：类名以 Service 结尾，自动按实现的接口注册
public interface IUserQueryService { ... }

public class UserQueryService : SixnetBaseQueryService<User>, IUserQueryService
{
    // 框架自动注册：IUserQueryService -> UserQueryService
}
```

| 约定后缀 | 说明 |
|----------|------|
| `Service` | 应用服务 |
| `Business` | 业务服务 |
| `Repository` | 仓储 |

注册的生命周期为 **Singleton**；该注册受 `SixnetApplicationOptions.RegisterDefaultService` 控制（默认 `true`）。


## 3. 对象映射自动注册

对每个 `ISixnetMappable` 约定类型按命名约定建立映射。

### 3.1 命名约定

取类型基础名（去掉 `Entity`、`Parameter` 后缀），按同名规则匹配：

| 命名 | 角色 |
|------|------|
| `XxxEntity` / `Xxx` | 实体 / 领域模型 |
| `XxxParameter` | 参数模型 |
| `XxxDto` | 数据传输对象 |
| `XxxRequest` | 请求模型 |
| `XxxResponse` | 响应模型 |
| `XxxViewModel` | 视图模型 |

### 3.2 自动建立的映射

以 `User` 为例，若有相关类型，框架自动建立如下映射：

| 映射 | 方向 |
|------|------|
| `User ↔ UserDto` | 双向 |
| `SaveUserDto ↔ SaveUserParameter` | 双向 |
| `UserRequest → UserDto` | 单向 |
| `UserDto → UserResponse` | 单向 |
| `UserDto ↔ UserViewModel` | 双向 |

```csharp
// 借助约定映射，无需手写 CreateMap
var userDto = user.MapTo<UserDto>();                 // 实体 -> DTO
var user = userDto.MapTo<User>();                    // DTO -> 实体
```

> 只有实现 `ISixnetMappable` 的类型才会参与约定映射。实体基类已实现该接口，DTO/Request/Response 等模型需实现 `ISixnetMappable`（或按约定命名并由实体类型驱动）。

## 4. 配置开关

相关开关位于 `SixnetApplicationOptions`（见 [配置选项](configure-options.md)）：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `RegisterDefaultService` | `true` | 是否按命名约定自动注册服务（Singleton） |
| `MapperBuilder` | `ConventionMapperBuilder` | 对象映射构建器（约定映射） |
| `FileMatchOptions` | 新建实例 | 约定程序集文件匹配选项 |

```csharp
options.ConfigureApp(appOptions =>
{
    appOptions.RegisterDefaultService = false;   // 关闭约定服务自动注册
    appOptions.MapperBuilder = new ConventionMapperBuilder(config => { });   // 自定义映射
});
```
