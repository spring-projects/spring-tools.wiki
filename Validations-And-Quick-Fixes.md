## Validations and Quick Fixes

Spring Tools checks your Java code and configuration files for Spring-specific problems and best practices, and offers quick fixes for many of them. Problems show up in the editor and in the Problems view.

[[/images/vscode-validation-quickfix.png|Quick fix for an unnecessary @Autowired]]

### Validation categories

Each category can be switched `ON`, `OFF` or (for the Boot version specific ones) `AUTO`, which activates the checks matching the Spring Boot version of the project. Settings live under `boot-java.validation.*` (VS Code settings UI: "Spring Boot" > the category title) and under **Preferences > Spring > Validation** in Eclipse.

| Category | Examples |
|---|---|
| Boot 2.x / 3.x / 4.x best practices | field injection instead of constructor injection, unnecessary `@Autowired` or `@Repository`, precise mapping and scope annotations, [[/images/new.svg]] unnecessary `@ModelAttribute` names, missing `@Configuration`, `@Controller` + `@ResponseBody` instead of `@RestController`, `WebSecurityConfigurerAdapter` removal, unsupported Boot 3 types, Bean Registrar usage, [API versioning](Web-Support#api-versioning) problems, string-based Spring Data property references |
| AOT optimizations (off by default) | beans without precise type, beans ignored in AOT processing |
| Property and YAML config files | unknown or deprecated properties, type mismatches, duplicate keys, placeholder syntax, [[/images/new.svg]] unresolved `${...}` placeholders (also in annotation attributes, `IGNORE` by default) |
| SpEL expressions | syntax errors in `@Value` and other SpEL expressions |
| Versions and support ranges | see [Version Validation](Version-Validation) |
| [Data queries](Data-And-SQL-Support) | JPQL, HQL and SQL syntax in `@Query`, [[/images/new.svg]] configurable SQL dialect |
| Cron expressions | syntax and field errors |
| Spring AI | `@Tool`, `@McpTool` etc. without a description or with a too short one |
| [Spring Modulith](Spring-Modulith-Support) | restricted type references, `@ApplicationModuleListener` suggestions |

### Customizing severities

Every individual validation has its own severity (`ERROR`, `WARNING`, `INFO`, `HINT`, `IGNORE`) in the preferences (`spring-boot.ls.problem.<category>.<CODE>` in VS Code). Many are style recommendations rather than errors, so adjust them to your needs or ignore the ones you don't want. Some checks have parameters, for example the minimum length of Spring AI tool descriptions.

### Quick fixes

Quick fixes are offered via the lightbulb / `Cmd/Ctrl-.`. Many are based on [OpenRewrite](https://github.com/openrewrite) recipes and cover, for example, moving field injection to constructors, replacing `@RequestMapping` with `@GetMapping` etc., and converting to `@RestController`, `@SpringJUnitConfig` or `@ApplicationModuleListener`.

Problems whose severity is set to `IGNORE` are not shown, but their fixes are still offered as refactorings.

### Performance

The checks run in the language server ("Reconciling Java Sources", `boot-java.java.reconcilers`, on by default). If you see very high memory consumption, switch it off to check whether it is the cause and see [Language Server Configuration](Custom-VM-Args). Individual features can also be switched off with [feature flags](Custom-VM-Args#feature-flags-vs-code).
