# Beta · 火车乘员管理系统

[English](README.en.md)

传统 Java Web 管理系统，包含乘客、车厢等级和乘车记录等业务模块。页面标题为“火车乘员管理系统”，后端采用 Spring MVC、MyBatis 与 Servlet，前端使用 JSP。

## 功能

- 登录、退出与密码修改入口。
- 乘客基本资料、车厢及车次相关信息的查询和维护。
- 等级、速度、驾驶员、收费等记录的查询、分页、新增、修改与删除。
- 通过 JSP 管理界面访问业务功能。

## 项目结构

| 路径 | 说明 |
| --- | --- |
| [src/com/train/controller/](src/com/train/controller/) | Spring MVC 控制器 |
| [src/com/train/service/](src/com/train/service/) | 业务逻辑 |
| [src/com/train/dao/](src/com/train/dao/) | MyBatis Mapper 与 SQL 映射 |
| [src/com/train/pojo/](src/com/train/pojo/) | 数据模型 |
| [web/jsp/](web/jsp/) | 管理页面 |
| [web/WEB-INF/](web/WEB-INF/) | Servlet 与 Spring 配置 |
| [lib/](lib/) | 随仓库保留的依赖 JAR |
| [Beta.iml](Beta.iml) | IntelliJ IDEA 旧工程配置 |

## 开发与运行

此仓库按传统 IntelliJ IDEA Java Web 工程组织，没有发现用于当前源码的 Maven 或 Gradle 构建清单。

- 使用兼容旧版 Spring MVC / Java EE `javax.servlet` API 的 JDK 与 Servlet 容器，将 `src/` 设为源码目录，并加载 `lib/` 依赖。
- 容器入口与配置见 [web.xml](web/WEB-INF/web.xml) 和 [springmvc-config.xml](src/springmvc-config.xml)。
- MyBatis 与 MySQL JDBC 依赖表明需要独立数据库。请自行核对 Mapper 所需的表结构，在独立测试环境配置数据库连接，不要复用仓库中的旧凭据或真实乘客数据。仓库有历史 SQL 建表笔记，但没有可用于一键初始化的完整迁移和测试数据。
- 以 WAR 或 exploded WAR 形式部署时，以 `web/` 为 Web 资源目录；源码以当前 `src/` 为准，而不是历史 `out/` 构建产物。

## 从空白测试数据库开始

1. 使用 IntelliJ IDEA 导入 [Beta.iml](Beta.iml)，配置兼容 `javax.servlet` 的 Servlet 容器（如传统 Tomcat 系列）、源码 `src/`、依赖 `lib/` 和 Web 资源 `web/`。
2. 在**新建的测试数据库**中审阅并应用 [sql构建.md](sql构建.md) 的历史建表定义，包含 speed、customer、user、clazz 四张核心表。它不是自动迁移，也没有提供可直接使用的完整初始化数据。
3. 在 [applicationContext.xml](web/WEB-INF/applicationContext.xml) 配置自己的测试 JDBC 连接地址、用户名、密码。不要使用现有配置中的真实值，勿将凭据提交。
4. 配置 exploded WAR，运行本地容器，访问容器显示的应用 URL（以实际 context path 为准）。预期先看到“火车乘员管理系统”登录页。认证依赖数据库中兼容的测试账户，仓库未提供可确认的安装账号。

页面 404 时先核对 Web 根目录和 Servlet mapping；数据库报错时先核对表定义与 Mapper 字段，不在现有业务数据库试运行此历史 SQL。

## 当前状态

历史 Java Web 项目。未重新构建、部署或验证真实数据环境；依赖版本陈旧，不能作为面向公网的生产系统直接使用。

## 许可

源代码按 [GPL-3.0 或后续版本](LICENSE) 授权，完整文本见 [COPYING](COPYING)。原作者与图片提供者的版权声明均保留在许可证中。

