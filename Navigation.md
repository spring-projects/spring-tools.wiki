## Go to Symbol

Navigate to Spring-specific elements of your source code: beans, request mappings, annotations and more.

<!-- TODO screenshot (VS Code): Go to Symbol in workspace with @+ query -->

### Shortcuts

- **VS Code, Cursor, Theia:** `Cmd/Ctrl-Shift-O` (symbols in file), `Cmd/Ctrl-T` (symbols in workspace)
- **Eclipse:** `Cmd/Ctrl-6`; press it again to switch the scope from workspace to project to file

[[/images/new.svg]] In Eclipse the Spring symbols dialog can also be opened outside of an editor.

### Symbol prefixes

| Query | Shows |
|---|---|
| `@` | All Spring annotations in the code |
| `@+` | Beans: bean name, annotation or bean type, source location |
| `@/` | Request mappings: path, request method or content type, source location |
| `@>` | Functions (see [Spring Cloud Function](https://spring.io/projects/spring-cloud-function)) |
| `//` | Request mappings of all *running* Spring Boot apps; opens the endpoint in a browser (only in the workspace-wide symbol search) |

Selecting an entry jumps to the corresponding source location. Beans without annotations, such as Spring Data repositories, are listed as well, with the domain type and repository type.

[[/images/bean-symbol-nav-eclipse.png|Bean symbols (Eclipse)]]

[[/images/rm-symbol-nav-eclipse.png|Request mapping symbols (Eclipse)]]

[[/images/live-rm-symbol-nav-eclipse.png|Live request mapping symbols (Eclipse)]]

### Go to definition and references

Spring-aware navigation inside Java code:

- property keys in `@Value` and `@ConditionalOnProperty` jump to their definition in properties and YAML files, and find their references
- bean names in `@Qualifier`, `@Resource`, `@Named`, `@DependsOn` and `@ConditionalOn(Missing)Bean` jump to the bean definition
- profile names in `@Profile` and application events find their references
- `classpath:` resources in annotation values, parameters in data queries and elements in SpEL expressions jump to their definition
- Spring Data query methods jump to their AOT-generated implementation, see [Data and SQL Support](Data-And-SQL-Support)

### Spring XML config files

Bean definitions in Spring XML config files (`<bean id="name" class="..."/>`) show up as bean symbols, and *Go to definition* works for bean classes, bean definitions (across Java and XML) and properties. XML support is optional:

- **VS Code:** enable `boot-java.support-spring-xml-config.on` (off by default)
- **Eclipse:** enable it under **Preferences > Spring > XML Config Files**

Restart the language server afterwards to trigger the initial XML scan.

### Caching

Symbols are cached in `~/.sts4/.symbolCache/` across language server restarts and invalidated per project when its classpath or sources change. Delete the directory if the cache seems stale. Caching can be switched off by passing `-Dlanguageserver.boot.symbol-cache-enabled=false` to the language server, see [Language Server Configuration](Custom-VM-Args). That page also explains how to raise the heap for large workspaces.
