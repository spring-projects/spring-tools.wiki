## Content Assist

Spring-specific code completions in Java files, available through the regular code completion of your editor.

[[/images/vscode-value-completion.png|Property completion in @Value]]

### Code templates

Templates for request mapping methods in controllers: `@GetMapping`, `@PostMapping`, `@PutMapping` and `@RequestMapping`.

### Smart completions in annotations

| Annotation | Completion |
|---|---|
| `@Value`, `@ConditionalOnProperty` | Spring Boot property keys from the project's configuration metadata |
| `@Scope` | Standard scope names |
| `@Qualifier`, `@Named`, `@Resource`, `@DependsOn` | Bean names |
| `@Profile` | Profile names found in the project |
| `@ConditionalOnResource`, `@ContextConfiguration` | Classpath resources |
| `@Scheduled` (cron) | Cron expression examples |
| `@Value` | `classpath:` resources |
| `@ConditionalOn(Missing)Bean` | Bean names and bean types |

### Bean injection

Completion proposals that inject a bean into the current class. VS Code setting: `boot-java.java.completions.inject-bean`.

### Spring Data

Query method names (`findBy...`) are completed based on the properties of the repository's domain type.

### Spring XML config files

Content assist in Spring XML config files (optional, see [Navigation](Navigation#spring-xml-config-files)) covers:

- types and packages: `<bean class="..."/>`, `<component-scan base-package="..."/>`
- property names of the bean class (setter-based, including super types): `<property name="..."/>`
- bean references: `<property ref="..."/>`; this lists all bean IDs of the workspace, not only those visible to the project

### Spring properties files

See [Boot Properties Editor](Boot-Properties-Editor).
