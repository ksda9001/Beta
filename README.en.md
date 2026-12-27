# Beta · Train Passenger Management System

[简体中文](README.md)

A traditional Java web management application for train passengers, cabin classes and journey-related records. The repository uses Spring MVC, MyBatis and the Servlet API with JSP pages.

## Features

- Sign-in, sign-out and a password-change entry point.
- Query and maintain passenger details, cabin and train information.
- View, paginate, add, edit and delete class, speed, driver and charge records.
- Manage records through the JSP interface.

## Layout

| Path | Purpose |
| --- | --- |
| [src/com/train/controller/](src/com/train/controller/) | Spring MVC controllers |
| [src/com/train/service/](src/com/train/service/) | Business logic |
| [src/com/train/dao/](src/com/train/dao/) | MyBatis mappers and SQL mappings |
| [src/com/train/pojo/](src/com/train/pojo/) | Data models |
| [web/jsp/](web/jsp/) | Management pages |
| [web/WEB-INF/](web/WEB-INF/) | Servlet and Spring configuration |
| [lib/](lib/) | Bundled dependency JARs |
| [Beta.iml](Beta.iml) | Legacy IntelliJ IDEA module configuration |

## Start with an isolated test database

1. Import [Beta.iml](Beta.iml) in IntelliJ IDEA, set up a Servlet container compatible with `javax.servlet` (for example, a legacy compatible Tomcat release), and identify `src/`, `lib/`, and `web/` as source, dependencies, and web resources.
2. In a **new test database**, review and apply the historical table definitions in [sql构建.md](sql构建.md), which include speed, customer, user, and clazz. This is not an automated migration and does not provide a complete ready-to-use seed dataset.
3. Set your own JDBC URL, username and password in [applicationContext.xml](web/WEB-INF/applicationContext.xml). Never reuse committed production values or check in credentials.
4. Configure an exploded WAR, start the local container, and open its application URL (use the actual context path). Expect the train passenger management login page. Authentication requires a compatible account in your test database; a verified installation account is not supplied.

For a 404, check the web resource root and Servlet mapping. For database errors, compare the schema against mapper fields. Do not execute this historical SQL against an existing business database.

## Development and deployment

The repository is organized as a traditional IntelliJ IDEA Java web project; no Maven or Gradle build manifest was found for the current sources.

- Use a JDK and Servlet container compatible with the older Spring MVC / Java EE `javax.servlet` APIs. Configure `src/` as the source directory and add the bundled `lib/` dependencies.
- See [web.xml](web/WEB-INF/web.xml) and [springmvc-config.xml](src/springmvc-config.xml) for the application entry configuration.
- The MyBatis mappings and MySQL JDBC driver indicate an external database. Review the required tables and set up your own isolated test database. Do not reuse old committed credentials or real passenger records. A historical SQL schema note is available; no complete automated migration and seed dataset was found.
- For a WAR or exploded WAR deployment, use `web/` as the web resource directory and build from the current `src/`, not the historical `out/` artifacts.

## Status

This is a historical Java web project. No new build, deployment or production-data test was performed during this documentation review. Its legacy dependencies and configuration need review before any public deployment.

## License

Source code is licensed under [GPL-3.0 or later](LICENSE); see [COPYING](COPYING) for the full terms. The original authorship and image-credit notices remain in the license.

