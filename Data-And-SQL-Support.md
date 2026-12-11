## Data and SQL Support

Support for Spring Data repositories and for query languages embedded in Java code. Supported Spring Data modules are JPA, JDBC and MongoDB.

[[/images/vscode-data-query.png|Query methods with code lenses and query highlighting]]

### Query languages in `@Query`

- **JPQL, HQL and native SQL** in `@Query` annotations get syntax highlighting (`boot-java.embedded-syntax-highlighting`) and syntax validation (error codes `JPQL_SYNTAX`, `HQL_SYNTAX`, `SQL_SYNTAX`). JPQL support can be switched off with `boot-java.jpql`.
- **JDBC** `@Query` annotations support SQL highlighting, validation and multi-line formatting.
- [[/images/new.svg]] **Native query dialect:** the SQL dialect used for validation is detected from the JDBC drivers on the classpath. Override it per Java package (`mysql`, `postgresql` or `auto`) with `spring-boot.ls.problem-parameters.data-query.sql-dialect-overrides`, for example `{ "com.example.reports": "postgresql" }`; subpackages inherit the setting of the nearest parent package. In Eclipse the setting is in the "Data Queries" category of **Preferences > Spring > Validation**. A quick fix on SQL syntax errors sets the dialect for the package.
- [[/images/new.svg]] Hibernate 7 set-returning functions are supported.

The category can be switched off in the [validation settings](Validations-And-Quick-Fixes) ("Data Queries").

### Query methods and Spring AOT

For Spring Data repository query methods the tooling shows what Spring Data AOT generates, as code lenses above the method (`boot-java.java.codelens-over-query-methods`):

- the **generated query** for methods without `@Query`, with **Turn into @Query** to add it as an explicit annotation
- **Go To Implementation** to jump to the AOT-generated implementation
- **Refresh AOT Metadata** to regenerate it after changes, [[/images/new.svg]] also for Gradle projects (if no metadata exists yet, the lens **Show AOT-generated Implementation, Query, etc...** creates it)
- _(VS Code)_ **Explain Query with AI** for queries in `@Query`, when GitHub Copilot Chat is available (`boot-java.highlight-copilot-codelens.on`)

A quick fix, **Add `@Query`**, turns the generated query into an explicit annotation. With `boot-java.code-action.data-query-multiline` the query is generated as a Java text block with a multi-line layout. The **Convert query to text block** code action converts existing queries.

### Completions and navigation

- Parameters used in queries jump to their method parameter (go to definition), and inlay hints show additional information inside queries.
- Query method names (`findBy...`) are completed from the domain type's properties, see [Content Assist](Content-Assist).
- Repositories are listed as beans in [Navigation](Navigation) (`@+`) with their domain type.
- Non type-safe string property references for Spring Data domain types are reported (`SPRING_DATA_STRING_PROPERTY_REFERENCE`, Boot 4) with a refactoring to type-safe references.
