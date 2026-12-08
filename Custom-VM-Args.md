## Language Server Configuration

The Spring Boot language server runs as a separate JVM process next to your editor. Usually no configuration is needed, but you can tune it for large workspaces, to analyze problems, or to switch off individual features.

### Visual Studio Code, Cursor, Theia

Settings (search for "spring-boot.ls" in the settings UI or edit `settings.json`):

| Setting | Purpose |
|---|---|
| `spring-boot.ls.java.heap` | Max heap (`-Xmx`) of the language server, e.g. `2G` |
| `spring-boot.ls.java.vmargs` | Additional JVM arguments, as a list |
| `spring-boot.ls.java.home` | JDK used to launch the language server |
| `spring-boot.ls.logfile`, `spring-boot.ls.logLevel` | Log file and log level |
| `spring-boot.ls.cds.enabled` | JDK 25 AOT cache for faster startup, see [Leyden AOT Cache](Leyden-AOT-Cache-Usage-And-Configuration) |

```json
"spring-boot.ls.java.vmargs": [
    "-Xmx1G"
]
```

### Eclipse

Add a system property at the end of the `.ini` file of your installation (e.g. `eclipse.ini`):

```
-Dboot.ls.custom.vmargs=-Xmx3G
```

Multiple arguments are separated by commas:

```
-Dboot.ls.custom.vmargs=-Xmx3048m,-Xdebug,-Xrunjdwp:server=y,transport=dt_socket,address=4000,suspend=n
```

Further options are in *Preferences > Language Servers > Spring Language Servers > Spring Boot Language Server*.

### Feature flags _(VS Code)_ [[/images/new.svg]]

Individual features of the language server can be switched off with the `boot-java.feature-flags` setting. It maps a feature id to `true` (on) or `false` (off):

```json
"boot-java.feature-flags": {
    "value-property-completion": false,
    "bean-name-navigation": false
}
```

- A feature is only switched off if its id is set to `false`. Missing or unknown ids leave the feature on.
- Changes apply without restarting the language server.
- Flags only switch features off. Dedicated settings, for example for code lenses, still apply on top of them.
- Flags exist for completions, navigation, quick fixes, code lenses, highlights, inlay hints, syntax highlighting, symbols, and the properties and YAML file support. The full list of ids is in [FEATURE_FLAGS.md](https://github.com/spring-projects/spring-tools/blob/main/headless-services/spring-boot-language-server/FEATURE_FLAGS.md).
- Eclipse does not support feature flags yet, so all features stay on there.
