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
- MyBatis 与 MySQL JDBC 依赖表明需要独立数据库。请自行核对 Mapper 所需的表结构，在独立测试环境配置数据库连接，不要复用仓库中的旧凭据或真实乘客数据。当前未发现可用于一键初始化的完整数据库迁移。
- 以 WAR 或 exploded WAR 形式部署时，以 `web/` 为 Web 资源目录；源码以当前 `src/` 为准，而不是历史 `out/` 构建产物。

## 当前状态

历史 Java Web 项目。未重新构建、部署或验证真实数据环境；依赖版本陈旧，不能作为面向公网的生产系统直接使用。

## 许可

源代码按 [GPL-3.0 或后续版本](LICENSE) 授权，完整文本见 [COPYING](COPYING)。原作者与图片提供者的版权声明均保留在许可证中。
