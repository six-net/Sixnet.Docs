# Sixnet介绍

> 简单易用的 .NET 快速开发框架

Sixnet 是一款面向企业应用的 .NET 开发框架，提供数据访问、业务服务、认证授权、缓存、消息、日志、本地化、文件、加密等一整套能力，支持 Web、桌面、控制台等多种宿主形态，帮助开发者快速搭建业务系统。

## 项目地址

[Github: https://github.com/six-net](https://github.com/six-net)</br>
[Gitee: https://gitee.com/six-net](https://gitee.com/six-net)

## 引用的框架

| 框架 | 说明 |
|------|------|
| Dapper | ORM 框架，提供对数据库的访问操作（框架内置封装） |
| System.Text.Json | 提供对数据对象的 JSON 序列化操作 |
| AutoMapper | 提供对象映射转换（框架内置封装） |
| Microsoft.IdentityModel.JsonWebTokens | 提供 JWT Token 生成与校验 |
| StackExchange.Redis | 提供 Redis 访问 |
| NSwag.AspNetCore | 提供 Swagger/OpenAPI 文档 |
| Asp.Versioning | 提供 API 版本管理 |
| Microsoft.Extensions.* | 提供依赖注入、配置、日志、本地化、宿主等基础设施 |

## 支持的数据库

| 数据库 | Provider 组件 |
|--------|---------------|
| SQL Server 2012+ | `Sixnet.Database.SqlServer` |
| MySQL 8.0+ | `Sixnet.Database.MySQL`（MySql.Data）、`Sixnet.Database.MySqlConnector`（MySqlConnector） |
| Oracle | `Sixnet.Database.Oracle` |
| PostgreSQL | `Sixnet.Database.PostgreSQL` |
| SQLite | `Sixnet.Database.SQLite` |
| 达梦（DaMeng） | `Sixnet.Database.DaMeng` |
| 人大金仓（Kingbase） | `Sixnet.Database.Kingbase` |

> 数据库 provider 需在宿主启动时通过 `ConfigureData` 中的 `AddDatabaseProvider` 显式注册，仅添加组件引用不会生效。

## 项目组件介绍

| 项目 | 说明 |
|------|------|
| `Sixnet` | 框架核心基础库（数据、实体、业务、缓存抽象、验证、本地化、加密等） |
| `Sixnet.Web` | 提供对 ASP.NET Core 应用的配置和扩展（MVC、认证授权、Swagger、路由等） |
| `Sixnet.Cache.Redis` | 提供基于 Redis 的缓存实现 |
| `Sixnet.Logging.Serilog` | 提供 Serilog 日志集成 |
| `Sixnet.Database.SqlServer` | 提供对 SQL Server 数据库的访问 |
| `Sixnet.Database.MySQL` | 提供对 MySQL 数据库的访问（基于 MySql.Data） |
| `Sixnet.Database.MySqlConnector` | 提供对 MySQL 数据库的访问（基于 MySqlConnector） |
| `Sixnet.Database.Oracle` | 提供对 Oracle 数据库的访问 |
| `Sixnet.Database.PostgreSQL` | 提供对 PostgreSQL 数据库的访问 |
| `Sixnet.Database.SQLite` | 提供对 SQLite 数据库的访问 |
| `Sixnet.Database.DaMeng` | 提供对达梦数据库的访问 |
| `Sixnet.Database.Kingbase` | 提供对人大金仓数据库的访问 |

## 主要功能

### 快速开始与配置

- [快速开始](quick-start.md)：创建项目并使用 Sixnet 初始化（Web API / 桌面 / 控制台三种宿主）。
- [配置选项](configure-options.md)：`SixnetOptions`、`SixnetWebOptions` 及各业务功能配置项与配置方式（代码 / 配置文件）。
- [约定配置](conventions.md)：基于命名约定的依赖注入自动注册与对象映射自动注册。

### 数据操作

- 数据库配置、实体类配置：数据库 provider 注册、连接配置、实体类与字段特性。
- 数据查询：基本查询、分页查询、联表查询、高级查询（子查询、树形查询、集合运算等）。
- 字段格式化：把 C# 表达式转换为数据库函数（`SixnetDbFunc`、`SixnetFieldFormatterNames` 等）。
- 数据写入：新增、修改、删除数据；数据分表；数据拦截（默认填充创建/更新用户、时间、版本等）。
- 仓储模式、数据库事务（`ISixnetDataClient`、`SixnetUnitOfWork`）等。

详见 [数据操作](data/data-introduction.md)。

### 业务操作

- 业务服务：查询服务（Query）与命令服务（Command）的实现与使用。
- 关联数据加载、对象映射、数据验证、版本化数据表。
- 业务事件（定义、发布、订阅、处理）、业务消息（发送）。
- 缓存操作、抛出异常、会话上下文（`SixnetSessionContext`）。

详见 [业务操作](business/introduction.md)。

### 工具组件

- 文件上传与访问、本地化、日志记录、消息队列（含进程内队列）、邮件发送、短信发送。
- 加密算法（AES / MD5 / RSA）、JSON 序列化（自定义 Converter 与命名策略）。
- 分布式锁、编码与 ID 生成（含 JWT Token 生成与校验）、反射/正则/跟踪开关/布隆过滤器/数据选取等其它工具。

详见 [工具组件](component/component-introduction.md)。

## 联系方式

[Github](https://github.com/lidingbin)<br/>
Email: lidingbin@live.com
