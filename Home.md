## Spring Tools

[[/images/splash.png|Spring Tools]]

Spring Tools provides tooling for developing Spring applications. It is built around language servers, so the same Spring-specific features are available in several environments:

- **Visual Studio Code**, together with either the Red Hat Java tooling or the IntelliJ Java and Kotlin tooling
- **Cursor, Antigravity, Theia** and other editors compatible with VS Code extensions
- **Eclipse** (ready-to-use distribution or add-on to an existing Eclipse)
- **AI coding agents** such as Claude Code, GitHub Copilot CLI, Codex and OpenCode, via the [agent plugin](AI-Agent-Support)

Get started on the [Installation](Installation) page.

### Feature overview

| Area | What it gives you | VS Code | Eclipse |
|---|---|---|---|
| [Navigation](Navigation) | Go to Spring symbols (beans, request mappings, ...), quick access to running apps | yes | yes |
| [Content Assist](Content-Assist) | Spring code templates, smart completions, bean injection | yes | yes |
| [Boot Properties Editor](Boot-Properties-Editor) | Validation, completion and hovers for `application.properties` / `.yml` | yes | yes |
| [Validations and Quick Fixes](Validations-And-Quick-Fixes) | Spring-specific checks and quick fixes for Java code, including SpEL, cron, SQL and API versioning | yes | yes |
| [Data and SQL Support](Data-And-SQL-Support) | JPQL, HQL and SQL support in `@Query`, AOT repository code lenses | yes | yes |
| [Web Support](Web-Support) | Request mappings, WebFlux and functional endpoints, API versioning | yes | yes |
| [Version Validation](Version-Validation) and [Upgrade Support](Upgrade-Support) | Supported-version checks, patch upgrade quick fixes | yes | yes |
| [Live Application Information](Live-Application-Information) | Runtime data (beans, mappings, profiles, metrics) as hovers and code lenses | yes | yes |
| [Logical Structure View](Logical-Structure-View) | Architecture view of your project with change tracking | yes | yes |
| [Spring Modulith Support](Spring-Modulith-Support) | Module-aware views and validations | yes | yes |
| [AI Agent Support](AI-Agent-Support) | Embedded MCP server and agent plugins that expose Spring insight to AI agents | yes | yes |
| [Boot Dashboard](Boot-Dashboard) | Run, debug and manage Spring Boot apps | via the Spring Boot Dashboard extension | yes |
| [Create New Spring Boot Projects](Create-New-Spring-Boot-Projects) | Project creation based on start.spring.io | yes | yes |

Features that exist in only one environment are marked in the corresponding pages. [[/images/new.svg]] marks features that are new in the current release (5.5.0), in the sidebar and in the sections of the pages.

### More

- [Language Server Configuration](Custom-VM-Args) (memory, JDK, logging) and the [Leyden AOT cache](Leyden-AOT-Cache-Usage-And-Configuration) for faster startup
- [FAQ](FAQ), [Known Limitations and Issues](Known-Limitations-&-Issues), [Changelog](Changelog)
- [Report an issue](https://github.com/spring-projects/spring-tools/issues)

### News and updates

- on X: https://x.com/springtools4
- on Bluesky: https://bsky.app/profile/springtools.bsky.social
