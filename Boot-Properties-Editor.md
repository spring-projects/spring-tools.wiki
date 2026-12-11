## Boot Properties Editor

Editor support for Spring Boot configuration files in `.properties` and `.yml` / `.yaml` format.

The tools analyze your project's classpath and index any [Spring Boot configuration metadata](https://docs.spring.io/spring-boot/docs/current/reference/html/configuration-metadata.html) they find (Maven and Gradle projects). The index powers validation, code completion and hovers.

### Which files are covered

- `application*.properties`, `application*.yml`, `application*.yaml`
- `bootstrap*.properties`, `bootstrap*.yml`, `bootstrap*.yaml`
- `*.factories` files such as `spring.factories` and `aot.factories`

**VS Code, Cursor, Theia:** to use the editor support for files with other names, map them to the language ids `spring-boot-properties` or `spring-boot-properties-yaml` via `files.associations` in your settings.

**Eclipse:** add the file name (no globs or paths) under **Preferences > General > Content Types** to the content type *Spring Properties File* or *Spring Yaml Properties File*.

### Validation

Reports unknown and deprecated properties, type mismatches, duplicate keys, syntax errors and `${...}` placeholder problems (including [[/images/new.svg]] unresolved placeholders). The severity of each check can be configured, see [Validations and Quick Fixes](Validations-And-Quick-Fixes#customizing-severities).

[[/images/vscode-yaml-validation.png|Validation in application.yml]]

### Code completion

Completion of property keys and values based on the metadata.
The VS Code setting `boot-java.properties.completions.elide-prefix` omits the common prefix in key completions.

[[/images/vscode-properties-completion.png|Completion in application.properties]]

### Navigation

Go to definition on property keys and values, for example to the Java class that defines a property.

### Hovers

Hovers show type, description, default value and deprecation information from the metadata.

[[/images/vscode-yaml-hover.png|Hover in application.yml]]

### Converting between formats _(VS Code)_

Commands **Convert .properties to .yaml** and **Convert .yaml to .properties** are available from the editor and explorer context menus. The setting `spring.tools.properties.replace-converted-file` controls whether the original file is replaced.

### Shared metadata

`boot-java.common.properties-metadata` points to a shared properties metadata JSON file that is used in addition to the metadata of your projects. The command **Reload Shared Properties Metadata** reloads it.
