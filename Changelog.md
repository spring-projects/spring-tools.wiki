## 2026-12-09 (5.5.0 RELEASE, incl. language servers version 2.5.0)

#### important highlights

* _(Spring Boot)_ **Logical Structure View:** The structure view now tracks changes against a git baseline with a diff view, can include elements from project dependencies (also for Modulith projects), shows the number of included dependencies, and offers preferences to show/hide non-Spring projects and to control package nodes and root packages. The Eclipse variant got updated to the latest structure view changes
* _(Spring Boot)_ **AI Agent Plugins:** The Claude Code plugin became a cross-host Spring Tools agent plugin (`claude-plugins` renamed to `agent-plugins`) that also runs on GitHub Copilot and OpenCode, reports configuration file diagnostics over MCP, watches standalone projects, handles multi-module Maven workspaces properly, and comes with diagnostic explanation playbooks for all diagnostic codes
* _(Spring Boot)_ **New Validations:** Warnings for unresolved `${...}` placeholders in `application.properties`, `application.yml` and annotation attributes, validation for `@ModelAttribute`, a preference to pick the SQL dialect used to validate native `@Query` statements, and support for Hibernate 7 set-returning functions
* _(Spring Boot)_ **Stability & Performance:** Faster loading of property metadata, no more out-of-memory issues in the structure view git baseline tracking when many projects share one git repository, and Spring Data repositories no longer get dropped from the index for projects that are neither Maven nor Gradle
* _(Spring Boot - Eclipse)_ **Boot Dashboard:** JMX connections now use the VM Attach API, and the Spring Cloud CLI support got removed

#### updates to the Spring Tools for Eclipse distribution

* updated to the latest Eclipse 2026-12 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

* _(Spring Boot - AI Agent Plugin)_ Standalone LS (agent plugin): Gradle source folder is ignored entirely if it contains any non-`.java` file [#2118](https://github.com/spring-projects/spring-tools/issues/2118)
* _(Spring Boot - VSCode)_ File save on large multiroot workspaces hangs the IDE [#2114](https://github.com/spring-projects/spring-tools/issues/2114)
* _(Spring Boot - Eclipse)_ Spring Properties File content type not applied to pattern application-*.properties ignored, only exact name application-dev.properties works [#2111](https://github.com/spring-projects/spring-tools/issues/2111)
* _(Spring Boot - VSCode)_ [structure view] disabled auto-build causes issues, needs better error handling [#2108](https://github.com/spring-projects/spring-tools/issues/2108)
* _(Spring Boot)_ Update playbooks for Spring Cloud 2026.0 and placeholder diagnostics [#2104](https://github.com/spring-projects/spring-tools/issues/2104)
* _(Spring Boot - AI Agent Plugin)_ Claude plugin: refreshWorkspace hook fails with "text must not be null" [#2101](https://github.com/spring-projects/spring-tools/issues/2101)
* _(Spring Boot - Eclipse)_ can't format pom.xml files anymore [#2100](https://github.com/spring-projects/spring-tools/issues/2100)
* _(Spring Boot)_ [structure view] remove waiting for the index as much as possible [#2098](https://github.com/spring-projects/spring-tools/issues/2098)
* _(Spring Boot)_ small performance improvements around loading property metadata [#2097](https://github.com/spring-projects/spring-tools/issues/2097)
* _(Spring Boot - Eclipse)_ Remove Spring Cloud CLI support [#2092](https://github.com/spring-projects/spring-tools/issues/2092)
* _(Spring Boot - Eclipse)_ Use VM Attach API for JMX [#2090](https://github.com/spring-projects/spring-tools/issues/2090)
* _(Spring Boot - VSCode)_ Live data not shown for Boot app launched via VSCode [#2082](https://github.com/spring-projects/spring-tools/issues/2082)
* _(Spring Boot)_ [structure view] git baseline tracking should exclude non Spring projects [#2080](https://github.com/spring-projects/spring-tools/issues/2080)
* _(Spring Boot)_ [structure view] show number of included dependencies [#2079](https://github.com/spring-projects/spring-tools/issues/2079)
* _(Spring Boot)_ [structure view] add preference to show/hide non-spring projects [#2078](https://github.com/spring-projects/spring-tools/issues/2078)
* _(Spring Boot)_ [VS Code] False positive API_VERSIONING_NOT_CONFIGURED when using MediaType.parseMediaType() with useMediaTypeParameter() [#2077](https://github.com/spring-projects/spring-tools/issues/2077)
* _(Spring Boot - AI Agent Plugin)_ Claude Code extension chores [#2075](https://github.com/spring-projects/spring-tools/issues/2075)
* _(Spring Boot)_ Check ${...} placeholders in @Value and other annotation attributes outside SpEL expressions [#2073](https://github.com/spring-projects/spring-tools/issues/2073)
* _(Spring Boot)_ Warn about unresolved ${...} placeholders in application.properties and application.yml [#2062](https://github.com/spring-projects/spring-tools/issues/2062)
* _(Spring Boot)_ Set-Returning Functions not supported (Hibernate 7) [#2059](https://github.com/spring-projects/spring-tools/issues/2059)
* _(Spring Boot - VSCode)_ integrate feature flags [#2058](https://github.com/spring-projects/spring-tools/issues/2058)
* _(Spring Boot)_ add validation for `@ModelAttribute` attribute (against type instead of param name) [#2054](https://github.com/spring-projects/spring-tools/issues/2054)
* _(Spring Boot)_ WEB_ANNOTATION_NAMES triggered for ModelAttribute annotation with explicit name [#2048](https://github.com/spring-projects/spring-tools/issues/2048)
* _(Spring Boot - AI Agent Plugin)_ Standalone language server imports only the aggregator for multi-module Maven workspaces [#2046](https://github.com/spring-projects/spring-tools/issues/2046)
* _(Spring Boot - AI Agent Plugin)_ Rename claude-plugins to agent-plugins [#2033](https://github.com/spring-projects/spring-tools/issues/2033)
* _(Spring Boot - AI Agent Plugin)_ Cover MCP tools with skills and plugin evaluations [#2032](https://github.com/spring-projects/spring-tools/issues/2032)
* _(Spring Boot - AI Agent Plugin)_ Add cross-host Spring Tools plugin support [#2031](https://github.com/spring-projects/spring-tools/issues/2031)
* _(Spring Boot - AI Agent Plugin)_ Harden plugin install, launcher and hooks; move refresh into a skill [#2030](https://github.com/spring-projects/spring-tools/issues/2030)
* _(Spring Boot - AI Agent Plugin)_ Add diagnostic explanation playbooks for all remaining codes [#2029](https://github.com/spring-projects/spring-tools/issues/2029)
* _(Spring Boot - AI Agent Plugin)_ Watch standalone projects and expose project locations [#2028](https://github.com/spring-projects/spring-tools/issues/2028)
* _(Spring Boot - AI Agent Plugin)_ Report configuration file diagnostics over MCP [#2027](https://github.com/spring-projects/spring-tools/issues/2027)
* _(Spring Boot - AI Agent Plugin)_ Fix API versioning diagnostic labels and severity [#2026](https://github.com/spring-projects/spring-tools/issues/2026)
* _(Spring Boot - AI Agent Plugin)_ Give cron diagnostics dedicated problem type codes [#2025](https://github.com/spring-projects/spring-tools/issues/2025)
* _(Spring Boot - AI Agent Plugin)_ Fix Spring Boot 4 test-slice diagnostic for unnecessary Spring extension [#2024](https://github.com/spring-projects/spring-tools/issues/2024)
* _(Spring Boot - VSCode)_ Structure view baseline history fills with identical snapshots when many projects share one git repository [#2021](https://github.com/spring-projects/spring-tools/issues/2021)
* _(Spring Boot - VSCode)_ [structure view] add option to disable package nodes for regular projects [#2020](https://github.com/spring-projects/spring-tools/issues/2020)
* _(Spring Boot - VSCode)_ [structure view] allow elements from dependencies to show up for modulith projects [#2018](https://github.com/spring-projects/spring-tools/issues/2018)
* _(Spring Boot - VSCode)_ [structure view] don't show root package in the tree if there is only one [#2016](https://github.com/spring-projects/spring-tools/issues/2016)
* _(Spring Boot - VSCode)_ [structure view] show multiple root packages for regular non-modulith projects [#2015](https://github.com/spring-projects/spring-tools/issues/2015)
* _(Spring Boot)_ replace Mockito agent usage with non-agent based version [#2014](https://github.com/spring-projects/spring-tools/issues/2014)
* _(Spring Boot - Eclipse)_ add documentation / help to new SQL dialect override preference (in Eclipse) [#2013](https://github.com/spring-projects/spring-tools/issues/2013)
* _(Spring Boot)_ Structure view git baseline opens one JGit Repository per project: out of memory when many projects share one git repository [#2012](https://github.com/spring-projects/spring-tools/issues/2012)
* _(Spring Boot - VSCode)_ [structure view] current diff view implementation broken when changing grouping [#2007](https://github.com/spring-projects/spring-tools/issues/2007)
* _(Spring Boot - VSCode)_ [structure view] index JAR files for logical structure view [#2005](https://github.com/spring-projects/spring-tools/issues/2005)
* _(Spring Boot - VSCode)_ [structure view] include elements from dependencies into the structure view elements of a project [#2004](https://github.com/spring-projects/spring-tools/issues/2004)
* _(Spring Boot)_ Spring Data repositories are dropped from the index when the project build is neither Maven nor Gradle (NPE in DataRepositoryAotMetadataService) [#2002](https://github.com/spring-projects/spring-tools/issues/2002)
* _(Spring Boot)_ adjust parent process watcher to latest changes in JDT LS [#2000](https://github.com/spring-projects/spring-tools/issues/2000)
* _(Spring Boot - AI Agent Plugin)_ [claude code] implement consistency checks for markdown-based descriptions [#1998](https://github.com/spring-projects/spring-tools/issues/1998)
* _(Spring Boot - AI Agent Plugin)_ [claude code] update skill descriptions [#1997](https://github.com/spring-projects/spring-tools/issues/1997)
* _(Spring Boot - AI Agent Plugin)_ [claude code] add remaining quick fixes for Claude Code [#1996](https://github.com/spring-projects/spring-tools/issues/1996)
* _(Spring Boot - AI Agent Plugin)_ [claude code] update the existing quick fix descriptions [#1995](https://github.com/spring-projects/spring-tools/issues/1995)
* _(Spring Boot)_ [structure view] review git tracking implementation [#1994](https://github.com/spring-projects/spring-tools/issues/1994)
* _(Spring Boot)_ [structure view] performance and memory optimizations around the new diff and dependency scanning features [#1993](https://github.com/spring-projects/spring-tools/issues/1993)
* _(Spring Boot - Eclipse)_ [structure view] update Eclipse variant to the latest changes for VSCode (diff view + dependency inclusion) [#1991](https://github.com/spring-projects/spring-tools/issues/1991)
* _(Spring Boot - VSCode)_ [structure view] showing diff viewer for new files causes error [#1990](https://github.com/spring-projects/spring-tools/issues/1990)
* _(Spring Boot - VSCode)_ [structure view] make name of stored baseline snapshots file more specific [#1989](https://github.com/spring-projects/spring-tools/issues/1989)
* _(Spring Boot - VSCode)_ [structure view] new diff feature shows changed nodes for new projects when there is nothing new [#1987](https://github.com/spring-projects/spring-tools/issues/1987)
* _(Spring Boot)_ reduce logging for document changes [#1982](https://github.com/spring-projects/spring-tools/issues/1982)
* _(Spring Boot)_ Allow overriding the SQL dialect used to validate native @Query statements [#1975](https://github.com/spring-projects/spring-tools/issues/1975)
* _(Spring Boot)_ visualize changes in the logical structure view [#1974](https://github.com/spring-projects/spring-tools/issues/1974)
* _(Spring Boot)_ use new actuator mapping data for WebMvc.fn  router functions for live hovers [#1576](https://github.com/spring-projects/spring-tools/issues/1576)
* _(Spring Boot - Eclipse)_ enable Spring symbols dialog shortcut outside of editor [#1422](https://github.com/spring-projects/spring-tools/issues/1422)
* _(Spring Boot - AI Agent Plugin)_ Align Spring tooling with the November 2026 releases [#2120](https://github.com/spring-projects/spring-tools/pull/2120)
* _(Infrastructure)_ Make snapshot builds fork-friendly [#2107](https://github.com/spring-projects/spring-tools/pull/2107)
* _(Spring Boot - AI Agent Plugin)_ Annotate MCP tools with read-only and write hints [#2106](https://github.com/spring-projects/spring-tools/pull/2106)
* _(Spring Boot)_ Update language servers to Spring Boot 4.2.0 and Spring AI 2.1.0 [#2103](https://github.com/spring-projects/spring-tools/pull/2103)
* _(Spring Boot - VSCode)_ Route AOT builds through Java tooling providers and refresh metadata lenses [#2095](https://github.com/spring-projects/spring-tools/pull/2095)
* _(Spring Boot)_ Remove unused document copy when adapting completion edits [#2089](https://github.com/spring-projects/spring-tools/pull/2089)
* _(Spring Boot)_ put the API version into the version path segment of live request mapping URLs [#2071](https://github.com/spring-projects/spring-tools/pull/2071)
* _(Spring Boot)_ Adopt the vscode-gradle changes [#2057](https://github.com/spring-projects/spring-tools/pull/2057)
* _(Spring Boot)_ AOT Refresh support for Gradle projects [#2023](https://github.com/spring-projects/spring-tools/pull/2023)
* _(Spring Boot)_ Improve agent plugin diagnostics and release reliability [#2126](https://github.com/spring-projects/spring-tools/pull/2126)

#### contributors

We'd like to thank all the contributors who worked on this release:

- [@patbaumgartner](https://github.com/patbaumgartner)
- [@nihalritgithub](https://github.com/nihalritgithub)
- [@ramanse](https://github.com/ramanse)
- [@belyaev-andrey](https://github.com/belyaev-andrey)
- [@MannyLama](https://github.com/MannyLama)
- [@seonwooj0810](https://github.com/seonwooj0810)
- [@sorteam](https://github.com/sorteam)
- [@viniciusmachak](https://github.com/viniciusmachak)

#### known issues

- (Eclipse): Upgrading an existing Spring Tools for Eclipse installation to the latest Eclipse and Spring Tools version will not upgrade the embodied JGit and EGit components to the latest version (`8.0.0`) by default. Instead, it will be updated to version `7.1.1` instead.
This is caused by the `Maven SCM Handler for EGit` not being compatible (yet) with EGit `8.0.0` and therefore blocking that part of
the upgrade. The solution is to uninstall the `Maven SCM Handler for EGit` manually via `About -> Installation Details -> Installed Software`, then select `Maven SCM Hanlder for EGit` and `Uninstall...`. This can be done before or after an upgrade to
Spring Tools `5.5.0`. Once that component is uninstalled, the next `Check for Updates` will include the upgrade to EGit `8.0.0`
again.

- (Eclipse): Upgrading an existing Spring Tools for Eclipse installation to the latest Eclipse and Spring Tools version can lead to a deadlock during the restart of the IDE. In that case, kill the corresponding process and restart it.

## 2026-09-09 (language servers version 2.4.1)

#### important highlights
* _(Spring Boot)_ Allow `vscode-spring-boot` extension to work in VSCode with IntelliJ Language Server besides RedHat Language Server

#### all fixes and improvements in detail

* _(Spring Boot)_ Allow to run Spring Boot LS with IntelliJ LS [#2050](https://github.com/spring-projects/spring-tools/issues/2050)
* _(Spring Boot)_ [5.4.1 backport] Spring Data repositories are dropped from the index when the project build is neither Maven nor Gradle (NPE in DataRepositoryAotMetadataService) [#2053](https://github.com/spring-projects/spring-tools/issues/2053)
* _(Spring Boot)_ [5.4.1 backport] Resolve linked source folders when building the classpath- #1984 [#2052](https://github.com/spring-projects/spring-tools/issues/2052)
* _(Spring Boot)_ [5.4.1 backport] reduce logging for document changes [#2051](https://github.com/spring-projects/spring-tools/issues/2051)

## 2026-09-09 (5.4.0 RELEASE, incl. language servers version 2.4.0)

#### important highlights

* _(Spring Boot)_ **New Validations & Quick Fixes:** Added validations and quick fixes to convert to `@ApplicationModuleListener`, `@SpringJUnitConfig`, `@RestController`, and specific `@Scope` annotations
* _(Spring Boot)_ **Claude Code / MCP Enhancements:** Enabled the Claude Code plugin to render a project's logical structure
* _(Spring Boot)_ **Stability & Performance:** Significant speedups around various quick fixes and repository-based version validation, fixed NPEs while indexing broken source code

#### updates to the Spring Tools for Eclipse distribution

* updated to the latest Eclipse 2026-09 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

* _(Spring Boot)_ NPE while indexing broken source code [#1980](https://github.com/spring-projects/spring-tools/issues/1980)
* _(Spring Boot)_ Featuring Spring Modulith in Spring Tools wiki [#1978](https://github.com/spring-projects/spring-tools/issues/1978)
* _(Spring Boot)_ [mcp] allow Claude Code plugin to easily render logical structure of a project [#1973](https://github.com/spring-projects/spring-tools/issues/1973)
* _(Spring Boot)_ Make proper parsing call for HQL and JPQL parser [#1969](https://github.com/spring-projects/spring-tools/issues/1969)
* _(Spring Boot)_ navigate to web config doesn't work in Eclipse [#1968](https://github.com/spring-projects/spring-tools/issues/1968)
* _(Spring Boot)_ PreciseBean refactoring to JDT [#1967](https://github.com/spring-projects/spring-tools/issues/1967)
* _(Spring Boot)_ No path in Controller annotations to JDT [#1966](https://github.com/spring-projects/spring-tools/issues/1966)
* _(Spring Boot)_ improve performance of repository-based version validation [#1963](https://github.com/spring-projects/spring-tools/issues/1963)
* _(Spring Boot)_ line comment gets removed and causes indentation errors during AST rewrite operations [#1962](https://github.com/spring-projects/spring-tools/issues/1962)
* _(Spring Boot)_ version validations for supported commercial versions activated on wrong setting [#1959](https://github.com/spring-projects/spring-tools/issues/1959)
* _(Spring Boot)_ Avoid logging expected cache cancellation [#1953](https://github.com/spring-projects/spring-tools/issues/1953)
* _(Spring Boot)_ Consume output and error streams for build command process [#1952](https://github.com/spring-projects/spring-tools/issues/1952)
* _(Spring Boot)_ sts.maven.goal deadlocks on builds that outgrow the pipe buffer: executeMaven never drains the child process [#1950](https://github.com/spring-projects/spring-tools/issues/1950)
* _(Spring Boot)_ MCP tool getResolvedProjectClasspath throws NPE when a classpath jar's file name is not strict SemVer (e.g. snakeyaml-2.4.jar) [#1949](https://github.com/spring-projects/spring-tools/issues/1949)
* _(Spring Boot)_ show web config summary code lens in general [#1926](https://github.com/spring-projects/spring-tools/issues/1926)
* _(Spring Boot)_ web config codelens does not appear immediately [#1925](https://github.com/spring-projects/spring-tools/issues/1925)
* _(Spring Boot)_ extract parent path in controllers [#1924](https://github.com/spring-projects/spring-tools/issues/1924)
* _(Spring Boot)_ add action to convert sql statements in query annotations from string literals into text blocks [#1923](https://github.com/spring-projects/spring-tools/issues/1923)
* _(Spring Boot)_ Quick Fix for the latest patch release is slow [#1902](https://github.com/spring-projects/spring-tools/issues/1902)
* _(Spring Boot)_ Pass environment to refresh AOT maven/gralde command on the client [#1867](https://github.com/spring-projects/spring-tools/issues/1867)
* _(Spring Boot)_ add validation + quickfix to adopt `@ApplicationModuleListener` [#1800](https://github.com/spring-projects/spring-tools/issues/1800)
* _(Spring Boot)_ exception thrown around internal compilation unit cache [#1777](https://github.com/spring-projects/spring-tools/issues/1777)
* _(Spring Boot)_ [structure view] jump to the position of the stereotype definition in catalog file [#1676](https://github.com/spring-projects/spring-tools/issues/1676)
* _(Spring Boot)_ Wrong multiple choices of SpringBootApplication [#1587](https://github.com/spring-projects/spring-tools/issues/1587)
* _(Spring Boot)_ improve validation for Spring Data queries [#1516](https://github.com/spring-projects/spring-tools/issues/1516)
* _(Spring Boot)_ correctly deal with concatenated values in annotation attributes - cont. [#1486](https://github.com/spring-projects/spring-tools/issues/1486)
* _(Spring Boot)_ introduce validation and quick fix for conversion to `@SpringJUnitConfig` [#1403](https://github.com/spring-projects/spring-tools/issues/1403)
* _(Spring Boot)_ introduce validation and quick fix for conversion to `@RestController` [#1402](https://github.com/spring-projects/spring-tools/issues/1402)
* _(Spring Boot)_ introduce validation and quick fixes for specific scope annotations [#1401](https://github.com/spring-projects/spring-tools/issues/1401)
* _(Spring Boot)_ Go To Definition in SpEL expressions should work for other annotations [#1371](https://github.com/spring-projects/spring-tools/issues/1371)
* _(Spring Boot)_ Go To Definition in SpEL expressions does not find methods in type hierarchy [#1370](https://github.com/spring-projects/spring-tools/issues/1370)
* _(Spring Boot)_ The configuration in the "spring.factories" file cannot be accessed by Ctrl+left mouse button. [#686](https://github.com/spring-projects/spring-tools/issues/686)
* _(Spring Boot, VSCode)_ Spring Boot Tools for VS Code shows unhelpful/incorrect warning [#621](https://github.com/spring-projects/spring-tools/issues/621)
* _(Spring Boot, Eclipse)_ Support Prototype launch cofigurations [#1964](https://github.com/spring-projects/spring-tools/issues/1964)
* _(Spring Boot, Eclipse)_ New Spring Starter Project wizard shows "-1" instead of "demo" as default project name [#1927](https://github.com/spring-projects/spring-tools/issues/1927)
* _(Spring Boot, Eclipse)_ remember the scope in the spring symbols dialog [#1423](https://github.com/spring-projects/spring-tools/issues/1423)

## 2026-07-29 (5.3.0 RELEASE, incl. language servers version 2.3.0)

#### important highlights

* _(Spring Boot)_ **Accurate Validation:** Fixed false positive lints, inner record bean misdetection, and native query checks.
* _(Spring Boot)_ **Code Modernization:** Switched from `RestTemplate` to `RestClient` and cleaned up legacy dependencies.
* _(Spring Boot)_ **Enhanced Stability:** Resolved Boot MCP startup crashes, Eclipse AOT errors, and JMX connection bugs.

#### all fixes and improvements in detail

* _(Spring Boot)_ Update org.json embedded into commons and boot LS [#1941](https://github.com/spring-projects/spring-tools/issues/1941)
* _(Spring Boot)_ Native query validation does not accept a numbered parameter as `limit` argument [#1938](https://github.com/spring-projects/spring-tools/issues/1938)
* _(Spring Boot)_ Replace `RestTemplate` with `RestClient` [#1935](https://github.com/spring-projects/spring-tools/issues/1935)
* _(Spring Boot)_ Remove Claude plugin LSP leftovers [#1933](https://github.com/spring-projects/spring-tools/issues/1933)
* _(Spring Boot)_ Local process JMX connection should not use socket port [#1931](https://github.com/spring-projects/spring-tools/issues/1931)
* _(Spring Boot)_ OpenRewrite recipe deserialization from json [#1928](https://github.com/spring-projects/spring-tools/issues/1928)
* _(Spring Boot)_ inner records are identified as beans [#1917](https://github.com/spring-projects/spring-tools/issues/1917)
* _(Spring Boot)_ version validation doesn't take forth segment into account [#1916](https://github.com/spring-projects/spring-tools/issues/1916)
* _(Spring Boot)_ NPE in Boot MCP startup [#1912](https://github.com/spring-projects/spring-tools/issues/1912)
* _(Spring Boot)_ [validation] False positive for [JAVA\_PUBLIC\_BEAN\_METHOD] lint warning [#1911](https://github.com/spring-projects/spring-tools/issues/1911)
* _(Spring Boot)_ refresh AOT metadata for repository throws error in Eclipse [#1910](https://github.com/spring-projects/spring-tools/issues/1910)

## 2026-06-10 (5.2.0 RELEASE, incl. language servers version 2.2.0)

#### important highlights

* _(Spring Boot)_ **Claude Code Plugin (Experimental)**: introduced a new experimental plugin for Claude Code. To avoid conflicts with the Java Language Server, this plugin relies on the MCP protocol and provides:
  * **Embedded MCP Server**: exposes Spring Boot-specific tools and resources to the LLM.
  * **Skills**: a set of Claude Code skills (such as validation and quickfixes) to interact seamlessly with your Spring Boot projects.
  For installation instructions, please see the [Claude Code Plugin README](https://github.com/spring-projects/spring-tools/tree/main/claude-plugins/spring-tools#readme).
* _(Spring Boot)_ **Embedded MCP Server**: added more capabilities and automatic configuration (Eclipse Copilot) for the embedded MCP server
* _(Spring Boot)_ **Spring AI Support**: added overall support for Spring AI
* _(Spring Boot)_ **Maven Repository Validation**: added and polished maven repository-based version validation and latest patch quick fix based on build file configured repos
* _(Spring Boot)_ **Type-Safe Property References**: enhanced support for dealing with multiple references and refactoring string-based properties to type-safe ones
* _(Spring Boot)_ **Spring Indexer and AOT**: removed deprecated symbol indexing, improved JDK 25 AOT cache usage, and refined AOT repository code lens positioning

#### updates to the Spring Tools for Eclipse distribution

* updated to the latest Eclipse 2026-06 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

* _(Spring Boot Eclipse)_ [regression] add new starter doesn't modify the `pom.xml` file anymore [#1906](https://github.com/spring-projects/spring-tools/issues/1906)
* _(Spring Boot)_ polish maven repository based version validation [#1899](https://github.com/spring-projects/spring-tools/issues/1899)
* _(Spring Boot)_ add maven repository based version validation [#1892](https://github.com/spring-projects/spring-tools/issues/1892)
* _(Spring Boot)_ add more capabilities to the embedded MCP server [#1882](https://github.com/spring-projects/spring-tools/issues/1882)
* _(Spring Boot)_ [aot repositories] align position of code lens with method declaration or annotation, not above the javadoc [#1874](https://github.com/spring-projects/spring-tools/issues/1874)
* _(Spring Boot)_ allow validation preferences to include parameter values for the validation [#1869](https://github.com/spring-projects/spring-tools/issues/1869)
* _(Spring Boot)_ [type-safe property references] deal with multiple references at once [#1860](https://github.com/spring-projects/spring-tools/issues/1860)
* _(Spring Boot)_ [spring ai] add overall support for Spring AI [#1857](https://github.com/spring-projects/spring-tools/issues/1857)
* _(Spring Boot)_ improve spring data query symbol label for multi-line text-block queries [#1856](https://github.com/spring-projects/spring-tools/issues/1856)
* _(Spring Boot)_ [spring indexer] remove deprecated symbol indexing [#1836](https://github.com/spring-projects/spring-tools/issues/1836)
* _(Spring Boot)_ [type-safe property references] support refactoring string-based to type-safe property references [#1827](https://github.com/spring-projects/spring-tools/issues/1827)
* _(Spring Boot)_ additional Spring indexer refactorings [#1825](https://github.com/spring-projects/spring-tools/issues/1825)
* _(Spring Boot)_ improve JDK 25 AOT cache usage [#1824](https://github.com/spring-projects/spring-tools/issues/1824)
* _(Spring Boot)_ [structure view] sorting of projects get out of sync when projects arrive async [#1821](https://github.com/spring-projects/spring-tools/issues/1821)
* _(Spring Boot)_ [structure view] initial delay when opening the view [#1690](https://github.com/spring-projects/spring-tools/issues/1690)
* _(Spring Boot)_ [mcp] automatically configure embedded mcp server (Eclipse Copilot) [#1598](https://github.com/spring-projects/spring-tools/issues/1598)
* _(Spring Boot)_ Web Config Path incorrectly annotated in Eclipse [#1891](https://github.com/spring-projects/spring-tools/issues/1891)
* _(Spring Boot)_ "Internal error" logged by Spring Boot Language Server [#1886](https://github.com/spring-projects/spring-tools/issues/1886)
* _(Spring Boot)_ [API Versioning] Spring Language Server Doesn't Recognise useVersionResolver() use for API Versioning [#1880](https://github.com/spring-projects/spring-tools/issues/1880)
* _(Spring Boot)_ Use JDT Refactoring instead OpenRewrite recipe for AOT generated query [#1865](https://github.com/spring-projects/spring-tools/issues/1865)
* _(Spring Boot)_ NPE thrown inside of updated indexer logic [#1855](https://github.com/spring-projects/spring-tools/issues/1855)
* _(Spring Boot)_ SQL syntax highlighting throws error [#1852](https://github.com/spring-projects/spring-tools/issues/1852)
* _(Spring Boot)_ Native query validation defaults to PostgreSQL when MariaDB and H2 driver in class path [#1839](https://github.com/spring-projects/spring-tools/issues/1839)
* _(Spring Boot)_ AOT Query escape chars [#1833](https://github.com/spring-projects/spring-tools/issues/1833)
* _(Spring Boot)_ auto completion of bean names for `@DependsOn` annotation is broken [#1829](https://github.com/spring-projects/spring-tools/issues/1829)
* _(Spring Boot)_ revalidation of OpenFeign config clients does not work all the time [#1804](https://github.com/spring-projects/spring-tools/issues/1804)

## 2026-03-18 (5.1.2 RELEASE, incl. language servers version 2.1.2)

#### all fixes and improvements in detail

* _(Spring Boot)_ [backport to 5.1.x] [structure view] initial delay when opening the view [#1876](https://github.com/spring-projects/spring-tools/issues/1876)
* _(Spring Boot)_ [backport to 5.1.x] remove outdated vscode ai agent definitions and code from extension [#1875](https://github.com/spring-projects/spring-tools/issues/1875)

## 2026-03-18 (5.1.1 RELEASE, incl. language servers version 2.1.1)

#### all fixes and improvements in detail

* _(Spring Boot)_ [backport] Native query validation defaults to PostgreSQL when MariaDB and H2 driver in class path [#1840](https://github.com/spring-projects/spring-tools/issues/1840)

## 2026-03-11 (5.1.0 RELEASE, incl. language servers version 2.1.0)

#### important highlights

* _(Spring Boot)_ **SQL Intelligence for JDBC**: adds syntax highlighting, validation, and multiline formatting for `@Query` annotations
* _(Spring Boot)_ **Modern Query Conversion**: supports automatic conversion of JDBC queries to Java 15+ text blocks for improved readability
* _(Spring Boot)_ **AOT Repository Support**: fixes and improvements for turning AOT queries into annotations and handling repository symbols
* _(Spring Boot)_ **Framework 7 API Versioning**: adds deep validation for property-based web configs, media types, and versioning syntax
* _(Spring Boot)_ **Functional Endpoint Indexing**: full support for indexing WebMvc functional endpoints and WebFlux builder patterns
* _(Spring Boot)_ **API Tooling Quick-Fixes**: new automated actions to add version configurations and resolve missing client classes
* _(Spring Boot)_ **Infrastructure**: leverages **JDK 25 AOT Cache** (CDS) to drastically reduce language server startup time—configurable via settings—and refines logging by adjusting default levels

#### updates to the Spring Tools for Eclipse distribution

* updated to the latest Eclipse 2026-03 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

* _(Spring Boot)_ switch structure view commands to be executed on separate thread pool [#1815](https://github.com/spring-projects/spring-tools/issues/1815)
* _(Spring Boot)_ Enable validation for queries inside JDBC query annotation [#1806](https://github.com/spring-projects/spring-tools/pull/1806)
* _(Spring Boot)_ support SQL syntax validation for Spring Data JDBC [#1805](https://github.com/spring-projects/spring-tools/issues/1805)
* _(Spring Boot)_ quick fix to add class to client configs [#1802](https://github.com/spring-projects/spring-tools/issues/1802)
* _(Spring Boot)_ add validation to flag `final` on `@Autowired` fields [#1782](https://github.com/spring-projects/spring-tools/issues/1782)
* _(Spring Boot)_ update lsp4j in language servers to `1.0.0` [#1781](https://github.com/spring-projects/spring-tools/issues/1781)
* _(Spring Boot)_ Rewrite snippet formatting based on styles detected [#1775](https://github.com/spring-projects/spring-tools/pull/1775)
* _(Spring Boot)_ use JDK 25 AOT Cache features to improve startup performance [#1774](https://github.com/spring-projects/spring-tools/issues/1774)
* _(Spring Boot)_ Enhancement Request: IDE Warning for Missing `@Validated` in Non-Controller Components [#1773](https://github.com/spring-projects/spring-tools/issues/1773)
* _(Spring Boot)_ take specific load balancer client configuration into account [#1770](https://github.com/spring-projects/spring-tools/issues/1770)
* _(Spring Boot)_ take media type style into account when indexing web api versioning configs [#1768](https://github.com/spring-projects/spring-tools/issues/1768)
* _(Spring Boot)_ enable web api validations for non-boot projects [#1767](https://github.com/spring-projects/spring-tools/issues/1767)
* _(Spring Boot)_ Api version qfix [#1765](https://github.com/spring-projects/spring-tools/pull/1765)
* _(Spring Boot)_ Add support for multiline query formatting in Query annotations [#1763](https://github.com/spring-projects/spring-tools/pull/1763)
* _(Spring Boot)_ Use Java text blocks for query conversion in Java 15+ [#1762](https://github.com/spring-projects/spring-tools/pull/1762)
* _(Spring Boot)_ [structure view] more fine-grained check for existing catalog files when adding default ones [#1759](https://github.com/spring-projects/spring-tools/issues/1759)
* _(Spring Boot)_ change default log levels of the language server [#1743](https://github.com/spring-projects/spring-tools/issues/1743)
* _(Spring Boot)_ log messages from language server appear in Error Log view in Eclipse [#1742](https://github.com/spring-projects/spring-tools/issues/1742)
* _(Spring Boot)_ add version validation for spring cloud (for linked generations) [#1740](https://github.com/spring-projects/spring-tools/issues/1740)
* _(Spring Boot)_ [structure view] unify labels for request mappings [#1738](https://github.com/spring-projects/spring-tools/issues/1738)
* _(Spring Boot)_ [structure view] symbol based child nodes should have an icon [#1737](https://github.com/spring-projects/spring-tools/issues/1737)
* _(Spring Boot)_ update splash screen for 2026 [#1736](https://github.com/spring-projects/spring-tools/issues/1736)
* _(Spring Boot)_ add validation to check for `@Configuration` on web config classes [#1728](https://github.com/spring-projects/spring-tools/issues/1728)
* _(Spring Boot)_ support SQL syntax highlighting for Spring Data JDBC [#1727](https://github.com/spring-projects/spring-tools/issues/1727)
* _(Spring Boot)_ [aot repositories] use text block when converting spring data jdbc query strings [#1726](https://github.com/spring-projects/spring-tools/issues/1726)
* _(Spring Boot)_ [framework 7] API versioning - take property-based web config into account for version syntax validation [#1718](https://github.com/spring-projects/spring-tools/issues/1718)
* _(Spring Boot)_ dependency tracker should be project-specific, not global [#1701](https://github.com/spring-projects/spring-tools/issues/1701)
* _(Spring Boot)_ add support for indexing functional web endpoints for webmvc [#1668](https://github.com/spring-projects/spring-tools/issues/1668)
* _(Spring Boot)_ add support for builder pattern for webflux functional endpoints [#1667](https://github.com/spring-projects/spring-tools/issues/1667)
* _(Spring Boot)_ [framework 7] API versioning - quick fix for adding version configuration [#1659](https://github.com/spring-projects/spring-tools/issues/1659)
* _(Spring Boot)_ Eclipse: Move LanguageServer Logging Preferences to Eclipse-Tree Element [#1487](https://github.com/spring-projects/spring-tools/issues/1487)
* _(Spring Boot)_ Consider to create "Spring" as View directory type [#1351](https://github.com/spring-projects/spring-tools/issues/1351)
* _(Spring Boot VSCode)_ [Performance] Use Webpack to build VSCode extensions [#1347](https://github.com/spring-projects/spring-tools/issues/1347)
* _(Spring Boot)_ `@Repository` causes duplicate symbols being created [#1812](https://github.com/spring-projects/spring-tools/issues/1812)
* _(Spring Boot)_ [aot repositories] turn into query throws exception [#1811](https://github.com/spring-projects/spring-tools/issues/1811)
* _(Spring Boot)_ Duplicate nodes in the "Logical Structure Tree" [#1810](https://github.com/spring-projects/spring-tools/issues/1810)
* _(Spring Boot)_ Rewrite quickfix doesn't resolve types coming from the same source folder [#1809](https://github.com/spring-projects/spring-tools/issues/1809)
* _(Spring Boot)_ indentation slightly off when turning AOT query into annotation [#1801](https://github.com/spring-projects/spring-tools/issues/1801)
* _(Spring Boot)_ symbol indexing causes duplicate symbols to appear when annotation appears multiple times [#1780](https://github.com/spring-projects/spring-tools/issues/1780)
* _(Spring Boot)_ VSCode writes to C:/dev/null [#1761](https://github.com/spring-projects/spring-tools/issues/1761)
* _(Spring Boot)_ IDE configuration metadata does not respect `@Name` annotation for property binding [#1751](https://github.com/spring-projects/spring-tools/issues/1751)
* _(Spring Boot)_ bean registrar validation flags warning when imported on application [#1749](https://github.com/spring-projects/spring-tools/issues/1749)
* _(Spring Boot)_ ai-related code lenses around Copilot do not show up [#1744](https://github.com/spring-projects/spring-tools/issues/1744)
* _(Spring Boot)_ improve error handing when jre classpath container doesn't seem to work [#1565](https://github.com/spring-projects/spring-tools/issues/1565)
* _(Spring Boot VSCode)_ [VSCode] Spring Boot extension live hover UI is broken [#1834](https://github.com/spring-projects/spring-tools/issues/1834)

#### known issues

* _(Eclipse)_: If importing of a Gradle project with an old Gradle Wrapper version into Eclipse fails it is likely because STS is running on Java 25 be default. Please specify "Java home" folder in the Gradle Project Import Wizard that points to the JDK/JRE version compatible with the Gradle Wrapper version.

## 2025-12-22 (5.0.1 RELEASE, incl. language servers version 2.0.1)

#### all fixes and improvements in detail

* _(Spring Boot Eclipse)_ [5.0.x] log messages from language server appear in Error Log view in Eclipse [#1747](https://github.com/spring-projects/spring-tools/issues/1747)
* _(Spring Boot)_ [5.0.x] ai-related code lenses around Copilot do not show up [#1746](https://github.com/spring-projects/spring-tools/issues/1746)
* _(Spring Boot Eclipse)_ [5.0.x] [v5 release nitpick] TM Terminal superseded by Terminal Feature in Eclipse 2025-12 [#1748](https://github.com/spring-projects/spring-tools/issues/1748)

## 2025-12-10 (5.0.0 RELEASE, incl. language servers version 2.0.0)

#### important highlights

* _(Spring Boot)_ Logical Structure view supporting jMolecules stereotypes
* _(Spring Boot)_ Spring Framework 7 and Boot 4 support: API versioning, `BeanRegistrar`, Spring Data AOT, JSpecify
* _(Spring Boot)_ AI Support: Copilot, Cursor IDE, embedded MCP server (experimental)
* _(Spring Boot)_ Leaner Spring Boot Language Server JAR

#### updates to the Spring Tools for Eclipse distribution

* updated to the latest Eclipse 2025-12 release including support for JDK 25 ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

* _(Spring Boot)_ [structure view] add expand/collapse all actions [#1689](https://github.com/spring-projects/spring-tools/issues/1689)
* _(Spring Boot)_ [structure view] icons for Eclipse variant don't work for dark mode [#1688](https://github.com/spring-projects/spring-tools/issues/1688)
* _(Spring Boot)_ update core open-rewrite to the latest version [#1678](https://github.com/spring-projects/spring-tools/issues/1678)
* _(Spring Boot)_ [structure view] main application package is not yet found for annotation declarations [#1675](https://github.com/spring-projects/spring-tools/issues/1675)
* _(Spring Boot)_ [structure view] projects disappear from structure view [#1677](https://github.com/spring-projects/spring-tools/issues/1677)
* _(Spring Boot)_ [structure view] create project structure view UI for Eclipse [#1493](https://github.com/spring-projects/spring-tools/issues/1493)
* _(Spring Boot)_ [structure view] create project structure view UI for VSCode [#1492](https://github.com/spring-projects/spring-tools/issues/1492)
* _(Spring Boot)_ [structure view] show details of types as sub-nodes [#1644](https://github.com/spring-projects/spring-tools/issues/1644)
* _(Spring Boot)_ [structure view] keep expanded/collapsed state of tree nodes when updating the tree [#1643](https://github.com/spring-projects/spring-tools/issues/1643)
* _(Spring Boot)_ [structure view] show catalog definition location when hovering over a stereotype node [#1642](https://github.com/spring-projects/spring-tools/issues/1642)
* _(Spring Boot)_ [structure view] allow users to define stereotypes in source code [#1640](https://github.com/spring-projects/spring-tools/issues/1640)
* _(Spring Boot)_ take BasePathAwareController into account as controller class [#1637](https://github.com/spring-projects/spring-tools/issues/1637)
* _(Spring Boot)_ [structural-view] Polish Modulith support [#1636](https://github.com/spring-projects/spring-tools/pull/1636)
* _(Spring Boot)_ take Lombok constructor annotations into account for `@Autowired` validation [#1635](https://github.com/spring-projects/spring-tools/issues/1635)
* _(Spring Boot)_ [structure view] performance optimizations [#1633](https://github.com/spring-projects/spring-tools/issues/1633)
* _(Spring Boot)_ [structural-view] UI polishing [#1632](https://github.com/spring-projects/spring-tools/pull/1632)
* _(Spring Boot)_ [structure view] add fallback to standard Spring stereotypes [#1630](https://github.com/spring-projects/spring-tools/issues/1630)
* _(Spring Boot)_ [structure view] allow users to select the groups to display [#1629](https://github.com/spring-projects/spring-tools/issues/1629)
* _(Spring Boot)_ [structure view] show all groups by default [#1628](https://github.com/spring-projects/spring-tools/issues/1628)
* _(Spring Boot)_ [structure view] fine-tune icons for tree nodes [#1627](https://github.com/spring-projects/spring-tools/issues/1627)
* _(Spring Boot)_ [structure view] update catalog registry when classpath changes [#1626](https://github.com/spring-projects/spring-tools/issues/1626)
* _(Spring Boot)_ Nesting in Spring symbols view [#1424](https://github.com/spring-projects/spring-tools/issues/1424)
* _(Spring Boot)_ add Spring Modulith layer in structural view [#1425](https://github.com/spring-projects/spring-tools/issues/1425)
* _(Spring Boot)_ [structure view] throws NPE when expanding node with non-stereotype subnode [#1708](https://github.com/spring-projects/spring-tools/issues/1708)
* _(Spring Boot)_ [structure view] Eclipse WIP version throws exception [#1686](https://github.com/spring-projects/spring-tools/issues/1686)
* _(Spring Boot)_ [structure view] enable symbol-based child nodes by default [#1717](https://github.com/spring-projects/spring-tools/issues/1717)
* _(Spring Boot)_ VSCode can't open files from Logical Structure [#1655](https://github.com/spring-projects/spring-tools/issues/1655)
* _(Spring Boot)_ [framework 7] API versioning - trigger re-validation when web config in property files changes [#1666](https://github.com/spring-projects/spring-tools/issues/1666)
* _(Spring Boot)_ [framework 7] API versioning - validation for version attribute (is versioning configured) - for property-based configs [#1658](https://github.com/spring-projects/spring-tools/issues/1658)
* _(Spring Boot)_ [framework 7] API versioning - validation for path segment configuration collision [#1657](https://github.com/spring-projects/spring-tools/issues/1657)
* _(Spring Boot)_ [framework 7] API versioning - add support for versioning when using WebFlux [#1654](https://github.com/spring-projects/spring-tools/issues/1654)
* _(Spring Boot)_ [framework 7] API versioning - take path prefix into account [#1652](https://github.com/spring-projects/spring-tools/issues/1652)
* _(Spring Boot)_ [framework 7] API versioning - take boot config via properties into account [#1650](https://github.com/spring-projects/spring-tools/issues/1650)
* _(Spring Boot)_ [framework 7] API versioning - validation for version attribute (is versioning configured) [#1649](https://github.com/spring-projects/spring-tools/issues/1649)
* _(Spring Boot)_ [framework 7] API versioning - validation for version attribute (parseable) [#1648](https://github.com/spring-projects/spring-tools/issues/1648)
* _(Spring Boot)_ [framework 7] add support for API versioning [#1600](https://github.com/spring-projects/spring-tools/issues/1600)
* _(Spring Boot)_ [framework 7] API versioning - version validation fails with non standard version values [#1665](https://github.com/spring-projects/spring-tools/issues/1665)
* _(Spring Boot)_ [jspecify] configure JSpecify automatically in Eclipse and VSCode [#1624](https://github.com/spring-projects/spring-tools/issues/1624)
* _(Spring Boot)_ [mcp] integrate a preference to enable/disable the embedded MCP server [#1621](https://github.com/spring-projects/spring-tools/issues/1621)
* _(Spring Boot)_ [mcp] integrate dynamic port assignment to embedded MCP server [#1620](https://github.com/spring-projects/spring-tools/issues/1620)
* _(Spring Boot)_ [aot repositories] adapt support to changed naming convention [#1617](https://github.com/spring-projects/spring-tools/issues/1617)
* _(Spring Boot)_ [aot repositories] improve generation of aot metadata [#1550](https://github.com/spring-projects/spring-tools/issues/1550)
* _(Spring Boot)_ [aot repositories] add support for Spring Data JDBC repositories in metadata codelenses [#1724](https://github.com/spring-projects/spring-tools/issues/1724)
* _(Spring Boot)_ [aot repositories] Cannot navigate to implementation in Gradle project [#1723](https://github.com/spring-projects/spring-tools/issues/1723)
* _(Spring Boot)_ unify `explain with...` across AI assistants [#1608](https://github.com/spring-projects/spring-tools/issues/1608)
* _(Spring Boot)_ [mcp] automatically configure embedded mcp server (Windsurf) [#1597](https://github.com/spring-projects/spring-tools/issues/1597)
* _(Spring Boot)_ [mcp] integrate tool calls into the embedded MCP server to deliver version and support range information [#1594](https://github.com/spring-projects/spring-tools/issues/1594)
* _(Spring Boot)_ [mcp] integrate basic MCP server into the language server [#1593](https://github.com/spring-projects/spring-tools/issues/1593)
* _(Spring Boot)_ update splash screen for new major version [#1592](https://github.com/spring-projects/spring-tools/issues/1592)
* _(Misc)_ simplify the update site and download URLs [#1591](https://github.com/spring-projects/spring-tools/issues/1591)
* _(Spring Boot)_ [validation] detect path in controller annotation param [#1582](https://github.com/spring-projects/spring-tools/issues/1582)
* _(Spring Boot)_ [validation] `@Value` annotations with classpath should be of type `Resource` or similar [#1581](https://github.com/spring-projects/spring-tools/issues/1581)
* _(Misc)_ test tycho 5 [#1568](https://github.com/spring-projects/spring-tools/issues/1568)
* _(Spring Boot VSCode)_ Introduce dedicated Explorer pane for stable Spring outline [#1537](https://github.com/spring-projects/spring-tools/issues/1537)
* _(Spring Boot)_ [validation] add quickfix to move detected path in controller annotation [#1656](https://github.com/spring-projects/spring-tools/issues/1656)
* _(Spring Boot)_ [functional endpoints] code lens to convert static method usage to builder pattern [#1707](https://github.com/spring-projects/spring-tools/issues/1707)
* _(Spring Boot)_ semantic token highlights cause broken highlighting in java editor [#1714](https://github.com/spring-projects/spring-tools/issues/1714)
* _(Spring Boot)_ UnsupportedOperationException [#1703](https://github.com/spring-projects/spring-tools/issues/1703)
* _(Spring Boot)_ modulith service breaks for projects using JDK25 [#1699](https://github.com/spring-projects/spring-tools/issues/1699)
* _(Spring Boot)_ reading support ranges from spring.io API throws exception [#1692](https://github.com/spring-projects/spring-tools/issues/1692)
* _(Spring Boot)_ [exception from inside jdt ls] Pending response rejected since connection got disposed [#1683](https://github.com/spring-projects/spring-tools/issues/1683)
* _(Spring Boot)_ spring tools related exceptions thrown inside of the Java language server [#1680](https://github.com/spring-projects/spring-tools/issues/1680)
* _(Spring Boot)_ NullPointerException: Cannot invoke "org.eclipse.core.resources.IResourceDelta.getResource()" because "resourceDelta" is null [#1679](https://github.com/spring-projects/spring-tools/issues/1679)
* _(Spring Boot)_ YAML editor barfs on sequences [#1660](https://github.com/spring-projects/spring-tools/issues/1660)
* _(Spring Boot)_ java.lang.NoClassDefFoundError: com/sun/tools/javac/code/Type$UnknownType while perform quickfix for "Unnecessary path variable definition" [#1641](https://github.com/spring-projects/spring-tools/issues/1641)
* _(Spring Boot)_ language server throws NPE [#1639](https://github.com/spring-projects/spring-tools/issues/1639)
* _(Spring Boot)_ language server throws NumberFormatException [#1638](https://github.com/spring-projects/spring-tools/issues/1638)
* _(Spring Boot)_ PostgreSQL syntax highlighting doesn't recognize jsonb question mark (?) operator [#1614](https://github.com/spring-projects/spring-tools/issues/1614)
* _(Spring Boot Eclipse)_ Spring Boot Language Server does not start under Eclipse [#1611](https://github.com/spring-projects/spring-tools/issues/1611)
* _(Spring Boot)_ correct property values from enums are sometimes flagged as error [#1605](https://github.com/spring-projects/spring-tools/issues/1605)
* _(Spring Boot)_ Request workspace/executeCommand failed [#1018](https://github.com/spring-projects/spring-tools/issues/1018)
* _(Spring Boot)_ language server throws `StringIndexOutOfBoundsException` [#1730](https://github.com/spring-projects/spring-tools/issues/1730)
* _(Spring Boot)_ content-assist seems to be broken in Eclipse (adds a return statement somehow) [#1729](https://github.com/spring-projects/spring-tools/issues/1729)

#### known issues

* _(Eclipse)_: If importing of a Gradle project with an old Gradle Wrapper version into Eclipse fails it is likely because STS is running on Java 25 be default. Please specify "Java home" folder in the Gradle Project Import Wizard that points to the JDK/JRE version compatible with the Gradle Wrapper version.
* _(Spring Boot)_: Support for Spring Boot major and minor version upgrades via OpenRewrite recipes is removed. We recommend
use the Maven or Gradle plugins on the command line instead.



## 2025-12-02 (5.0.0 RC2, incl. language servers version 2.0.0 RC2)

#### all fixes and improvements in detail

* _(Spring Boot)_ [structure view] enable symbol-based child nodes by default [#1717](https://github.com/spring-projects/spring-tools/issues/1717)
* _(Spring Boot)_ [aot repositories] improve generation of aot metadata [#1550](https://github.com/spring-projects/spring-tools/issues/1550)

## 2025-11-18 (5.0.0 RC1, incl. language servers version 2.0.0 RC1)

#### important highlights

* _(Spring Boot)_ Logical Structure view supporting jMolecules stereotypes
* _(Spring Boot)_ Spring Framework 7 and Boot 4 support: API versioning, `BeanRegistrar`, Spring Data AOT, JSpecify
* _(Spring Boot)_ AI Support: Copilot, Cursor IDE, embedded MCP server (experimental)
* _(Spring Boot)_ Leaner Spring Boot Language Server JAR

#### updates to the Spring Tools for Eclipse distribution

* updated to the latest Eclipse 2025-12 milestones (including support for JDK 25)

#### all fixes and improvements in detail

- _(Spring Boot)_ [structure view] add expand/collapse all actions [#1689](https://github.com/spring-projects/spring-tools/issues/1689)
- _(Spring Boot)_ [structure view] icons for Eclipse variant don't work for dark mode [#1688](https://github.com/spring-projects/spring-tools/issues/1688)
- _(Spring Boot)_ update core open-rewrite to the latest version [#1678](https://github.com/spring-projects/spring-tools/issues/1678)
- _(Spring Boot)_ [structure view] main application package is not yet found for annotation declarations [#1675](https://github.com/spring-projects/spring-tools/issues/1675)
- _(Spring Boot)_ [structure view] projects disappear from structure view [#1677](https://github.com/spring-projects/spring-tools/issues/1677)
- _(Spring Boot)_ [structure view] create project structure view UI for Eclipse [#1493](https://github.com/spring-projects/spring-tools/issues/1493)
- _(Spring Boot)_ [structure view] create project structure view UI for VSCode [#1492](https://github.com/spring-projects/spring-tools/issues/1492)
- _(Spring Boot)_ [structure view] show details of types as sub-nodes [#1644](https://github.com/spring-projects/spring-tools/issues/1644)
- _(Spring Boot)_ [structure view] keep expanded/collapsed state of tree nodes when updating the tree [#1643](https://github.com/spring-projects/spring-tools/issues/1643)
- _(Spring Boot)_ [structure view] show catalog definition location when hovering over a stereotype node [#1642](https://github.com/spring-projects/spring-tools/issues/1642)
- _(Spring Boot)_ [structure view] allow users to define stereotypes in source code [#1640](https://github.com/spring-projects/spring-tools/issues/1640)
- _(Spring Boot)_ take BasePathAwareController into account as controller class [#1637](https://github.com/spring-projects/spring-tools/issues/1637)
- _(Spring Boot)_ [structural-view] Polish Modulith support [#1636](https://github.com/spring-projects/spring-tools/pull/1636)
- _(Spring Boot)_ take Lombok constructor annotations into account for `@Autowired` validation [#1635](https://github.com/spring-projects/spring-tools/issues/1635)
- _(Spring Boot)_ [structure view] performance optimizations [#1633](https://github.com/spring-projects/spring-tools/issues/1633)
- _(Spring Boot)_ [structural-view] UI polishing [#1632](https://github.com/spring-projects/spring-tools/pull/1632)
- _(Spring Boot)_ [structure view] add fallback to standard Spring stereotypes [#1630](https://github.com/spring-projects/spring-tools/issues/1630)
- _(Spring Boot)_ [structure view] allow users to select the groups to display [#1629](https://github.com/spring-projects/spring-tools/issues/1629)
- _(Spring Boot)_ [structure view] show all groups by default [#1628](https://github.com/spring-projects/spring-tools/issues/1628)
- _(Spring Boot)_ [structure view] fine-tune icons for tree nodes [#1627](https://github.com/spring-projects/spring-tools/issues/1627)
- _(Spring Boot)_ [structure view] update catalog registry when classpath changes [#1626](https://github.com/spring-projects/spring-tools/issues/1626)
- _(Spring Boot)_ Nesting in Spring symbols view [#1424](https://github.com/spring-projects/spring-tools/issues/1424)
- _(Spring Boot)_ add Spring Modulith layer in structural view [#1425](https://github.com/spring-projects/spring-tools/issues/1425)
- _(Spring Boot)_ [structure view] throws NPE when expanding node with non-stereotype subnode [#1708](https://github.com/spring-projects/spring-tools/issues/1708)
- _(Spring Boot)_ [structure view] Eclipse WIP version throws exception [#1686](https://github.com/spring-projects/spring-tools/issues/1686)
- _(Spring Boot)_ VSCode can't open files from Logical Structure [#1655](https://github.com/spring-projects/spring-tools/issues/1655)
- _(Spring Boot)_ [framework 7] API versioning - trigger re-validation when web config in property files changes [#1666](https://github.com/spring-projects/spring-tools/issues/1666)
- _(Spring Boot)_ [framework 7] API versioning - validation for version attribute (is versioning configured) - for property-based configs [#1658](https://github.com/spring-projects/spring-tools/issues/1658)
- _(Spring Boot)_ [framework 7] API versioning - validation for path segment configuration collision [#1657](https://github.com/spring-projects/spring-tools/issues/1657)
- _(Spring Boot)_ [framework 7] API versioning - add support for versioning when using WebFlux [#1654](https://github.com/spring-projects/spring-tools/issues/1654)
- _(Spring Boot)_ [framework 7] API versioning - take path prefix into account [#1652](https://github.com/spring-projects/spring-tools/issues/1652)
- _(Spring Boot)_ [framework 7] API versioning - take boot config via properties into account [#1650](https://github.com/spring-projects/spring-tools/issues/1650)
- _(Spring Boot)_ [framework 7] API versioning - validation for version attribute (is versioning configured) [#1649](https://github.com/spring-projects/spring-tools/issues/1649)
- _(Spring Boot)_ [framework 7] API versioning - validation for version attribute (parseable) [#1648](https://github.com/spring-projects/spring-tools/issues/1648)
- _(Spring Boot)_ [framework 7] add support for API versioning [#1600](https://github.com/spring-projects/spring-tools/issues/1600)
- _(Spring Boot)_ [framework 7] API versioning - version validation fails with non standard version values [#1665](https://github.com/spring-projects/spring-tools/issues/1665)
- _(Spring Boot)_ [jspecify] configure JSpecify automatically in Eclipse and VSCode [#1624](https://github.com/spring-projects/spring-tools/issues/1624)
- _(Spring Boot)_ [mcp] integrate a preference to enable/disable the embedded MCP server [#1621](https://github.com/spring-projects/spring-tools/issues/1621)
- _(Spring Boot)_ [mcp] integrate dynamic port assignment to embedded MCP server [#1620](https://github.com/spring-projects/spring-tools/issues/1620)
- _(Spring Boot)_ [aot repositories] adapt support to changed naming convention [#1617](https://github.com/spring-projects/spring-tools/issues/1617)
- _(Spring Boot)_ unify `explain with...` across AI assistants [#1608](https://github.com/spring-projects/spring-tools/issues/1608)
- _(Spring Boot)_ [mcp] automatically configure embedded mcp server (Windsurf) [#1597](https://github.com/spring-projects/spring-tools/issues/1597)
- _(Spring Boot)_ [mcp] integrate tool calls into the embedded MCP server to deliver version and support range information [#1594](https://github.com/spring-projects/spring-tools/issues/1594)
- _(Spring Boot)_ [mcp] integrate basic MCP server into the language server [#1593](https://github.com/spring-projects/spring-tools/issues/1593)
- _(Spring Boot)_ update splash screen for new major version [#1592](https://github.com/spring-projects/spring-tools/issues/1592)
- _(Misc)_ simplify the update site and download URLs [#1591](https://github.com/spring-projects/spring-tools/issues/1591)
- _(Spring Boot)_ [validation] detect path in controller annotation param [#1582](https://github.com/spring-projects/spring-tools/issues/1582)
- _(Spring Boot)_ [validation] `@Value` annotations with classpath should be of type `Resource` or similar [#1581](https://github.com/spring-projects/spring-tools/issues/1581)
- _(Misc)_ test tycho 5 [#1568](https://github.com/spring-projects/spring-tools/issues/1568)
- _(Spring Boot VSCode)_ Introduce dedicated Explorer pane for stable Spring outline [#1537](https://github.com/spring-projects/spring-tools/issues/1537)
- _(Spring Boot)_ [validation] add quickfix to move detected path in controller annotation [#1656](https://github.com/spring-projects/spring-tools/issues/1656)
- _(Spring Boot)_ [functional endpoints] code lens to convert static method usage to builder pattern [#1707](https://github.com/spring-projects/spring-tools/issues/1707)
- _(Spring Boot)_ semantic token highlights cause broken highlighting in java editor [#1714](https://github.com/spring-projects/spring-tools/issues/1714)
- _(Spring Boot)_ UnsupportedOperationException [#1703](https://github.com/spring-projects/spring-tools/issues/1703)
- _(Spring Boot)_ modulith service breaks for projects using JDK25 [#1699](https://github.com/spring-projects/spring-tools/issues/1699)
- _(Spring Boot)_ reading support ranges from spring.io API throws exception [#1692](https://github.com/spring-projects/spring-tools/issues/1692)
- _(Spring Boot)_ [exception from inside jdt ls] Pending response rejected since connection got disposed [#1683](https://github.com/spring-projects/spring-tools/issues/1683)
- _(Spring Boot)_ spring tools related exceptions thrown inside of the Java language server [#1680](https://github.com/spring-projects/spring-tools/issues/1680)
- _(Spring Boot)_ NullPointerException: Cannot invoke "org.eclipse.core.resources.IResourceDelta.getResource()" because "resourceDelta" is null [#1679](https://github.com/spring-projects/spring-tools/issues/1679)
- _(Spring Boot)_ YAML editor barfs on sequences [#1660](https://github.com/spring-projects/spring-tools/issues/1660)
- _(Spring Boot)_ java.lang.NoClassDefFoundError: com/sun/tools/javac/code/Type$UnknownType while perform quickfix for "Unnecessary path variable definition" [#1641](https://github.com/spring-projects/spring-tools/issues/1641)
- _(Spring Boot)_ language server throws NPE [#1639](https://github.com/spring-projects/spring-tools/issues/1639)
- _(Spring Boot)_ language server throws NumberFormatException [#1638](https://github.com/spring-projects/spring-tools/issues/1638)
- _(Spring Boot)_ PostgreSQL syntax highlighting doesn't recognize jsonb question mark (?) operator [#1614](https://github.com/spring-projects/spring-tools/issues/1614)
- _(Spring Boot Eclipse)_ Spring Boot Language Server does not start under Eclipse [#1611](https://github.com/spring-projects/spring-tools/issues/1611)
- _(Spring Boot)_ correct property values from enums are sometimes flagged as error [#1605](https://github.com/spring-projects/spring-tools/issues/1605)
- _(Spring Boot)_ Request workspace/executeCommand failed [#1018](https://github.com/spring-projects/spring-tools/issues/1018)

#### known issues

* _(Eclipse)_: If importing of a Gradle project with an old Gradle Wrapper version into Eclipse fails it is likely because STS is running on Java 25 be default. Please specify "Java home" folder in the Gradle Project Import Wizard that points to the JDK/JRE version compatible with the Gradle Wrapper version.
* _(Spring Boot)_: Support for Spring Boot major and minor version upgrades via OpenRewrite recipes got removed. We recommend
use the Maven or Gradle plugins on the command line instead.

## 2025-11-10 (4.32.2 RELEASE, incl. language servers version 1.64.1)

#### all fixes and improvements in detail
- _(Eclipse)_ Mouse and Keyboard Text Selection Visually Broken in STS on macOS [#1709](https://github.com/spring-projects/spring-tools/issues/1709)

## 2025-10-29 (4.32.1 RELEASE, incl. language servers version 1.64.1)

#### all fixes and improvements in detail
- _(Spring Boot)_ [backport] language server throws NumberFormatException [#1696](https://github.com/spring-projects/spring-tools/issues/1696)
- _(Spring Boot)_ [backport] NullPointerException: Cannot invoke "org.eclipse.core.resources.IResourceDelta.getResource()" because "resourceDelta" is null [#1695](https://github.com/spring-projects/spring-tools/issues/1695)
- _(Spring Boot)_ [backport] YAML editor barfs on sequences [#1694](https://github.com/spring-projects/spring-tools/issues/1694)
- _(Spring Boot)_ [backport] reading support ranges from spring.io API throws exception [#1693](https://github.com/spring-projects/spring-tools/issues/1693)

## 2025-09-10 (4.32.0 RELEASE, incl. language servers version 1.64.0)

#### all fixes and improvements in detail
- _(Spring Boot)_ [backport to 4.x] [aot repositories] adapt support to changed naming convention [#1622](https://github.com/spring-projects/spring-tools/issues/1622)
- _(Spring Boot)_ PostgreSQL syntax highlighting doesn't recognize jsonb question mark (?) operator [#1615](https://github.com/spring-projects/spring-tools/issues/1615)
- _(Spring Boot)_ [backport into 4.x] correct property values from enums are sometimes flagged as error [#1606](https://github.com/spring-projects/spring-tools/issues/1606)
- _(Spring Boot, Eclipse)_ [backport] Spring Boot Language Server does not start under Eclipse [#1618](https://github.com/spring-projects/spring-tools/issues/1618)

## 2025-09-10 (4.32.0 RELEASE, incl. language servers version 1.64.0)

#### updates to the Spring Tools for Eclipse distribution

* updated to Eclipse 2025-09 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

- _(Spring Boot)_ [backport to 4.x] [aot repositories] adapt support to changed naming convention [#1622](https://github.com/spring-projects/spring-tools/issues/1622)
- _(Spring Boot)_ PostgreSQL syntax highlighting doesn't recognize jsonb question mark (?) operator [#1615](https://github.com/spring-projects/spring-tools/issues/1615)
- _(Spring Boot)_ [backport into 4.x] correct property values from enums are sometimes flagged as error [#1606](https://github.com/spring-projects/spring-tools/issues/1606)
- _(Spring Boot, Eclipse)_ [backport] Spring Boot Language Server does not start under Eclipse [#1618](https://github.com/spring-projects/spring-tools/issues/1618)

## 2025-06-11 (4.31.0 RELEASE, incl. language servers version 1.63.0)

#### important highlights

* _(Spring Boot)_ Spring Data repositories generated queries CodeLenses with AOT enabled
* _(Spring Boot)_ Spring Boot 3.5 upgrade (build files and properties only)
* _(Spring Boot)_ Hierarchical document symbols supported in both VSCode and Eclipse

#### updates to the Spring Tools for Eclipse distribution

* updated to Eclipse 2025-06 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

* _(Spring Boot)_ show document symbols tree expanded by default [#1564](https://github.com/spring-projects/spring-tools/issues/1564)
* _(Spring Boot)_ enable hierarchical document symbols and workspace symbols from index by default [#1557](https://github.com/spring-projects/spring-tools/issues/1557)
* _(Spring Boot - Eclipse)_ support hierarchical document symbols in Spring symbols views [#1555](https://github.com/spring-projects/spring-tools/issues/1555)
* _(Spring Boot)_ [aot repositories] provide go to definition support [#1552](https://github.com/spring-projects/spring-tools/issues/1552)
* _(Spring Boot)_ [aot repositories] add tests for code lenses and index elements + symbols when aot repository metadata is around [#1548](https://github.com/spring-projects/spring-tools/issues/1548)
* _(Spring Boot)_ [aot repositories] add quick fix to turn generated query into manual query annotation [#1547](https://github.com/spring-projects/spring-tools/issues/1547)
* _(Spring Boot)_ [aot repositories] do not show generated query statement when query annotation exists on query method [#1546](https://github.com/spring-projects/spring-tools/issues/1546)
* _(Spring Boot)_ [aot repositories] enable query statement extraction for MongoDB queries [#1545](https://github.com/spring-projects/spring-tools/issues/1545)
* _(Spring Boot)_ [aot repositories] add preference to show/hide code lenses for query methods [#1544](https://github.com/spring-projects/spring-tools/issues/1544)
* _(Spring Boot)_ [aot repositories] implement more precise method signature matching [#1543](https://github.com/spring-projects/spring-tools/issues/1543)
* _(Spring Boot)_ Symbols view should nest elements by their surrounding scope [#1431](https://github.com/spring-projects/spring-tools/issues/1431)
* _(Spring Boot)_ remove wrong support for function beans in indexer [#1572](https://github.com/spring-projects/spring-tools/issues/1572)
* _(Spring Boot - Eclipse)_ duplicated quickfixes while editing Java source [#1571](https://github.com/spring-projects/spring-tools/issues/1571)
* _(Spring Boot - Eclipse)_ NPE showing up in Eclipse [#1570](https://github.com/spring-projects/spring-tools/issues/1570)
* _(Spring Boot)_ Spring Boot 3.5.x upgrade recipe and UI support [#1561](https://github.com/spring-projects/spring-tools/issues/1561)
* _(Spring Boot)_ property key completions include duplicates [#1560](https://github.com/spring-projects/spring-tools/issues/1560)
* _(Spring Boot - Eclipse)_ Boot Dashboard regression in 2025-06M1: Failed to create the part's controls - java.lang.NoSuchFieldError: Class org.eclipse.jdt.internal.ui.JavaPluginImages does not have member field 'org.eclipse.jface.resource.ImageDescriptor DESC\_DLCL\_FILTER' [#1558](https://github.com/spring-projects/spring-tools/issues/1558)
* _(Spring Boot - Eclipse)_ update to  renamed product doesn't work (completely) [#1540](https://github.com/spring-projects/spring-tools/issues/1540)

#### known issues

* _(Eclipse)_: installing the release into an existing Eclipse 2025-03 installation can cause the EclEmma plugin to not work anymore afterwards. In case you come across an issue like this, please update EclEmma to the latest version (>= 3.1.10), e.g. via `Install New Software` and using `https://download.eclipse.org/eclemma/releases/3.1.10/`.

## 2025-04-23 (4.30.0 RELEASE, incl. language servers version 1.62.0)

#### important highlights

* _(Spring Boot - Eclipse)_ Embedded into Java source code JPQL/SQL queries syntax highlighting in Java editor
* _(Spring Boot)_ Support for new functional bean registrations via BeanRegistrar, coming in Spring Framework 7
* _(Spring Boot)_ Improvements to Bean Injection completion proposals

#### updates to the Spring Tools for Eclipse distribution

* early access builds available for Eclipse 2025-06 milestone builds
* branding updates, moving from `Spring Tool Suite 4` towards just `Spring Tools` and `Spring Tools for Eclipse`

#### all fixes and improvements in detail

* _(Spring Boot - Eclipse)_ syntax highlighting for embedded languages (SpEL, JPQL, SQL, HQL, etc.) inside of Java editor (in Eclipse) [#1235](https://github.com/spring-projects/spring-tools/issues/1235)
* _(Spring Boot)_ adjust and enhance `NotRegisteredBeansReconciler` [#1530](https://github.com/spring-projects/spring-tools/issues/1530)
* _(Spring Boot)_ [spring framework 7] add validation to check for `@Component` like annotations on bean registrars [#1523](https://github.com/spring-projects/spring-tools/issues/1523)
* _(Spring Boot)_ [spring framework 7] add preference for new bean registrar validation [#1522](https://github.com/spring-projects/spring-tools/issues/1522)
* _(Spring Boot)_ No Syntax highlighting for queries in a `@NativeQuery` [#1502](https://github.com/spring-projects/spring-tools/issues/1502)
* _(Spring Boot)_ [spring framework 7] add validation + quickfixes to identify new BeanRegistrars that are not imported [#1499](https://github.com/spring-projects/spring-tools/issues/1499)
* _(Spring Boot)_ [spring framework 7] add support for indexing functional bean registrations via BeanRegistrar [#1498](https://github.com/spring-projects/spring-tools/issues/1498)
* _(Spring Boot)_ `NotRegisteredBeansReconciler` doesn't take factory files into account anymore [#1529](https://github.com/spring-projects/spring-tools/issues/1529)
* _(Spring Boot)_ [bean completion proposals] avoid duplicate proposals [#1519](https://github.com/spring-projects/spring-tools/issues/1519)
* _(Spring Boot)_ [bean completion proposals] completions show up at class level [#1528](https://github.com/spring-projects/spring-tools/issues/1528)
* _(Spring Boot)_ [bean completion proposals] bean completion does not show up [#1501](https://github.com/spring-projects/spring-tools/issues/1501)
* _(Spring Boot)_ Polish visualization of repository nodes in Spring outline [#1536](https://github.com/spring-projects/spring-tools/issues/1536)
* _(Spring Boot)_ [structure view] add properties as children to configuration property nodes [#1494](https://github.com/spring-projects/spring-tools/issues/1494)
* _(Spring Boot)_ replace remaining occurrences of `Spring Tools 4` with `Spring Tools` [#1459](https://github.com/spring-projects/spring-tools/issues/1459)
* _(Spring Boot - Eclipse)_ Main class outside project not found [#1437](https://github.com/spring-projects/spring-tools/issues/1437)
* _(Spring Boot)_ update `jdt.core` to `3.41.0` [#1539](https://github.com/spring-projects/spring-tools/issues/1539)
* _(Spring Boot)_ `ConcurrentModificationException` thrown while removing project [#1535](https://github.com/spring-projects/spring-tools/issues/1535)
* _(Spring Boot)_ stop showing progress when exception happens deep inside the language server [#1510](https://github.com/spring-projects/spring-tools/issues/1510)
* _(Spring Boot)_ cleanup messages to `Error Log View` [#1515](https://github.com/spring-projects/spring-tools/issues/1515)
* _(Concourse)_ Unknown property 'url' for type 'VaultConfig' vscode-concourse(YamlSchemaProblem) [#1534](https://github.com/spring-projects/spring-tools/issues/1534)

## 2025-03-19 (4.29.1 RELEASE, incl. language server version 1.61.1)

#### important highlights

* _(Spring Boot)_ Spring Boot completion proposals show up at higher priority than regular Java proposals

#### all fixes and improvements in detail

* _(Spring Boot)_ [bean completion proposals] completion proposals show up at higher priority than regular Java proposals [#1505](https://github.com/spring-projects/spring-tools/issues/1505)
* _(Spring Boot)_ Fine grain locking to avoid deadlocks in CU cache [#1509](https://github.com/spring-projects/spring-tools/pull/1509)
* _(Spring Boot)_ More false positive SQL errors [#1504](https://github.com/spring-projects/spring-tools/issues/1504)
* _(Spring Boot)_ Opening brackets causes suggestion box to appear unwanted [#1511](https://github.com/spring-projects/spring-tools/issues/1511)

## 2025-03-12 (4.29.0 RELEASE, incl. language servers version 1.61.0)

#### important highlights

* _(Spring Boot)_ Early access: inject bean completion proposal available in Spring components
* _(Spring Boot)_ Experimental Spring structural view in the outline (Work in Progress, available in VSCode only)

#### updates to the Spring Tools for Eclipse distribution

* updated to Eclipse 2025-03 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

* _(Spring Boot)_ [structure view] add query methods as children to repository nodes [#1491](https://github.com/spring-projects/spring-tools/issues/1491)
* _(Spring Boot)_ [structural view] add on/off preference for structural outline [#1490](https://github.com/spring-projects/spring-tools/issues/1490)
* _(Spring Boot)_ bean completion proposal [#1325](https://github.com/spring-projects/spring-tools/pull/1325)
* _(Spring Boot)_ Inject a bean completion proposal [#1196](https://github.com/spring-projects/spring-tools/issues/1196)
* _(Spring Boot)_ do not create repository bean symbols for `@NoRepositoryBean` annotated types [#1500](https://github.com/spring-projects/spring-tools/issues/1500)
* _(Spring Boot)_ [bean completion proposals] add on/off preference [#1489](https://github.com/spring-projects/spring-tools/issues/1489)
* _(Spring Boot)_ [bean completion proposals] already having a field with the name of the bean causes weird results [#1488](https://github.com/spring-projects/spring-tools/issues/1488)
* _(Spring Boot)_ [bean completion proposals] polish the proposal appearance in the completion list [#1485](https://github.com/spring-projects/spring-tools/issues/1485)
* _(Spring Boot)_ [bean completion proposals] need to polish result when invoking autowire bean completion inside of constructor [#1484](https://github.com/spring-projects/spring-tools/issues/1484)
* _(Spring Boot)_ [bean completion proposals] autowire bean proposals do not show up before statements [#1483](https://github.com/spring-projects/spring-tools/issues/1483)
* _(Spring Boot)_ [bean completion proposals] shout not include own class in proposals [#1476](https://github.com/spring-projects/spring-tools/issues/1476)
* _(Spring Boot)_ [bean completion proposals] proposals should show up for `this.` prefix [#1470](https://github.com/spring-projects/spring-tools/issues/1470)
* _(Spring Boot)_ [bean completion proposals] proposals should show up for empty prefix [#1469](https://github.com/spring-projects/spring-tools/issues/1469)
* _(Spring Boot)_ [bean completion proposals] assignment in constructor not generated [#1497](https://github.com/spring-projects/spring-tools/issues/1497)
* _(Spring Boot)_ [bean completion proposals] completion proposals sometimes do not show up [#1475](https://github.com/spring-projects/spring-tools/issues/1475)
* _(Spring Boot)_ [bean completion proposals] bean proposal filtering on language server side prevents proposals from showing up [#1471](https://github.com/spring-projects/spring-tools/issues/1471)
* _(Spring Boot)_ [bean completion proposals] beans of type `Object` results in no constructor param being generated [#1468](https://github.com/spring-projects/spring-tools/issues/1468)
* _(Spring Boot)_ [events] take event type attribute into account when indexing event listeners [#1465](https://github.com/spring-projects/spring-tools/issues/1465)
* _(Spring Boot)_ correctly deal with concatenated values in annotation attributes [#1463](https://github.com/spring-projects/spring-tools/issues/1463)
* _(Spring Boot)_ [events] take type hierarchy of events into account when finding references across event listeners and publishers [#1461](https://github.com/spring-projects/spring-tools/issues/1461)
* _(Spring Boot)_ JPQL syntax highlighting support with constant string concatenation [#1460](https://github.com/spring-projects/spring-tools/issues/1460)
* _(Spring Boot)_ Remove `EnhancedSymbolInformation` wrapper class from indexer codebase [#1450](https://github.com/spring-projects/spring-tools/issues/1450)
* _(Spring Boot)_ Navigational aid for Spring Events [#1348](https://github.com/spring-projects/spring-tools/issues/1348)
* _(Spring Boot VSCode)_ Wrong or undocumented proxy exclusions list [#1495](https://github.com/spring-projects/spring-tools/issues/1495)
* _(Spring Boot)_ index cache struggles to deserialize JSON due to duplicated usage of `type` [#1473](https://github.com/spring-projects/spring-tools/issues/1473)
* _(Spring Boot Eclipse)_ modern light theme switches back to dark theme when upgrading to 2025-03 [#1467](https://github.com/spring-projects/spring-tools/issues/1467)
* _(Spring Boot)_ `Upgrade Spring Boot...` UI does not show Spring Boot 3.4 upgrade [#1466](https://github.com/spring-projects/spring-tools/issues/1466)

## 2025-02-14 (4.28.1 RELEASE, incl. language servers version 1.60.0)

#### important highlights

- Eclipse distribution for Windows properly signed

#### all fixes and improvements in detail

- _(Eclipse)_  Unknown publisher error when opening sts-4.28.0.RELEASE/SpringToolSuite4.exe [#1472](https://github.com/spring-projects/spring-tools/issues/1472)

## 2025-02-05 (4.28.0 RELEASE, incl. language servers version 1.60.0)

#### important highlights

* _(Spring Boot)_ Spring Index cache management optimization leading to performance improvements
* _(Spring Boot)_ Boot LS JAR size decreased to 207Mb from 271Mb

#### updates to the Spring Tools for Eclipse distribution

* early access builds available for Eclipse 2025-03 milestone builds

#### all fixes and improvements in detail

* _(Spring Boot)_  [spring-index] optimize cache operations [#1071](https://github.com/spring-projects/spring-tools/issues/1071)
* _(Spring Boot)_  [spring index] take function beans into account for new spring index [#1043](https://github.com/spring-projects/spring-tools/issues/1043)
* _(Spring Boot)_  [spring index] replace EnhancedSymbolInformation for beans with new spring index information [#1041](https://github.com/spring-projects/spring-tools/issues/1041)
* _(Spring Boot)_  Boot LS JAR size [#1436](https://github.com/spring-projects/spring-tools/issues/1436)
* _(Spring Boot)_  avoid creating symbols for annotations from `org.springframework.lang` package [#1458](https://github.com/spring-projects/spring-tools/issues/1458)
* _(Spring Boot)_  `ComponentSymbolProvider` should take value attribute into account when identifying the bean name [#1451](https://github.com/spring-projects/spring-tools/issues/1451)
* _(Spring Boot)_  Eclipse Spring Tools Sometimes Doesn't Honor Profile or any Override Properties [#1432](https://github.com/spring-projects/spring-tools/issues/1432)
* _(Spring Boot)_  completion for `@DependsOn` should not suggest its own bean [#1429](https://github.com/spring-projects/spring-tools/issues/1429)
* _(Spring Boot)_  update jdt.core to `3.40` [#1428](https://github.com/spring-projects/spring-tools/issues/1428)
* _(Spring Boot)_  Avoid simple `@NonNullApi` Nodes [#1426](https://github.com/spring-projects/spring-tools/issues/1426)
* _(Spring Boot)_  Validate non-saved docs on close [#1420](https://github.com/spring-projects/spring-tools/pull/1420)
* _(Spring Boot)_  [property editing] problem marker remains present after closing editor without saving content [#1387](https://github.com/spring-projects/spring-tools/issues/1387)
* _(Spring Boot)_  [performance] annotation processing needs overhaul [#1288](https://github.com/spring-projects/spring-tools/issues/1288)
* _(Spring Boot)_  webflux code lenses for handler methods disappear when route changes [#1449](https://github.com/spring-projects/spring-tools/issues/1449)
* _(Spring Boot)_  Spring Data JPA entityName variable triggers HQL Query Syntax validation error [#1448](https://github.com/spring-projects/spring-tools/issues/1448)
* _(Spring Boot)_  extracting media type for webflux route does not work for `MediaType.APPLICATION\_JSON` [#1447](https://github.com/spring-projects/spring-tools/issues/1447)
* _(Spring Boot)_   Missing system library [#1442](https://github.com/spring-projects/spring-tools/issues/1442)
* _(Spring Boot)_  SQL Parsing Error [#1439](https://github.com/spring-projects/spring-tools/issues/1439)
* _(Spring Boot)_  `FileSystemNotFoundException`: Provider "jdt" not installed [#1435](https://github.com/spring-projects/spring-tools/issues/1435)
* _(Spring Boot)_  wrap all calls to `StringLiteral.getLiteralValue` via `ASTUtils` to avoid `IllegalStateException` [#1434](https://github.com/spring-projects/spring-tools/issues/1434)
* _(Spring Boot)_  Spring Boot Tools Plugin Causes Java Searching to Hang in Large Projects (3300 Java Files) [#1419](https://github.com/spring-projects/spring-tools/issues/1419)
* _(Spring Boot)_  VSCode: Error reported when "CALL {h-schema}" is used in `@Query`  [#1395](https://github.com/spring-projects/spring-tools/issues/1395)

## 2024-12-04 (4.27.0 RELEASE, incl. language servers version 1.59.0)

#### important highlights

* _(Spring Boot)_ Support for `@ConditionalOnProperty` annotations: completions, navigate to definition and find references
* _(Spring Boot)_ Find references support for property keys in `@Value` annotation
* _(Spring Boot)_ Support concatenated Strings for data queries inside `@Query` annotations

#### updates to the Spring Tools for Eclipse distribution

* updated to Eclipse 2024-12 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

* _(Spring Boot)_ create more precise range for implicit web annotation names validation [#1411](https://github.com/spring-projects/spring-tools/issues/1411)
* _(Spring Boot)_ analyze memory footprint of newly introduced location information inside of annotation metadata in spring index [#1406](https://github.com/spring-projects/spring-tools/issues/1406)
* _(Spring Boot)_ take setter injection methods into account for new spring index [#1405](https://github.com/spring-projects/spring-tools/issues/1405)
* _(Spring Boot)_ internal index needs more precise location information for annotations and their attributes [#1400](https://github.com/spring-projects/spring-tools/issues/1400)
* _(Spring Boot)_ take property keys inside of annotations into account when looking for property key references [#1397](https://github.com/spring-projects/spring-tools/issues/1397)
* _(Spring Boot)_ Correct typo from 'propeties' to 'properties' [#1389](https://github.com/spring-projects/spring-tools/pull/1389)
* _(Spring Boot)_ improve type proposals for `ConditionalOnBean` with shorter labels [#1386](https://github.com/spring-projects/spring-tools/issues/1386)
* _(Spring Boot)_ use DiagnosticTag.Unnecessary for validations that point out unnecessary things [#1345](https://github.com/spring-projects/spring-tools/issues/1345)
* _(Spring Boot)_ add find references support for property keys in `@Value` annotation [#1306](https://github.com/spring-projects/spring-tools/issues/1306)
* _(Spring Boot)_ add support for `@ConditionalOnProperty` annotations [#1305](https://github.com/spring-projects/spring-tools/issues/1305)
* _(Spring Boot)_ JPQL syntax - Support Concatenated Strings [#1262](https://github.com/spring-projects/spring-tools/issues/1262)
* _(Spring Boot)_ live hover for `@ConditionalOnProperty` doesn't work for Boot 3.x [#1410](https://github.com/spring-projects/spring-tools/issues/1410)
* _(Spring Boot)_ content-assist proposals show up for annotation attribute names [#1409](https://github.com/spring-projects/spring-tools/issues/1409)
* _(Spring Boot)_ Refactoring does not work [#1408](https://github.com/spring-projects/spring-tools/issues/1408)
* _(Spring Boot)_ `NoSuchFileException` beim AdHocSpringPropertyProvider [#1404](https://github.com/spring-projects/spring-tools/issues/1404)
* _(Spring Boot)_ VSCode - Error reported when using collate on `@Query` annotation [#1393](https://github.com/spring-projects/spring-tools/issues/1393)
* _(Spring Boot - Eclipse)_ symbols view in Eclipse seems to slow down (block) the overall UI [#1416](https://github.com/spring-projects/spring-tools/issues/1416)
* _(Spring Boot - Eclipse)_ [Live-Hover] Links to classes in JARs are broken [#1390](https://github.com/spring-projects/spring-tools/issues/1390)

## 2024-10-23 (4.26.0 RELEASE, incl. language servers version 1.58.0)

#### important highlights

* _(Spring Boot)_ CRON expressions have auto completion and a nice description as inlay hints now
* _(Spring Boot)_ `@ConditionalOnBean` and `@ConditinalOnMissingBean` have auto completion support now for bean names, including support for `go to definition`
* _(Spring Boot)_ support for `go to definition` for beans and methods in SPEL expressions
* _(Spring Boot)_ Improvements to completion proposals ordering for application.properties files
* _(Spring Boot)_ Fixes to PostgreSql validation

#### updates to the Spring Tools for Eclipse distribution

* early access builds available for Eclipse 2024-12 milestone builds

#### all fixes and improvements in detail

* _(Spring Boot)_ improve Go To Definition to bean definitions in `@ConditionalOnBean` and `@ConditionalOnMissingBean` [#1381](https://github.com/spring-projects/spring-tools/issues/1381)
* _(Spring Boot)_ do not show bean name proposals for qualifier annotations on bean definitions [#1375](https://github.com/spring-projects/spring-tools/issues/1375)
* _(Spring Boot)_ Slight refactorings and remove maven-model dependency (#1365) [#1366](https://github.com/spring-projects/spring-tools/pull/1366)
* _(Spring Boot)_ GH-1307: add support for `@ConditionalOnBean` annotation attributes [#1361](https://github.com/spring-projects/spring-tools/pull/1361)
* _(Spring Boot)_ goto definition for beans and methods references in spel expressions [#1360](https://github.com/spring-projects/spring-tools/pull/1360)
* _(Spring Boot)_ GH-1323, GH-1324: Cron Expressions completion proposals and inlay hints [#1357](https://github.com/spring-projects/spring-tools/pull/1357)
* _(Spring Boot)_ Duplicate spring symbol cannot be found [#1346](https://github.com/spring-projects/spring-tools/issues/1346)
* _(Spring Boot)_ Order precise matches over fuzzy ones in application property suggestions [#1342](https://github.com/spring-projects/spring-tools/issues/1342)
* _(Spring Boot)_ Makes auto-completion in application.yml consistent with application.properties. [#1341](https://github.com/spring-projects/spring-tools/issues/1341)
* _(Spring Boot)_ CodeLens or Inline values for embedded CRON expressions [#1324](https://github.com/spring-projects/spring-tools/issues/1324)
* _(Spring Boot)_ Completion Proposals for embedded CRON expressions [#1323](https://github.com/spring-projects/spring-tools/issues/1323)
* _(Spring Boot)_ add support for `@ConditionalOnMissingBean` annotation attributes [#1309](https://github.com/spring-projects/spring-tools/issues/1309)
* _(Spring Boot)_ add support for `@ConditionalOnBean` annotation attributes [#1307](https://github.com/spring-projects/spring-tools/issues/1307)
* _(Spring Boot)_ Semantic Token Lost with Lombok Annotations in Enum Due to Conflict with Eclipse Java Plugin in VS Code [#1383](https://github.com/spring-projects/spring-tools/issues/1383)
* _(Spring Boot)_ regular Java document highlighting broken in VSCode when extension is active [#1380](https://github.com/spring-projects/spring-tools/issues/1380)
* _(Spring Boot)_ The JPQL validation in Spring Tool Suite (STS) is showing several errors for valid JPQL/PostgreSQL syntax in combination with Eclipselink [#1369](https://github.com/spring-projects/spring-tools/issues/1369)
* _(Spring Boot)_ Spring Boot language server doesn't start when spring.config.location variable is set with custom location in environment [#1367](https://github.com/spring-projects/spring-tools/issues/1367)
* _(Spring Boot)_ Request textDocument/inlayHint failed [#1359](https://github.com/spring-projects/spring-tools/issues/1359)
* _(Spring Boot)_ Crash after updating vscode extension to 1.57.0  [#1355](https://github.com/spring-projects/spring-tools/issues/1355)
* _(Spring Boot)_ Not auto prompt application-dev.properties config [#1354](https://github.com/spring-projects/spring-tools/issues/1354)
* _(Spring Boot)_ SPEL: no viable alternative at input '#{' [JAVA\_SPEL\_EXPRESSION\_SYNTAX] [#1353](https://github.com/spring-projects/spring-tools/issues/1353)
* _(Spring Boot)_ 4.24/4.25 cannot view JMX beans in dashboard [#1350](https://github.com/spring-projects/spring-tools/issues/1350)
* _(Spring Boot)_ Error on `@ConditionalOnExpression` [#1349](https://github.com/spring-projects/spring-tools/issues/1349)

## 2024-09-11 (4.25.0 RELEASE, incl. language servers version 1.57.0)

#### important highlights

* _(Spring Boot)_ Code lenses added to explain SPEL expressions and AOP annotations with Copilot (VSCode only)
* _(Spring Boot)_ Symbols, content-assist, and navigation support added for `@Named`, `@Resource`, `@Inject`, and `@ConditionalOnResource`
* _(Spring Boot)_ Syntax highlighting and validation for CRON expressions inside `@Scheduled` annotation (VSCode only)
* _(Spring Boot)_ Navigating to definition for some elements of Data Queries embedded into `@Query` annotations

#### updates to the Spring Tools for Eclipse distribution

* updated to Eclipse 2024-09 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))
* Windows package now ships as a regular ZIP file instead of a self-extracting JAR file

#### all fixes and improvements in detail

* _(Spring Boot)_ Refactor ConditionalOnResource attribute to be based on AnnotationAttributeCompletionProcessor [#1344](https://github.com/spring-projects/spring-tools/issues/1344)
* _(Spring Boot)_ GH-1310: Add support for ConditionalOnResource annotation [#1343](https://github.com/spring-projects/spring-tools/pull/1343)
* _(Spring Boot)_ GH-1330: Explain AOP annotations with copilot [#1338](https://github.com/spring-projects/spring-tools/pull/1338)
* _(Spring Boot)_ [Spring Data Query] Navigate to parameter definitions in Java source [#1336](https://github.com/spring-projects/spring-tools/issues/1336)
* _(Spring Boot)_ [Spring Data Queries] Show inline hint for query parameter [#1333](https://github.com/spring-projects/spring-tools/issues/1333)
* _(Spring Boot)_ [Spring Data Queries] Show document highlights when the cursor is at query parameter AST node [#1332](https://github.com/spring-projects/spring-tools/issues/1332)
* _(Spring Boot)_ add code lens to explain expressions using Copilot to AOP related annotations [#1330](https://github.com/spring-projects/spring-tools/issues/1330)
* _(Spring Boot)_ Fix missing proposal if the prefix starts with "/" for `@ContextConfiguration` [#1327](https://github.com/spring-projects/spring-tools/pull/1327)
* _(Spring Boot)_ Syntax Highlighting and Validation for embedded CRON expressions [#1322](https://github.com/spring-projects/spring-tools/issues/1322)
* _(Spring Boot)_ add support for `@Named` annotation [#1313](https://github.com/spring-projects/spring-tools/issues/1313)
* _(Spring Boot)_ create generic symbols for `@Resource` and `@Inject` [#1312](https://github.com/spring-projects/spring-tools/issues/1312)
* _(Spring Boot)_ add support for `@ConditionalOnResource` annotation attributes [#1310](https://github.com/spring-projects/spring-tools/issues/1310)
* _(Spring Boot)_ Pull in TM Terminal 10.6.1 from CDT to fix shell OSC customizations  [#1303](https://github.com/spring-projects/spring-tools/issues/1303)
* _(Spring Boot)_ change name of "Remove Unnecessary `@Autowired`" validation marker description [#1302](https://github.com/spring-projects/spring-tools/issues/1302)
* _(Spring Boot)_ change name of problem description for "unnecessary web annotation names" validation [#1301](https://github.com/spring-projects/spring-tools/issues/1301)
* _(Spring Boot)_ content-assist for annotation attributes doesn't work when spaces are involved [#1299](https://github.com/spring-projects/spring-tools/issues/1299)
* _(Spring Boot)_ [performance] explore options to deploy and run the language server from JAR files [#1293](https://github.com/spring-projects/spring-tools/issues/1293)
* _(Spring Boot)_ Recognise `!---` as a document separator in properties files [#1129](https://github.com/spring-projects/spring-tools/issues/1129)
* _(Spring Boot)_ Add file completion from classpath for `@ContextConfiguration` [#650](https://github.com/spring-projects/spring-tools/issues/650)
* _(Spring Boot)_ SpEL parsing issue in Query annotation [#1320](https://github.com/spring-projects/spring-tools/issues/1320)
* _(Spring Boot)_ When editing a Spring XML configuration file, the package names and class names do not appear accurately [#1317](https://github.com/spring-projects/spring-tools/issues/1317)
* _(Spring Boot)_ No syntax highlighting and validation for data qieries inside `@NamedQuery` [#1314](https://github.com/spring-projects/spring-tools/issues/1314)
* _(Spring Boot)_ False positive SQL error [#1304](https://github.com/spring-projects/spring-tools/issues/1304)
* _(Spring Boot)_ Replace `OkHttp3ClientHttpRequestFactory` with `JdkClientHttpRequestFactory` [#1296](https://github.com/spring-projects/spring-tools/issues/1296)

## 2024-07-24 (4.24.0 RELEASE, incl. language servers version 1.56.0)

#### important highlights

* _(Spring Boot)_ SPEL syntax highlighting and validation inside Java and embedded Spring Data queries.
* _(Spring Boot)_ MySQL and PostgreSQL queries syntax highlighting and validation.
* _(Spring Boot)_ Improvements around Content Assist, Navigation and/or Find References for `@Profile`, `@Resource`, `@Qualifier`, `@Value` annotations.

#### all fixes and improvements in detail
* _(Spring Boot)_ add code completion and to go definition support for `@Resource` annotation (name attribute) [#1298](https://github.com/spring-projects/spring-tools/issues/1298)
* _(Spring Boot)_ support `jakarta` version of `Inject` annotation (in addition to `javax` variant) [#1297](https://github.com/spring-projects/spring-tools/issues/1297)
* _(Spring Boot)_ add content-assist and find references for `@Profile` annotation [#1294](https://github.com/spring-projects/spring-tools/issues/1294)
* _(Spring Boot)_ allow navigation to classpath resources from `@Value` annotation [#1287](https://github.com/spring-projects/spring-tools/issues/1287)
* _(Spring Boot)_ do not show hidden files as proposals for classpath resources (in `@Value` annotation) [#1286](https://github.com/spring-projects/spring-tools/issues/1286)
* _(Spring Boot)_ support classpath resources in code completion for `@Value` annotation [#1285](https://github.com/spring-projects/spring-tools/issues/1285)
* _(Spring Boot)_ add content-assist for `@Qualifier` annotation [#1261](https://github.com/spring-projects/spring-tools/issues/1261)
* _(Spring Boot)_ improve parser-based validation for SpEL snippets [#1237](https://github.com/spring-projects/spring-tools/issues/1237)
* _(Spring Boot)_ SpEL Syntax Highlighting [#1234](https://github.com/spring-projects/spring-tools/issues/1234)
* _(Spring Boot)_ Error when edit spring xml bean  config file [#1295](https://github.com/spring-projects/spring-tools/issues/1295)
* _(Spring Boot)_ avoid mapping content-assist proposals to show up at class level [#1280](https://github.com/spring-projects/spring-tools/issues/1280)
* _(Spring Boot)_ weird vscode JPQL/HQL syntax error for `@Query` text block in Spring Boot [#1279](https://github.com/spring-projects/spring-tools/issues/1279)
* _(Spring Boot)_ Support SPEL expressions inside SQL queries [#1270](https://github.com/spring-projects/spring-tools/issues/1270)

## 2024-06-17 (4.23.1 RELEASE, incl. language servers version 1.55.1)

#### important highlights

* _(Spring Boot)_ SQL query syntax validation is off by default. Settings to toggle JPQL, HQL, SQL query validation enablement
* _(Spring Boot)_ Fixed `StackOverflowException` coming from `AnnotationHierarchies`

#### all fixes and improvements in detail

* _(Spring Boot)_ Ability to switch on/off Query syntax validation and problem severities for query syntax problems [#1275](https://github.com/spring-projects/spring-tools/issues/1275)
* _(Spring Boot)_ Unable to view beans for multiple modules in version v1.55 [#1271](https://github.com/spring-projects/spring-tools/issues/1271)
* _(Spring Boot)_ navigation to bean class of live bean in dashboard is broken [#1269](https://github.com/spring-projects/spring-tools/issues/1269)
* _(Spring Boot)_ navigation to class of wired bean is broken [#1268](https://github.com/spring-projects/spring-tools/issues/1268)
* _(Spring Boot)_ Opening Spring Boot project in VSCode leads to StackOverflowError [#1166](https://github.com/spring-projects/spring-tools/issues/1166)

## 2024-06-12 (4.23.0 RELEASE, incl. language servers version 1.55.0)

#### important highlights

* _(Spring Boot)_ Syntax validation for JPQL, SQL, HQL embedded in Java code
* _(Spring Boot)_ Syntax highlighting for SQL embedded into Spring Data query annotations
* _(Spring Boot)_ Navigation to beans from `@DependsOn`
* _(Spring Boot)_ Upgrade to Spring Boot 3.3 is available via OpenRewrite recipes. 

#### updates to the Spring Tools for Eclipse distribution

* updated to Eclipse 2024-06 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

* _(Spring Boot)_ verify upgrade support to Spring Boot 3.3.0 [#1255](https://github.com/spring-projects/spring-tools/issues/1255)
* _(Spring Boot)_ vscode `@DependsOn` navigation not linked [#1254](https://github.com/spring-projects/spring-tools/issues/1254)
* _(Spring Boot)_ add parser-based validation for JPQL, SQL, HQL snippets [#1236](https://github.com/spring-projects/spring-tools/issues/1236)
* _(Spring Boot)_ inlay hint in pom.xml file to upgrade to latest Spring Boot version [#1211](https://github.com/spring-projects/spring-tools/issues/1211)
* _(Spring Boot)_ Occasional NPE when opening / importing / creating Maven projects [#1257](https://github.com/spring-projects/spring-tools/issues/1257)
* _(Spring Boot)_ `Map<K,V>` with escaped key not works properly in `application.yml` [#1243](https://github.com/spring-projects/spring-tools/issues/1243)
* _(Spring Boot - VSCode)_ VSCode Spring Boot extension causes semantic token loss upon loading [#1260](https://github.com/spring-projects/spring-tools/issues/1260)
* _(Spring Boot - VSCode)_ Variable assignment/reference syntax highlighting lost between v1.53.0 and v1.54.0 [#1249](https://github.com/spring-projects/spring-tools/issues/1249)
* _(Spring Boot - Eclipse)_ upgrade with preview in Eclipse throws exception [#1258](https://github.com/spring-projects/spring-tools/issues/1258)
* _(Spring Boot - Eclipse)_ Eclipse Run Configuration - Use Temporary Jar becomes secretly unchecked [#1248](https://github.com/spring-projects/spring-tools/issues/1248)
* _(Eclipse)_ Eclipse crashes after upgrade of libwebkit2gtk to 2.44.x [#1230](https://github.com/spring-projects/spring-tools/issues/1230)
* _(Eclipse)_ The latest release of Eclipse fixed the increased spacing in e.g. the package explorer. No workaround for this needed anymore.

#### known issues

* _(Eclipse)_ This release of the Spring Tools for Eclipse ships and requires a JDK 21 to run the IDE on and we added the necessary updates sites to make the upgrade experience as seamless as possible. In case you configured the JDK to run the IDE on manually in the `SpringToolSuite4.ini` file, make sure to update this configuration to point to a JDK 21. _Side note: This change doesn't affect your projects or workspace settings at all. You can continue to configure and use whatever JDK you need inside of your workspaces to compile and run your projects on._

## 2024-05-02 (4.22.1 RELEASE, incl. language servers version 1.54.0)

#### important highlights

* _(Spring Boot)_ Support JPQL syntax in Java sources and Named Query properties files (Java sources not supported yet in Eclipse)
* _(Spring Boot)_ Spring Symbol indexing has order of magnitude smaller memory footprint allowing for indexing very large Spring Boot projects
* _(Spring Boot)_ New UI in VSCode to show/hide/refresh Live Data for running Spring Boot apps
* _(Spring Boot)_ .properties `<->` .yml conversions available in Eclipse and VSCode
* _(Spring Boot)_ Show active profiles for running spring boot applications in Eclipse and VSCode with Boot Dashboard extension
* _(Eclipse)_ "Add Starters..." Inlay in POM file available in Eclipse too now

#### updates to the Spring Tools for Eclipse distribution

* early access builds available for Eclipse 2024-06 milestone builds

#### all fixes and improvements in detail

* _(Spring Boot)_ Support JPQL syntax [#1114](https://github.com/spring-projects/spring-tools/issues/1114)
* _(Spring Boot)_ Indexing runs out of memory for large projects [#1219](https://github.com/spring-projects/spring-tools/issues/1219)
* _(Spring Boot)_ .properties `<->` .yml converter [#739](https://github.com/spring-projects/spring-tools/issues/739)
* _(Spring Boot)_ change the actions to refresh live information to show application right away [#1204](https://github.com/spring-projects/spring-tools/issues/1204)
* _(Spring Boot)_ Running Boot processes from IDE client [#1190](https://github.com/spring-projects/spring-tools/issues/1190)
* _(Spring Boot)_ Show active profiles in Boot Dash [#1225](https://github.com/spring-projects/spring-tools/issues/1225)
* _(Eclipse)_ "Add Starters..." Inlay in POM file in Eclipse Client [#1200](https://github.com/spring-projects/spring-tools/issues/1200)
* _(Spring Boot)_ show a nice message when trying to change log levels without a connected running app [#1232](https://github.com/spring-projects/spring-tools/issues/1232)
* _(Spring Boot)_ request mapping symbol doesn't take superclass mapping path into account [#1224](https://github.com/spring-projects/spring-tools/issues/1224)
* _(Spring Boot)_ Remove `org.springframework.ide.vscode.boot.java.livehover.v2.SpringProcessTracker` and its references [#1221](https://github.com/spring-projects/spring-tools/issues/1221)
* _(Spring Boot)_ Set the vmArg HeapDumpOnOutOfMemoryError to be optional [#1212](https://github.com/spring-projects/spring-tools/issues/1212)
* _(Spring Boot)_ provide preference to open code lens URLs in simple browser [#1207](https://github.com/spring-projects/spring-tools/issues/1207)
* _(Spring Boot)_ Refactor Gradle plugin for `StsToolingModel` [#1201](https://github.com/spring-projects/spring-tools/issues/1201)
* _(Spring Boot)_ remove logic to handle "magic" client-side indentation [#1154](https://github.com/spring-projects/spring-tools/issues/1154)
* _(Spring Boot)_ NPE while updating Spring Boot version [#1241](https://github.com/spring-projects/spring-tools/issues/1241)
* _(Eclipse)_ upgrade of Eclipse based installs broken [#1240](https://github.com/spring-projects/spring-tools/issues/1240)
* _(Spring Boot)_ NPE exception while scanning for symbols [#1239](https://github.com/spring-projects/spring-tools/issues/1239)
* _(Spring Boot)_ Activating 'vscode-spring-boot' extension [#1238](https://github.com/spring-projects/spring-tools/issues/1238)
* _(Spring Boot)_ CompilationUnitCache: gracefully cleanup the name environment [#1233](https://github.com/spring-projects/spring-tools/issues/1233)
* _(Spring Boot)_ renaming of files and packages causes symbols to get out of sync [#1231](https://github.com/spring-projects/spring-tools/issues/1231)
* _(Spring Boot)_ java.lang.ClassNotFoundException: org.eclipse.jdt.ls.core.internal.javadoc.JavaElementLinks cannot be found by ... [#1229](https://github.com/spring-projects/spring-tools/issues/1229)
* _(Eclipse)_ SpringToolSuite (x\_86\_64 option) IDE keeps crashing frequently. [#1228](https://github.com/spring-projects/spring-tools/issues/1228)
* _(Spring Boot)_ latest snapshot builds have wrong port in live hover request mapping URLs [#12[26](https://github.com/spring-projects/spring-tools/actions/runs/8881415855/job/24383700045#step:5:27)](https://github.com/spring-projects/spring-tools/issues/1226)
* _(Spring Boot)_ JPA Repo Entity ID composite key reports problem [#1220](https://github.com/spring-projects/spring-tools/issues/1220)
* _(Eclipse)_ upgrade dialog to select recipe appears twice [#1245](https://github.com/spring-projects/spring-tools/issues/1245)

#### known issues

* _(Eclipse)_ In case you use Spring Tools 4.22.1 for Eclipse 4.22.1 on macOS, you might have noticed the increased spacing in e.g. the package explorer. If you prefer the old behavior, here is a way to bring that back: https://github.com/eclipse-platform/eclipse.platform.ui/issues/1674#issuecomment-2001986963

## 2024-03-13 (4.22.0 RELEASE, incl. language servers version 1.53.0)

#### important highlights

* _(Spring Boot)_ **Add Spring Boot Starters...** InlayHint in Spring Boot projects `pom.xml` next to `<dependencies>` tag (VSCode only at the moment)

#### updates to the Spring Tools for Eclipse distribution

* updated to Eclipse 2024-03 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

* _(Spring Boot)_ `Add Starters` CodeLens/InlayHint in the Spring Boot's project pom [#1194](https://github.com/spring-projects/spring-tools/issues/1194)
* _(Spring Boot)_ adjustments to version validations [#1199](https://github.com/spring-projects/spring-tools/issues/1199)
* _(Spring Boot)_ TestJars support [#1197](https://github.com/spring-projects/spring-tools/issues/1197)
* _(Spring Boot)_ Bind update of Spring Modulith metadata to a full project build [#1172](https://github.com/spring-projects/spring-tools/issues/1172)
* _(Spring Boot)_ exception thrown under the hood when file URL protocol is unknown [#1192](https://github.com/spring-projects/spring-tools/issues/1192)
* _(Spring Boot)_ Fix JavaModelException with non-Java projects [#1188](https://github.com/spring-projects/spring-tools/pull/1188)
* _(Spring Boot)_ throws exception when closing editors [#1179](https://github.com/spring-projects/spring-tools/issues/1179)
* _(Eclipse)_ Spring Tool Suite 17 with maven no longer copies application.properties file to the target folder [#929](https://github.com/spring-projects/spring-tools/issues/929)
* _(Eclipse)_ 4.21.1 release doesn't embed JDK anymore [#1187](https://github.com/spring-projects/spring-tools/issues/1187)
* _(Eclipse)_ builds on early Eclipse 2024-03 builds don't compile anymore [#1189](https://github.com/spring-projects/spring-tools/issues/1189)
* _(Eclipse)_ add starters wizard throws `IllegalArgumentException` on Eclipse 2024-03 M2 [#1185](https://github.com/spring-projects/spring-tools/issues/1185)

#### known issues

* _(Eclipse)_ Lombok `1.18.30` isn't compatible yet with the latest Eclipse `2024-03` release, which is the foundation of this Spring Tools for Eclipse release `4.22.0`. You can install the latest Lombok Edge release `1.18.31` to get it back working. [#1208](https://github.com/spring-projects/spring-tools/issues/1208)
* _(Eclipse)_ In case you use Spring Tools 4.22.0 for Eclipse 4.22.0 on macOS, you might have noticed the increased spacing in e.g. the package explorer. If you prefer the old behavior, here is a way to bring that back: https://github.com/eclipse-platform/eclipse.platform.ui/issues/1674#issuecomment-2001986963

## 2024-02-08 (4.21.1 RELEASE, incl. language servers version 1.52.0)

#### important highlights

* _(Spring Boot)_ **Log Levels** viewing and editing is available in VSCode for live running Boot apps if enabled on the the app via Spring Boot Actuators
* _(Spring Boot)_ Ability to show "Refactor Preview" in VSCode before applying the changes from OpenRewrite recipes

#### updates to the Spring Tools for Eclipse distribution

* early access builds available for Eclipse 2024-03 milestone builds

#### all fixes and improvements in detail

- _(Spring Boot)_ Log Levels View [#1138](https://github.com/spring-projects/spring-tools/pull/1138)
- _(Spring Boot)_ Evaluate `AnnotatedTextEdit` and `ChangeAnnotation#needsConfirmation` [#1155](https://github.com/spring-projects/spring-tools/issues/1155)
- _(Spring Boot)_ support for creating Spring XML config files [#1163](https://github.com/spring-projects/spring-tools/issues/1163)
- _(Spring Boot)_ [refactoring] reduce size of execute rewrite recipes messages [#897](https://github.com/spring-projects/spring-tools/issues/897)
- _(Spring Boot)_ Opening Spring Boot project in VSCode leads to StackOverflowError [#1166](https://github.com/spring-projects/spring-tools/issues/1166)
- _(Spring Boot)_ upgrade command shows different recipes than quick fixes [#1165](https://github.com/spring-projects/spring-tools/issues/1165)
- _(Spring Boot)_ process shows up twice when changing log levels of running app [#1164](https://github.com/spring-projects/spring-tools/issues/1164)
- _(Spring Boot)_ The IDE compiler have a lot of wrong problem report, maven build is okay [#1159](https://github.com/spring-projects/spring-tools/issues/1159)
- _(Spring Boot)_ VS Code extension fails Spring Boot update [#1142](https://github.com/spring-projects/spring-tools/issues/1142)
- _(Spring Boot)_ Add Trusted Authoritites for STS [#1092](https://github.com/spring-projects/spring-tools/issues/1092)
- _(Eclipse)_ Duplicate "Source" menu on Eclipse [#1111](https://github.com/spring-projects/spring-tools/issues/1111)
- _(Spring Boot - Eclipse)_ quick fix to remove public modifier from @Bean method causes exception [#1184](https://github.com/spring-projects/spring-tools/issues/1184)
- _(Spring Boot - Eclipse)_ quick fix to convert @Autowired field into constructor param doesn't work [#1183](https://github.com/spring-projects/spring-tools/issues/1183)
- _(Concourse)_ [Concourse] `set\_pipeline` step considers `team` attribute invalid [#1174](https://github.com/spring-projects/spring-tools/issues/1174)
- _(All)_ update copyright and branding [#1157](https://github.com/spring-projects/spring-tools/issues/1157)

#### known issues

- _(Eclipse)_: It still seems to happen sometimes that resource files like the `application.properties` do not get copied correctly into the target folders after changing those files, sometimes those resource files disappear from the target folder entirely. We are investigating the problem and will provide updates and workaround on issue [#929](https://github.com/spring-projects/spring-tools/issues/929) or M2E issue [#1511](https://github.com/eclipse-m2e/m2e-core/issues/1511).

## 2023-12-06 (4.21.0 RELEASE, incl. language servers version 1.51.0)

#### important highlights

* _(Spring Boot)_ Completions experience for request mappings on class method level has been improved
* _(Spring Boot)_ Spring Boot 3.2 upgrade available via OpenRewrite integration

#### updates to the Spring Tools for Eclipse distribution

* updated to Eclipse 2023-12 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### all fixes and improvements in detail

* _(Spring Boot)_ [optimization] avoid writing spring index cache twice on didSave event [#1143](https://github.com/spring-projects/spring-tools/issues/1143)
* _(Spring Boot)_ Adopt latest OpenRewrite version [#1135](https://github.com/spring-projects/spring-tools/issues/1135)
* _(Spring Boot)_ [vscode-spring-boot] Provide better Spring component code completion experience on class and method level [#758](https://github.com/spring-projects/spring-tools/issues/758)
* _(Spring Boot)_ [validation] exception thrown while validating spring boot versions [#1144](https://github.com/spring-projects/spring-tools/issues/1144)
* _(Spring Boot)_ `HttpSecurityLambdaDslReconciler` marks more than required [#1141](https://github.com/spring-projects/spring-tools/issues/1141)
* _(Spring Boot)_ Cant use compsite keys for domain id when extending JpaRepository [#1139](https://github.com/spring-projects/spring-tools/issues/1139)
* _(Spring Boot)_ Strange error port out of range:-1 for language server [#1137](https://github.com/spring-projects/spring-tools/issues/1137)
* _(VSCode)_ VS Code extension does not use proxy settings [#1147](https://github.com/spring-projects/spring-tools/issues/1147)
* _(Concourse)_ [Concourse] Support AWS role ARN for S3 resources [#1145](https://github.com/spring-projects/spring-tools/issues/1145)

#### known issues

* _(Eclipse)_: It still seems to happen sometimes that resource files like the `application.properties` do not get copied correctly into the target folders after changing those files, sometimes those resource files disappear from the target folder entirely. We are investigating the problem and will provide updates and workaround on issue [#929](https://github.com/spring-projects/spring-tools/issues/929) or M2E issue [#1511](https://github.com/eclipse-m2e/m2e-core/issues/1511).
* _(Eclipse)_: Duplicate top-level "Source" menu while Java editor is active [#1111](https://github.com/spring-projects/spring-tools/issues/1111)

## 2023-11-01 (4.20.1 RELEASE, incl. language servers version 1.50.0)

#### important highlights

* _(Spring Boot)_ Completions for Spring Properties show up 10 times faster initially (as fast as on the consecutive invocations)
* _(Spring Boot)_ Various performance optimizations around symbols scanning and Java reconciling
* _(Eclipse)_ Early access builds available for upcoming Eclipse 2023-12 release

#### all fixes and improvements in detail

* _(Spring Boot)_ fixed: [optimization] avoid running symbol indexing and cache write for empty affected files array [#1124](https://github.com/spring-projects/spring-tools/issues/1124)
* _(Spring Boot)_ fixed: [optimization] Boot properties completions slow to show up [#1120](https://github.com/spring-projects/spring-tools/issues/1120)
* _(Spring Boot)_ fixed: [optimization] reuse compilation unit cache to compute symbols for document [#1119](https://github.com/spring-projects/spring-tools/issues/1119)
* _(Spring Boot)_ fixed: [optimization] avoid writing caches multiple times on file delete events [#1118](https://github.com/spring-projects/spring-tools/issues/1118)
* _(Spring Boot)_ fixed: [optimization] Dependency versions re-calculated often [#1116](https://github.com/spring-projects/spring-tools/issues/1116)
* _(Spring Boot)_ fixed: [boot version validation] add progress support and error messages [#1115](https://github.com/spring-projects/spring-tools/issues/1115)
* _(Spring Boot)_ fixed: Completion Proposal for query methods doesn't work with `record` entities [#1113](https://github.com/spring-projects/spring-tools/issues/1113)
* _(Spring Boot)_ fixed: Entity Id type from domain type reconciler should account for JPA `@Id` annotations [#1112](https://github.com/spring-projects/spring-tools/issues/1112)
* _(Spring Boot)_ fixed: further refinements for quick fixes around mapping annotations [#1109](https://github.com/spring-projects/spring-tools/issues/1109)
* _(Spring Boot)_ fixed: Multiple quick fixes offered for  `@RequestMapping` into `GetMapping` etc [#1107](https://github.com/spring-projects/spring-tools/issues/1107)
* _(Spring Boot)_ fixed: Spring Modulith verifications broken [#1127](https://github.com/spring-projects/spring-tools/issues/1127)
* _(Spring Boot)_ fixed: various OpenRewrite based quick fixes are broken [#1126](https://github.com/spring-projects/spring-tools/issues/1126)
* _(Spring Boot)_ fixed: Plugin does not use eclipse proxy settings [#1101](https://github.com/spring-projects/spring-tools/issues/1101)
* _(Spring Boot)_ fixed: [validation] reconciler throws NPE [#1117](https://github.com/spring-projects/spring-tools/issues/1117)
* _(VSCode)_ fixed: VS Code - Document dependency on the Red Hat Language Support for Java [#1131](https://github.com/spring-projects/spring-tools/issues/1131)
* _(Eclipse)_ fixed: remove legacy STS project checker [#1122](https://github.com/spring-projects/spring-tools/issues/1122)

#### known issues

* _(Eclipse)_: It still seems to happen sometimes that resource files like the `application.properties` do not get copied correctly into the target folders after changing those files, sometimes those resource files disappear from the target folder entirely. We are investigating the problem and will provide updates and workaround on issue [#929](https://github.com/spring-projects/spring-tools/issues/929) or M2E issue [#1511](https://github.com/eclipse-m2e/m2e-core/issues/1511).
* _(Eclipse)_: Duplicate top-level "Source" menu while Java editor is active [#1111](https://github.com/spring-projects/spring-tools/issues/1111)

## 2023-09-13 (4.20.0 RELEASE, incl. language servers version 1.49.0)

#### updates to the Spring Tools for Eclipse distribution

* updated to Eclipse 2023-09 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### important highlights

* _(Spring Boot):_ 5x-10x faster Java Reconciling support to show Spring specific validations re-built from the ground up tuned for high performance to work seamlessly in large code bases
* _(Eclipse):_ No more rogue "Boot Language Server" jobs, forever calculating completion proposals and other stuck Java/Spring tooling features

#### all fixes and improvements in detail

* _(Spring Boot)_ fixed: Performance of Reconciling Spring Java ([#1068](https://github.com/spring-projects/spring-tools/issues/1068))
* _(Spring Boot)_ fixed: Spring Language Server hangs forever ([#1075](https://github.com/spring-projects/spring-tools/issues/1075))
* _(Spring Boot)_ fixed: Spring Boot Validations Builder hung seemingly forever ([#1103](https://github.com/spring-projects/spring-tools/issues/1103))
* _(Spring Boot)_ fixed: [new validation engine] remove old open-rewrite based validation code ([#1084](https://github.com/spring-projects/spring-tools/issues/1084))
* _(Spring Boot)_ fixed: [new validation engine] convert reconcilers to new validation engine ([#1085](https://github.com/spring-projects/spring-tools/issues/1085))
* _(Spring Boot)_ fixed: [new validation engine] take preference changes into account beyond open files ([#1083](https://github.com/spring-projects/spring-tools/issues/1083))
* _(Spring Boot)_ fixed: Incorrect MISSING_CONFIGURATION_ANNOTATION warning in vscode ([#1100](https://github.com/spring-projects/spring-tools/issues/1100))
* _(Spring Boot)_ fixed: quick fix to remove unnecessary `@Autowired` appears twice ([#1106](https://github.com/spring-projects/spring-tools/issues/1106))
* _(Spring Boot)_ fixed: quick fix to convert '@RequestMapping' to '@GetMapping' fails in VSCode ([#1105](https://github.com/spring-projects/spring-tools/issues/1105))
* _(Eclipse)_ fixed: Menu Item for "Run Configurations" should be "Spring Boot DevTools Client" ([#1096](https://github.com/spring-projects/spring-tools/issues/1096))
* _(VSCode)_ fixed: Change the scope of `spring-boot.ls.java.home` to `machine-overridable` ([#1094](https://github.com/spring-projects/spring-tools/issues/1094))

#### known issues

* _(Eclipse)_: It still seems to happen sometimes that resource files like the `application.properties` do not get copied correctly into the target folders after changing those files, sometimes those resource files disappear from the target folder entirely. We are investigating the problem and will provide updates and workaround on issue [#929](https://github.com/spring-projects/spring-tools/issues/929) or M2E issue [#1511](https://github.com/eclipse-m2e/m2e-core/issues/1511).

## 2023-06-14 (4.19.1 RELEASE, incl. language servers version 1.48.0)

#### updates to the Spring Tools for Eclipse distribution

* early-access builds available for early Eclipse 2023-09 milestones (via the Eclipse Marketplace or the corresponding update site)

#### fixes and improvements

* _(Spring Boot)_ fixed: Evaluate Spring Modulith actuators ([#953](https://github.com/spring-projects/spring-tools/issues/953))
* _(Spring Boot)_ fixed: No classpath update after source is saved ([#987](https://github.com/spring-projects/spring-tools/issues/987))
* _(Spring Boot)_ fixed: duplicates of symbols showing up ([#10056](https://github.com/spring-projects/spring-tools/issues/1056))
* _(Spring Boot)_ fixed: WebSecurityConfigurerAdapter quick fix not showing ([#1062](https://github.com/spring-projects/spring-tools/issues/1062))
* _(Spring Boot)_ fixed: Let show optional: prefix for spring.sql.init.schema-locations and spring.sql.init.data-locations ([#1067](https://github.com/spring-projects/spring-tools/issues/1067))
* _(Spring Boot)_ fixed: index cache not working after project update ([#1079](https://github.com/spring-projects/spring-tools/issues/1079))
* _(Spring Boot)_ fixed: Spring Boot language server interfering with Eclipse Gradle Buildship automatic project synchronization ([#1087](https://github.com/spring-projects/spring-tools/issues/1087))
* _(VSCode)_ fixed: Spring Boot Tools vscode extension error popup: Request textDocument/definition failed ([#1076](https://github.com/spring-projects/spring-tools/issues/1076))
* _(Eclipse)_ fixed: class loading exception: SpringModelLanguageServer cannot be found ([#1060](https://github.com/spring-projects/spring-tools/issues/1060))
* _(Eclipse)_ fixed: add public PGP key to installation as trusted key ([#1088](https://github.com/spring-projects/spring-tools/issues/1088))
* _(Eclipse)_ fixed: Contribute pgp trusted key for spring ([#1089](https://github.com/spring-projects/spring-tools/issues/1089))
* _(Documentation)_ fixed: Use Theia Blueprint in the documentation? ([#1073](https://github.com/spring-projects/spring-tools/issues/1073))
* _(build infrastructure)_ fixed: [GHA Build] Factor out osx distro sign, dmg, notarize upload and linux distro upload out of maven build ([#1074](https://github.com/spring-projects/spring-tools/issues/1074))

#### known issues

* _(Spring Boot)_: the newly introduced additional reconciling for Java source files which is used to show up additional validations and quick fixes can still cause increased memory and CPU consumption. In case you stumble upon issues in this area, please disable the reconciling via `Preferences -> Extensions -> Spring Boot Tools -> Open Rewrite` (in VSCode) or `Preferences -> Spring -> Open Rewrite` (in Eclipse). A fix for this that significantly reduces CPU and memory consumption here is being worked on and is scheduled for the upcoming `4.20.0` release.

* _(Eclipse)_: It still seems to happen sometimes that resource files like the `application.properties` do not get copied correctly into the target folders after changing those files, sometimes those resource files disappear from the target folder entirely. We are investigating the problem and will provide updates and workaround on issue [#929](https://github.com/spring-projects/spring-tools/issues/929).

## 2023-06-14 (4.19.0 RELEASE, incl. language servers version 1.47.0)

#### updates to the Spring Tools for Eclipse distribution

* updated to Eclipse 2023-06 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### fixes and improvements

* _(Spring Boot)_ fixed: Spring Data Repositories: Validate ID type ([#457](https://github.com/spring-projects/spring-tools/issues/457))
* _(Spring Boot)_ fixed: Add support for spring potential injection points discovery while indexing ([#994](https://github.com/spring-projects/spring-tools/issues/994))
* _(Spring Boot)_ fixed: replace internals of symbols machinery with more comprehensive model of spring components ([#1006](https://github.com/spring-projects/spring-tools/issues/1006))
* _(Spring Boot)_ fixed: [spring index] optimize empty array objects in internal index storage structure ([#1040](https://github.com/spring-projects/spring-tools/issues/1040))
* _(Spring Boot)_ fixed: [spring index] add request method to lsp extension to identify matching beans ([#1049](https://github.com/spring-projects/spring-tools/issues/1049))
* _(Spring Boot)_ fixed: upgrading from Spring Boot 3.0.x to 3.1.0 doesn't work ([#1051](https://github.com/spring-projects/spring-tools/issues/1051))
* _(Eclipse)_ fixed: OpenRewrite unchecked, but always Language Server Background Job(Loading Rewrite Recipes) ([#925](https://github.com/spring-projects/spring-tools/issues/925))

#### known issues

* _(Spring Boot)_: Even vastly improved over the previous releases, the newly introduced additional reconciling for Java source files which is used to show up additional validations and quick fixes can still cause increased memory and CPU consumption. In case you stumble upon issues in this area, feel free to disable the reconciling via `Preferences -> Extensions -> Spring Boot Tools -> Open Rewrite` (in VSCode) or `Preferences -> Spring -> Open Rewrite` (in Eclipse).

* _(Eclipse)_: It still seems to happen sometimes that resource files like the `application.properties` do not get copied correctly into the target folders after changing those files, sometimes those resource files disappear from the target folder entirely. We are investigating the problem and will provide updates and workaround on issue [#929](https://github.com/spring-projects/spring-tools/issues/929).

## 2023-05-05 (4.18.1 RELEASE, incl. language servers version 1.46.0)

#### updates to the Spring Tools for Eclipse distribution

* early-access builds available for early Eclipse 2023-06 milestones (via the Eclipse Marketplace or the corresponding update site)

#### fixes and improvements

* _(Spring Boot)_ fixed: [vscode-spring-boot] Support navigating to a Spring property file when inspecting on @Value annotations ([#761](https://github.com/spring-projects/spring-tools/issues/761))
* _(Spring Boot)_ fixed: automatically add import for types when applying content-assist proposals for query methods ([#991](https://github.com/spring-projects/spring-tools/issues/991))
* _(Spring Boot)_ fixed: do not fetch metrics data right after connecting live data to an app ([#1003](https://github.com/spring-projects/spring-tools/issues/1003))
* _(Spring Boot)_ fixed: No hyperlink on a hover to a type from JAR ([#1004](https://github.com/spring-projects/spring-tools/issues/1004))
* _(Spring Boot)_ fixed: [spring-data-support] take type hierarchy of domain types into account ([#1013](https://github.com/spring-projects/spring-tools/issues/1013))
* _(Spring Boot)_ fixed: [spring-data-support] remove pure findBy method completion from proposal list ([#1014](https://github.com/spring-projects/spring-tools/issues/1014))
* _(Spring Boot)_ fixed: several live hovers are missing when running Spring Boot 3 applications ([#1019](https://github.com/spring-projects/spring-tools/issues/1019))
* _(Spring Boot)_ fixed: application.properties/yaml autocomplete for nested enums regression ([#1021](https://github.com/spring-projects/spring-tools/issues/1021))
* _(Spring Boot)_ fixed: [boot-upgrade] Upgrade petclinic to boot 3 results in compiler errors ([#1022](https://github.com/spring-projects/spring-tools/issues/1022))
* _(Spring Boot)_ fixed: Bump json from 20160810 to 20230227 in /headless-services/spring-boot-language-server ([#1027](https://github.com/spring-projects/spring-tools/issues/1027))
* _(Spring Boot)_ fixed: spring-configuration-metadata : must have primitive type property before F3 navigation works ([#1030](https://github.com/spring-projects/spring-tools/issues/1030))
* _(Spring Boot)_ fixed: spring-configuration-metadata : when two properties have the same Object type F3 fails on the later ones ([#1031](https://github.com/spring-projects/spring-tools/issues/1031))
* _(Spring Boot)_ fixed: support @ConditionalOnProperty in property navigation feature ([#1033](https://github.com/spring-projects/spring-tools/issues/1033))
* _(VSCode)_ fixed: In Codespaces, workspace symbols sometimes are empty. ([#1012](https://github.com/spring-projects/spring-tools/issues/1012))
* _(Eclipse)_ fixed: OpenRewrite unchecked, but always Language Server Background Job(Loading Rewrite Recipes) ([#925](https://github.com/spring-projects/spring-tools/issues/925))
* _(Eclipse)_ fixed: format keybinding not working for pom.xml files anymore ([#1010](https://github.com/spring-projects/spring-tools/issues/1010))
* _(Eclipse)_ fixed: Creating a Spring Starter project in non-default file system location ([#1025](https://github.com/spring-projects/spring-tools/issues/1025))
* _(Eclipse)_ fixed: Remove default log files for LSs in Eclipse ([#1026](https://github.com/spring-projects/spring-tools/issues/1026))
* _(Eclipse)_ fixed: shorten the location of the resource in new property navigation feature ([#1032](https://github.com/spring-projects/spring-tools/issues/1032))
* _(Concourse)_ fixed: VSCode Extension Concourse CI Pipeline Editor - Incorrect type definition for put step ([#1005](https://github.com/spring-projects/spring-tools/issues/1005))
* _(Concourse)_ fixed: Add no_get param to Concourse schema ([#1017](https://github.com/spring-projects/spring-tools/issues/1017))

#### known issues

* _(Spring Boot)_: Even vastly improved over the previous releases, the newly introduced additional reconciling for Java source files which is used to show up additional validations and quick fixes can still cause increased memory and CPU consumption. In case you stumble upon issues in this area, feel free to disable the reconciling via `Preferences -> Extensions -> Spring Boot Tools -> Open Rewrite` (in VSCode) or `Preferences -> Language Servers -> Spring Language Servers -> Spring Boot Language Server -> Open Rewrite` (in Eclipse).

## 2023-03-15 (4.18.0 RELEASE, incl. language servers version 1.45.0)

#### updates to the Spring Tools for Eclipse distribution

* updated to Eclipse 2023-03 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### important highlights

* _(Spring Boot):_ new and vastly improved content-assist for Spring Data repository query methods (thanks to contributions from @danthe1st)
* _(Spring Boot):_ the additional reconciling of Spring Boot projects to show Spring specific validations, outdated versions and more,  now reports progress, runs faster, and uses less memory - please consider using this and tell us about your experiences and if you hit issues while having this feature enabled
* _(VSCode):_ fixed an extremely annoying issue that caused regular Java content-assist in VSCode to stop working after a short while
* _(Eclipse):_ a bug in m2e got fixed and is included in this release, which caused resource files (e.g. `application.properties`) to not be copied into the target folder anymore. This works again and automatically copies your changed `application.properties` file to the target folder, so that those changes are taken into account when running the project automatically again

#### all fixes and improvements in detail

* _(Spring Boot)_ fixed: language server seems to have issues refreshing live data ([#1002](https://github.com/spring-projects/spring-tools/issues/1002))
* _(Spring Boot)_ fixed: update default settings for generations validation ([#999](https://github.com/spring-projects/spring-tools/issues/999))
* _(Spring Boot)_ fixed: Switch to rewrite release versions for 4.18 ([#995](https://github.com/spring-projects/spring-tools/issues/995))
* _(Spring Boot)_ fixed: completions for predicate keywords in Spring Data repositories ([#988](https://github.com/spring-projects/spring-tools/issues/988)) - contributed by @danthe1st
* _(Spring Boot)_ fixed: False positive "Unnecessary @Autowired" warning when using abstract classes ([#985](https://github.com/spring-projects/spring-tools/issues/985))
* _(Spring Boot)_ fixed: [validation] report progress when reconciling projects ([#984](https://github.com/spring-projects/spring-tools/issues/984))
* _(Spring Boot)_ fixed: Factor out static methods for Spring Data repository completions ([#983](https://github.com/spring-projects/spring-tools/issues/983)) - contributed by @danthe1st
* _(Spring Boot)_ fixed: Spring Data JPA Content Assist ([#981](https://github.com/spring-projects/spring-tools/issues/981)) - contributed by @danthe1st
* _(Spring Boot)_ fixed: [boot-upgrade] [Spring-Security] Removed WebSecurityConfigurerAdapter ([#979](https://github.com/spring-projects/spring-tools/issues/979))
* _(Spring Boot)_ fixed: [validation] [Spring-Security] Authorize HttpServletRequests with AuthorizationFilter ([#978](https://github.com/spring-projects/spring-tools/issues/978))
* _(Spring Boot)_ fixed: [validation] [Spring Security] Lambda DSL ([#977](https://github.com/spring-projects/spring-tools/issues/977))
* _(Spring Boot)_ fixed: [validation] Parse sources with Rewrite slower than JDT ([#971](https://github.com/spring-projects/spring-tools/issues/971))
* _(Spring Boot)_ fixed: [validation] Version validation based on spring.io generations REST API ([#969](https://github.com/spring-projects/spring-tools/issues/969))
* _(Spring Boot)_ fixed: [refactoring] running Spring Boot 3 open-rewrite migration recipes takes very long ([#863](https://github.com/spring-projects/spring-tools/issues/863))
* _(Spring Boot)_ fixed: [validation] add navigation to release notes from version validation messages ([#923](https://github.com/spring-projects/spring-tools/issues/923))
* _(Spring Boot)_ fixed: [validation] investigate highly increased memory consumption with new Java source reconciling ([#922](https://github.com/spring-projects/spring-tools/issues/922))
* _(Spring Boot)_ fixed: VSCode cross project additional-spring-configuration-metadata.json ([#894](https://github.com/spring-projects/spring-tools/issues/894))
* _(Spring Boot)_ fixed: [refactoring] investigate memory usage when converting projects ([#877](https://github.com/spring-projects/spring-tools/issues/877))
* _(Spring Boot)_ fixed: add Spring Data JPA Content Assist to STS 4 ([#107](https://github.com/spring-projects/spring-tools/issues/107))
* _(VSCode)_ fixed: Some error on WSL and Spring Extension ([#982](https://github.com/spring-projects/spring-tools/issues/982))
* _(VSCode)_ fixed: vscode ext causes "Header must provide a Content-Length property" continuously ([#968](https://github.com/spring-projects/spring-tools/issues/968))
* _(VSCode)_ fixed: Unable to install extension 'pivotal.vscode-spring-boot' as it is not compatible with VS Code '1.68.1' ([#967](https://github.com/spring-projects/spring-tools/issues/967))
* _(VSCode)_ fixed: Expose command to establish live connection to remote apps in vscode ([#947](https://github.com/spring-projects/spring-tools/issues/947))
* _(Eclipse)_ fixed: clean up list of language server extensions installed by default ([#1000](https://github.com/spring-projects/spring-tools/issues/1000))
* _(Eclipse)_ fixed: invalid thread access when invoking content-assist for spring data query methods ([#990](https://github.com/spring-projects/spring-tools/issues/990))
* _(Eclipse)_ fixed: support range markers show Computing... when looking for quick fixes ([#989](https://github.com/spring-projects/spring-tools/issues/989))
* _(Eclipse)_ fixed: Remove Boot Dashboard CF integration ([#976](https://github.com/spring-projects/spring-tools/issues/976))
* _(Eclipse)_ fixed: further refinements to preference structure ([#973](https://github.com/spring-projects/spring-tools/issues/973))
* _(Eclipse)_ fixed: move preferences from language server category to spring category ([#970](https://github.com/spring-projects/spring-tools/issues/970))
* _(Eclipse)_ fixed: rare NPE in classpath listener ([#966](https://github.com/spring-projects/spring-tools/issues/966))
* _(Eclipse)_ fixed: initialize boot dashboard model lazy to avoid slow startup ([#957](https://github.com/spring-projects/spring-tools/issues/957))
* _(Eclipse)_ fixed: remove support and integration for ngrok tunnels ([#954](https://github.com/spring-projects/spring-tools/issues/954))
* _(Eclipse)_ fixed: Spring Tool Suite 17 with maven no longer copies application.properties file to the target folder ([#929](https://github.com/spring-projects/spring-tools/issues/929))

#### known issues

* _(Spring Boot)_: Even vastly improved over the previous releases, the newly introduced additional reconciling for Java source files which is used to show up additional validations and quick fixes can still cause increased memory and CPU consumption. In case you stumble upon issues in this area, feel free to disable the reconciling via `Preferences -> Extensions -> Spring Boot Tools -> Open Rewrite` (in VSCode) or `Preferences -> Language Servers -> Spring Language Servers -> Spring Boot Language Server -> Open Rewrite` (in Eclipse).

## 2023-02-01 (4.17.2 RELEASE, incl. language servers version 1.44.0)

#### updates to the Spring Tools for Eclipse distribution

* early-access builds for upcoming Eclipse 2023-03 release available via update site

#### fixes and improvements

* _(Spring Boot)_ fixed: [symbols] do not auto-limit the result of the workspace symbol request ([#915](https://github.com/spring-projects/spring-tools/issues/915))
* _(Spring Boot)_ fixed: Unit test MavenProjectParser ([#918](https://github.com/spring-projects/spring-tools/issues/918))
* _(Spring Boot)_ fixed: Give user more information about what is "java sources reconciling" ([#920](https://github.com/spring-projects/spring-tools/issues/920))
* _(Spring Boot)_ fixed: [Java-17] Enable jdt.ls.commons.test tests to execute in the maven build ([#928](https://github.com/spring-projects/spring-tools/issues/928))
* _(Spring Boot)_ fixed: update generated parser for Java properties with latest ANTLR runtime version ([#946](https://github.com/spring-projects/spring-tools/issues/946))
* _(Spring Boot)_ fixed: Bad Escape exception showing up in log ([#950](https://github.com/spring-projects/spring-tools/issues/950))
* _(Spring Boot)_ fixed: various exceptions while reconciling ([#951](https://github.com/spring-projects/spring-tools/issues/951))
* _(Spring Boot)_ fixed: NPE from OpenRewrite Java Parser - Cannot read field "info" because "env" is null ([#952](https://github.com/spring-projects/spring-tools/issues/952))
* _(Spring Boot)_ fixed: Unknown property error shown in application.yml when using java records ([#955](https://github.com/spring-projects/spring-tools/issues/955))
* _(Spring Boot)_ fixed: [upgrading] running upgrade recipe for Spring Boot 3 causes exception ([#958](https://github.com/spring-projects/spring-tools/issues/958))
* _(VSCode)_ fixed: Is it feasible to drop the activation event onLanguage:xml? ([#926](https://github.com/spring-projects/spring-tools/issues/926))
* _(VSCode)_ fixed: Error: command 'sts.vscode-spring-boot.enableClasspathListening' not found ([#939](https://github.com/spring-projects/spring-tools/issues/939))
* _(Eclipse)_ fixed: "Not properly disposed SWT resource" was caused Spring Starter Project ([#797](https://github.com/spring-projects/spring-tools/issues/797))
* _(Eclipse)_ fixed: BadLocationException shows up in error log view ([#937](https://github.com/spring-projects/spring-tools/issues/937))
* _(Eclipse)_ fixed: set focus on name field in starters wizard ([#943](https://github.com/spring-projects/spring-tools/issues/943))
* _(Eclipse)_ fixed: Could not resolve module: org.springframework.tooling.ls.eclipse.gotosymbol ([#962](https://github.com/spring-projects/spring-tools/issues/962))
* _(Concourse)_ fixed: Add instance_vars to Concourse schema ([#942](https://github.com/spring-projects/spring-tools/issues/942))
* _(Concourse)_ fixed: Add var_sources to Concourse schema ([#944](https://github.com/spring-projects/spring-tools/issues/944))

#### known issues

* _(Spring Boot)_: The newly introduced additional reconciling for Java source files which is used to show up additional validations and quick fixes can cause increased memory and CPU consumption. In case you stumble upon issues in this area, feel free to disable the reconciling via `Preferences -> Extensions -> Spring Boot Tools -> Open Rewrite` (in VSCode) or `Preferences -> Language Servers -> Spring Language Servers -> Spring Boot Language Server -> Open Rewrite` (in Eclipse).

* _(Eclipse)_: Due to a bug in the Maven Integration for Eclipse, you might some across the problem that resource files are no longer copied into the target directories ([#929](https://github.com/spring-projects/spring-tools/issues/929)). Unfortunately there is no release of the Maven Integration for Eclipse available yet that contains a fix for the issue. You can workaround this my manually triggering a `Maven -> package` build from within Eclipse or by installing the latest snapshot of the Maven Integration for Eclipse (as described in the issue).

## 2023-01-03 (4.17.1 RELEASE, incl. language servers version 1.43.0)

#### fixes and improvements

* _(Spring Boot)_ fixed: Eclipse STS 4.17 takes 96 % processor time on Intel i9 ([#934](https://github.com/spring-projects/spring-tools/issues/934))
* _(Spring Boot)_ fixed: BootLanguageServerBootApp class is taking all available cpu continuously ([#932](https://github.com/spring-projects/spring-tools/issues/932))
* _(Spring Boot)_ fixed: OpenRewrite unchecked, but always Language Server Background Job(Loading Rewrite Recipes) ([#925](https://github.com/spring-projects/spring-tools/issues/925))
* _(Spring Boot)_ fixed: [validation] spring.factories EnableAutoConfiguration key for boot 3.0 ignores 'on' setting ([#917](https://github.com/spring-projects/spring-tools/issues/917))
* _(VSCode)_ fixed: [vscode] Boot LS is broken if Java LS launch mode is 'Hybrid' ([#919](https://github.com/spring-projects/spring-tools/issues/919))

#### known issues

* _(Spring Boot)_: The newly introduced additional reconciling for Java source files which is used to show up additional validations and quick fixes can cause increased memory and CPU consumption. In case you stumble upon issues in this area, feel free to disable the reconciling via `Preferences -> Extensions -> Spring Boot Tools -> Open Rewrite` (in VSCode) or `Preferences -> Language Servers -> Spring Language Servers -> Spring Boot Language Server -> Open Rewrite` (in Eclipse).

## 2022-12-07 (4.17.0 RELEASE, incl. language servers version 1.41.0)

#### major changes to the Spring Tools for Eclipse distribution

* updated to Eclipse 2022-12 release ([new and noteworthy](https://eclipseide.org/release/noteworthy/))

#### fixes and improvements

* _(Spring Boot)_ fixed: Refreshing Live Data over HTTP is not working on VS Code ([#872](https://github.com/spring-projects/spring-tools/issues/872))
* _(Spring Boot)_ fixed: gcPauses -> jvm.gc.pause, memory -> jvm.memory.used ([#875](https://github.com/spring-projects/spring-tools/issues/875))
* _(Spring Boot)_ fixed: live information hovers are broken when running Spring Boot 3 application ([#862](https://github.com/spring-projects/spring-tools/issues/862))
* _(Spring Boot)_ fixed: fetch heap & nonHeap memory metrics together ([#874](https://github.com/spring-projects/spring-tools/issues/874))
* _(Spring Boot)_ fixed: 404 when getting live metrics over HTTP ([#879](https://github.com/spring-projects/spring-tools/issues/879))
* _(Spring Boot)_ fixed: [validation] Spring Boot support range validation messages appear and disappear again ([#887](https://github.com/spring-projects/spring-tools/issues/887))
* _(Spring Boot)_ fixed: [validation] check for superfluous @Repository annotations on standard Spring Data repositories ([#898](https://github.com/spring-projects/spring-tools/issues/898))
* _(Spring Boot)_ fixed: [validation] prepare version validation for 4.17.0 release ([#904](https://github.com/spring-projects/spring-tools/issues/904))
* _(Spring Boot)_ fixed: [validation] changing the preferences while language server is not around doesn't have any effect ([#836](https://github.com/spring-projects/spring-tools/issues/836))
* _(Spring Boot)_ fixed: [validation] convert autowired field to constructor should not run on test classes ([#902](https://github.com/spring-projects/spring-tools/issues/902))
* _(Spring Boot)_ fixed: [validation] add preferences to boot version and generation validations ([#884](https://github.com/spring-projects/spring-tools/issues/884))
* _(Spring Boot)_ fixed: [validation] add validations for new Spring Boot versions in general ([#885](https://github.com/spring-projects/spring-tools/issues/885))
* _(Spring Boot)_ fixed: [refactoring] convert autowired field to constructor should make field final ([#896](https://github.com/spring-projects/spring-tools/issues/896))
* _(Spring Boot)_ fixed: [refactoring] [validation] final polishing work ([#911](https://github.com/spring-projects/spring-tools/issues/911))
* _(Spring Boot)_ fixed: [refactoring] convert project to Spring Boot 3 doesn't update Java to 17 anymore ([#909](https://github.com/spring-projects/spring-tools/issues/909))
* _(Spring Boot)_ fixed: [refactoring] when converting a project to Spring Boot 3, always use the latest 3.0.x version ([#869](https://github.com/spring-projects/spring-tools/issues/869))
* _(Spring Boot)_ fixed: [refactoring] OutOfMemoryError: Java Heap Space ([#899](https://github.com/spring-projects/spring-tools/issues/899))
* _(Spring Boot)_ fixed: [refactoring] Exception when trying to convert project ([#900](https://github.com/spring-projects/spring-tools/issues/900))
* _(Spring Boot)_ fixed: [refactoring] converting a simple rest service guide to Spring Boot 3 fails ([#867](https://github.com/spring-projects/spring-tools/issues/867))
* _(Spring Boot)_ fixed: [refactoring] open rewrite refactoring menu item is broken when no language server is running ([#865](https://github.com/spring-projects/spring-tools/issues/865))
* _(Spring Boot)_ fixed: [refactoring] enhance Spring Boot version validation with quick fix to update ([#886](https://github.com/spring-projects/spring-tools/issues/886))
* _(Spring Boot)_ fixed: [refactoring] converting petclinic to Spring Boot 3 results in broken project ([#864](https://github.com/spring-projects/spring-tools/issues/864))
* _(Spring Boot)_ fixed: [refactoring] Migrate Boot 2 auto-config to Boot ([#908](https://github.com/spring-projects/spring-tools/issues/908))
* _(Eclipse)_ fixed: update signing certificate for pre-built third-party bubdles ([#852](https://github.com/spring-projects/spring-tools/issues/852))
* _(Eclipse)_ fixed: remove dependencies on yedit ([#870](https://github.com/spring-projects/spring-tools/issues/870))
* _(Eclipse)_ fixed: Upgrade commons-text-1.9.jar ([#892](https://github.com/spring-projects/spring-tools/issues/892))
* _(Eclipse)_ fixed: Add checksums at download page ([#906](https://github.com/spring-projects/spring-tools/issues/906))
* _(Eclipse)_ fixed: NPE in Eclipse TextMate Grammar preference page ([#912](https://github.com/spring-projects/spring-tools/issues/912))
* _(VSCode)_ fixed: make sure VSCode shows an error message when running on a JDK <17 ([#903](https://github.com/spring-projects/spring-tools/issues/903))
* _(VSCode)_ enhancement: Add shortcut to dashboard ([#876](https://github.com/spring-projects/spring-tools/issues/876)) - contributed by [Eskibear](https://github.com/Eskibear))
* _(VSCode)_ enhancement: refine walkthrough steps ([#907](https://github.com/spring-projects/spring-tools/issues/907)) - contributed by [Eskibear](https://github.com/Eskibear))
* _(VSCode)_ enhancement: update walkthrough about creating projects ([#916](https://github.com/spring-projects/spring-tools/issues/916)) - contributed by [Eskibear](https://github.com/Eskibear))
* _(Concourse)_ fixed: vscode-concourse: add dark background to light mode icon ([#845](https://github.com/spring-projects/spring-tools/issues/845)) - contributed by [bmalehorn](https://github.com/bmalehorn)
* _(Concourse)_ fixed: Concourse extension doesn't know about "pre_without_version" and "build_without_version" for a semver resource ([#849](https://github.com/spring-projects/spring-tools/issues/849))

## 2022-10-26 (4.16.1 RELEASE, incl. language servers version 1.40.0)

#### major changes to the Spring Tools for Eclipse distribution

* early access builds available for Spring Tools on Eclipse 2022-12 milestones

#### important note for upgrading from a release prior to 4.16.0 on Eclipse

* If you are upgrading an existing Spring Tools for Eclipse distribution 4.15.3 or older to 4.16.1, please take a look at the necessary manual [steps described for the upgrade to 4.16.0](https://github.com/spring-projects/spring-tools/wiki/Changelog#important-note-for-upgrading-from-a-previous-installation-on-eclipse).

#### fixes and improvements

* _(Spring Boot)_ fixed: Spring XML Config support does not show symbols with scope "File" ([#860](https://github.com/spring-projects/spring-tools/issues/860))
* _(Spring Boot)_ fixed: [open-rewrite] exception when executing quick fix for project ([#853](https://github.com/spring-projects/spring-tools/issues/853))
* _(Spring Boot)_ fixed: [refactoring] quick fix to convert autowired field to constructor param shows up even if the constructor param already exists ([#815](https://github.com/spring-projects/spring-tools/issues/815))
* _(VSCode)_ fixed: Vscode Spring Boot Tools 1.39.0 prevents Java project from Running/Debugging ([#847](https://github.com/spring-projects/spring-tools/issues/847))
* _(Eclipse)_ fixed: Web Tools Platform (WTP) validation is activated by default ([#859](https://github.com/spring-projects/spring-tools/issues/859))
* _(Eclipse)_ fixed: ask user to save dirty editors before deploying on docker ([#803](https://github.com/spring-projects/spring-tools/issues/803))

## 2022-09-16 (4.16.0 RELEASE, incl. language servers version 1.39.0)

#### major changes to the Spring Tools for Eclipse distribution

* updated to Eclipse 2022-09 release ([new and noteworthy](https://www.eclipse.org/eclipseide/2022-09/))
* new distribution build for Linux on ARM included now (experimental) - [downloads are here](https://github.com/spring-projects/spring-tools/wiki/Previous-Versions#full-distribution-on-eclipse-2022-09-425)
* m2e 2.0.5 release included in distribution builds for Eclipse

#### important note for upgrading from a previous installation on Eclipse

* Due to the major update to m2e 2.0 that comes with the Eclipse 2022-09 release, several additional third-party m2e connector extensions that the Spring Tools for Eclipse distribution had installed in the past are no longer compatible. This prevents the automatic update of installations of Spring Tools prior to 4.16.0 to the new release. There are two options how to mitigate this:
  * start with a fresh install of Spring Tools 4.16.0 for Eclipse
  * go to the `Preferences -> Installation Details` and uninstall the following features via the `Uninstall` button, then restart the IDE, do a `Check for Updates`, and do the upgrade.
    * `Maven Integration for Eclipse JDT Annotation Processor Toolkit`
    * `m2e connector for mavenarchiver pom properties`
    * `m2e connector for build-helper-maven-plugin`
* Eclipse 2022-09 comes with ANSI coloring for the console view built-in, so we don't need to third-party extension `Ansi Console` anymore. If you upgrade an existing installation, please uninstall this extension prior or after upgrading Spring Tools for Eclipse.

#### fixes and improvements

* _(Spring Boot)_ fixed: Workspace symbol null on custom annotations ([#818](https://github.com/spring-projects/spring-tools/issues/818))
* _(Spring Boot)_ fixed: organize imports causes communication issues with the language server ([#806](https://github.com/spring-projects/spring-tools/issues/806))
* _(Spring Boot)_ enhancement: Quick fix action to refactor field injection to constructor injection ([#522](https://github.com/spring-projects/spring-tools/issues/522))
* _(Spring Boot)_ fixed: Workspace symbol null on custom annotations ([#818](https://github.com/spring-projects/spring-tools/issues/818))
* _(Eclipse)_ enhancement: adapt boot launch support to new platform-enabled ansi console coloring support ([#823](https://github.com/spring-projects/spring-tools/issues/823))
* _(Eclipse)_ fixed: cleanup/remove more entries from Error Log ([#802](https://github.com/spring-projects/spring-tools/issues/802))
* _(Eclipse)_ fixed: switch live hovers in Eclipse to direct-connect after launch ([#832](https://github.com/spring-projects/spring-tools/issues/832))
* _(Eclipse)_ fixed: add switch in boot launch config to enable/disable automatic live hover connect ([#843](https://github.com/spring-projects/spring-tools/issues/843))
* _(Eclipse)_ fixed: live hover auto-connect on launch should check for actuators ([#842](https://github.com/spring-projects/spring-tools/issues/842))
* _(Eclipse)_ enhancement: spring tool suite linux arm distribution ([#841](https://github.com/spring-projects/spring-tools/issues/841))
* _(VSCode)_ fixed: Extension never activates, throwing error "Header must provide a Content-Length property" ([#811](https://github.com/spring-projects/spring-tools/issues/811))
* _(Concourse)_ fixed: Concourse extension doesn't know about "check_every: never" for a resource ([#816](https://github.com/spring-projects/spring-tools/issues/816))
* _(Concourse)_ fixed: Concourse extension doesn't know about "depth" for a semver resource ([#830](https://github.com/spring-projects/spring-tools/issues/830))
* _(Concourse)_ fixed: Concourse extension doesn't recognize URL for "registry_mirror" with a docker-image resource ([#831](https://github.com/spring-projects/spring-tools/issues/831))
* _(Concourse)_ fixed: vscode-concourse: support both .yml and .yaml files ([#838](https://github.com/spring-projects/spring-tools/issues/838)) - contributed by [bmalehorn](https://github.com/bmalehorn)
* _(Concourse)_ fixed: vscode-concourse: add language icon for pipelines & tasks ([#839](https://github.com/spring-projects/spring-tools/issues/839)) - contributed by [bmalehorn](https://github.com/bmalehorn)

## 2022-08-11 (4.15.3 RELEASE, incl. language servers version 1.38.0)

#### fixes and improvements

* _(Spring Boot)_ fixed: Spring Boot Tools slow down code complete ([#808](https://github.com/spring-projects/spring-tools/issues/808))
* _(Language Server)_ fixed: Copied files should retain copyright ownership ([#807](https://github.com/spring-projects/spring-tools/issues/807))

#### known issues

* _(Eclipse)_: Due to additional third-party add-ons being installed by default into the Spring Tools for Eclipse distribution, the Maven POM file editor still uses the old XML editor when selecting the source page of that editor (instead of the new, XML language server based one). You can workaround that by manually opening the `pom.xml` file with `Open With` and select the `Generic Editor`.

## 2022-08-03 (4.15.2 RELEASE, incl. language servers version 1.37.0)

#### fixes and improvements

* _(Spring Boot)_ fixed: Validation errors on @@ placeholders in YAML editor ([#711](https://github.com/spring-projects/spring-tools/issues/711))
* _(VSCode)_ fixed: Live process is not auto connected when app is launched in internalConsole ([#794](https://github.com/spring-projects/spring-tools/issues/794))
* _(Eclipse)_ fixed: Cleanup / reduce verbosity of diagnostic output in Eclipse logs ([#798](https://github.com/spring-projects/spring-tools/issues/798))
* _(Eclipse)_ fixed: `Not properly disposed SWT resource` was caused Spring Starter Project ([#797](https://github.com/spring-projects/spring-tools/issues/797))
* _(Eclipse)_ fixed: avoid live hover connection attempt when deploying app to docker without actuator ([#716](https://github.com/spring-projects/spring-tools/issues/716))
* _(Eclipse)_ fixed: Devtools integration with boot dash docker is broken ([#724](https://github.com/spring-projects/spring-tools/issues/724))
* _(Eclipse)_ fixed: Pause / Resume for docker boot dash malfunctions ([#783](https://github.com/spring-projects/spring-tools/issues/783))
* _(Concourse)_ fixed: Concourse extension (in vscode) doesn't allow on_error in Steps ([#737](https://github.com/spring-projects/spring-tools/issues/737))

#### known issues

* _(Eclipse)_: Due to additional third-party add-ons being installed by default into the Spring Tools for Eclipse distribution, the Maven POM file editor still uses the old XML editor when selecting the source page of that editor (instead of the new, XML language server based one). You can workaround that by manually opening the `pom.xml` file with `Open With` and select the `Generic Editor`.

## 2022-06-17 (4.15.1 RELEASE, incl. language servers version 1.36.0)

#### fixes and improvements

* _(Spring Boot)_ fixed: VScode incorrectly suggests removing @Autowired annotation from methods ([#787](https://github.com/spring-projects/spring-tools/issues/787))
* _(Spring Boot)_ fixed: VScode quick fix should not suggest removing @Autowired annotation from JUnit tests ([#786](https://github.com/spring-projects/spring-tools/issues/786))
* _(Eclipse)_ fixed: Not able to extract the new version of spring-tool-suite-4-4.15.0.RELEASE-e4.24.0-win32.win32.x86_64.self-extracting.jar on windows 11 ([#788](https://github.com/spring-projects/spring-tools/issues/788))
* _(Eclipse)_ fixed: Cannot open Spring Boot Language Server Java Editor settings menu ([#789](https://github.com/spring-projects/spring-tools/issues/789))

#### known issues

* _(Eclipse)_: Due to additional third-party add-ons being installed by default into the Spring Tools for Eclipse distribution, the Maven POM file editor still uses the old XML editor when selecting the source page of that editor (instead of the new, XML language server based one). You can workaround that by manually opening the `pom.xml` file with `Open With` and select the `Generic Editor`.

## 2022-06-15 (4.15.0 RELEASE, incl. language servers version 1.34.0)

#### major changes to the Spring Tools for Eclipse distribution

* updated to Eclipse 2022-06 release ([new and noteworthy](https://www.eclipse.org/eclipseide/2022-06/))

#### fixes and improvements

* _(Spring Boot)_ fixed: vscode-sts: an edge case of workspace symbol for @PutMapping ([#781](https://github.com/spring-projects/spring-tools/issues/781))
* _(VSCode)_ fixed: Failed to refresh live data from process 12704 - com.xxxx.xx.xxx.BillingServiceApp after retries: 10 ([#748](https://github.com/spring-projects/spring-tools/issues/748))
* _(Eclipse)_ fixed: The Spring Boot Language Server is not immediately shutdown after closing the last open editor to avoid the need to restart the server when you open the next file (related to [#568](https://github.com/spring-projects/spring-tools/issues/568))
* _(Eclipse)_ fixed: When opening symbols, open the compilation unit from the relevant project ([#769](https://github.com/spring-projects/spring-tools/issues/769))
* _(Eclipse)_ fixed: The issue with the internal web browser not being able to open HTTP URLs on macOS got fixed. If you prefer to use the internal browser instead of an external one, you can make that switch in the preferences.
* _(Concourse)_ fixed: Update Concourse registry-image schema ([#777](https://github.com/spring-projects/spring-tools/issues/777))
* _(Concourse)_ fixed: Add registry_mirror & across as a known properties ([#752](https://github.com/spring-projects/spring-tools/issues/752))

#### known issues

* _(Eclipse)_: Due to additional third-party add-ons being installed by default into the Spring Tools for Eclipse distribution, the Maven POM file editor still uses the old XML editor when selecting the source page of that editor (instead of the new, XML language server based one). You can workaround that by manually opening the `pom.xml` file with `Open With` and select the `Generic Editor`.

## 2022-04-27 (4.14.1 RELEASE, incl. language servers version 1.33.0)

#### import changes

* _(VSCode)_ enhancement: live hovers are now automatically show up when you launch a Spring Boot application in VSCode. Additional JVM args for the Spring Boot app to enable JMX are added to the launch automatically. More details can be found in the user guide section about [Live Application Information](https://github.com/spring-projects/spring-tools/wiki/Live-Application-Information).

#### fixes and improvements

* _(Spring Boot)_ fixed: use `startupSnapshot` instead of `startup` timer call to avoid wiping out the underlying data
* _(Spring Boot)_ fixed: When vscode opens a Java project for about 2 hours, the suggestion function will fail ([#750](https://github.com/spring-projects/spring-tools/issues/750))
* _(VSCode)_ improvement: add extension APIs to get live data ([#751](https://github.com/spring-projects/spring-tools/pull/751)) - contributed by @Eskibear

#### known issues

* _(Eclipse):_ There is an issue with the internal web browser opening HTTP URLs on macOS, showing an error popup from the operating system instead of opening the HTTP URL. Therefore, the default setting has changed to use the external system browser by default.

* _(Spring Boot):_ Importing Spring Guides into the IDE using Gradle can result in an exception error dialog showing up, complaining about an incompatible class file version. This is most likely due to the IDE running on the embedded JDK17 by default, but the Gradle version in some Spring Guides is not yet updated to a JDK17-compatible version of Gradle. If you face this issue, please import the Spring Guide using Gradle, as usual, ignore the error dialog, and switch to Gradle 7.3 in the `gradle-wrapper.properties` file of the imported project. Then trigger a refresh of the Gradle project using the context menu.

## 2022-03-16 (4.14.0 RELEASE, incl. language servers version 1.32.0)

#### major changes to the Spring Tools for Eclipse distribution

* updated to Eclipse 2022-03 release ([new and noteworthy](https://www.eclipse.org/eclipseide/2022-03/))

#### fixes and improvements

* _(VSCode)_ fixed: VSCode Spring boot tools 1.30.0 error trying to find JVM ([#726](https://github.com/spring-projects/spring-tools/issues/726))
* _(VSCode)_ fixed: vscode "Problems" diagnostic entries lack "source" field ([#725](https://github.com/spring-projects/spring-tools/issues/725))
* _(VSCode)_ fixed: orphan vscode extension processes left running ([#704](https://github.com/spring-projects/spring-tools/issues/704))
* _(VSCode)_ fixed: deadlock in language server process avoids process to be shutdown ([#741](https://github.com/spring-projects/spring-tools/issues/741))
* _(VSCode)_ fixed: Outline View is broken again on Windows ([#742](https://github.com/spring-projects/spring-tools/issues/742))
* _(VSCode)_ fixed: boot-java.live-information.automatic-tracking.on is not working on vscode ([#733](https://github.com/spring-projects/spring-tools/issues/733))
* _(VSCode)_ fixed: Java 17 is mis-identified as Java 8 ([#713](https://github.com/spring-projects/spring-tools/issues/713))
* _(Eclipse)_ fixed: Deadlock with Spring LSP in Eclipse 4.23 with STS 4.23 nightlies ([#729](https://github.com/spring-projects/spring-tools/issues/729))

#### known issues

* _(Eclipse):_ There is an issue with the internal web browser opening HTTP URLs on macOS, showing an error popup from the operating system instead of opening the HTTP URL. Therefore, the default setting has changed to use the external system browser by default.

* _(Spring Boot):_ Importing Spring Guides into the IDE using Gradle can result in an exception error dialog showing up, complaining about an incompatible class file version. This is most likely due to the IDE running on the embedded JDK17 by default, but the Gradle version in some Spring Guides is not yet updated to a JDK17-compatible version of Gradle. If you face this issue, please import the Spring Guide using Gradle, as usual, ignore the error dialog, and switch to Gradle 7.3 in the `gradle-wrapper.properties` file of the imported project. Then trigger a refresh of the Gradle project using the context menu.

## 2022-02-02 (4.13.1 RELEASE, incl. language servers version 1.30.0)

#### fixes and improvements

* _(Spring Boot)_ improvement: Consider if content assist can be offered for spring.config.import property keys ([#536](https://github.com/spring-projects/spring-tools/issues/536))
* _(Spring Boot)_ fixed: YAML editor generates wrong EOL characters in Windows ([#709](https://github.com/spring-projects/spring-tools/issues/709))
* _(VSCode)_ fixed: Always pop up a prompt box: indexing spring boot properties ([#697](https://github.com/spring-projects/spring-tools/issues/697))
* _(VSCode)_ fixed: Spring Boot Tools for VS Code incorrectly misidentifies internal JDK for Language Support for Java as a JRE ([#715](https://github.com/spring-projects/spring-tools/issues/715))
* _(Eclipse)_ fixed: Create or modify new project - maven update problem ([#703](https://github.com/spring-projects/spring-tools/issues/703))

#### known issues

* _(Eclipse):_ There is an issue with the internal web browser opening HTTP URLs on macOS, showing an error popup from the operating system instead of opening the HTTP URL. The best way to workaround this is to switch to an external browser in the preferences via `Preferences -> General -> Web Browser` and then select `Use External Web Browser`.

* _(Spring Boot):_ Importing Spring Guides into the IDE using Gradle can result in an exception error dialog showing up, complaining about an incompatible class file version. This is most likely due to the IDE running on the embedded JDK17 by default, but the Gradle version in some Spring Guides is not yet updated to a JDK17-compatible version of Gradle. If you face this issue, please import the Spring Guide using Gradle, as usual, ignore the error dialog, and switch to Gradle 7.3 in the `gradle-wrapper.properties` file of the imported project. Then trigger a refresh of the Gradle project using the context menu.

## 2021-12-08 (4.13.0 RELEASE, incl. language servers version 1.29.0)

#### major changes to the Spring Tools for Eclipse distribution

* updated to Eclipse 2021-12 release (including support for Java 17) ([new and noteworthy](https://www.eclipse.org/eclipseide/2021-12/))
* builds for Apple Silicon platform (ARM M1) are available now from the regular download page

#### additional changes

* _(Spring Boot)_ fixed: STS 4.12.0 (for eclipse) *.yml can't automatic prompt ([#690](https://github.com/spring-projects/spring-tools/issues/690))
* _(Spring Boot)_ fixed: A StackOverFlow error for serializable Kotlin data class for autocompletion in the Eclipse IDE ([#693](https://github.com/spring-projects/spring-tools/issues/693))
* _(Eclipse)_ fixed: Typescript comparison: An internal error occurred during: "LSP4E Linked Editing Highlight" ([#700](https://github.com/spring-projects/spring-tools/issues/700))
* _(Eclipse)_ fixed: js syntax highlight disabled by Spring Tools ([#702](https://github.com/spring-projects/spring-tools/issues/702))
* _(Eclipse)_ fixed: Cannot copy/paste from ANSI console without escape sequences ([#667](https://github.com/spring-projects/spring-tools/issues/667)) - fixed in ANSI Color Console project thanks to @mihnita

#### known issues

* _(Eclipse):_ Updates from STS <= 4.12.1 to the latest Eclipse 2021-1 release will not work due to an incompatibility between the slightly outdated m2e.egit integration that was part of STS <= 4.12.1 distributions and the newest EGit version that is included in Eclipse 2021-12. Therefore the automatic update will only update the Spring Tools components from 4.12.1 to 4.13.0, without also updating the underlying Eclipse release. If you want to updat the underlying Eclipse release as well, please uninstall the m2e.egit integration feature as a first step using the `About` dialog, then `Installation Details`, select the `Maven SCM Handler for EGit` feature and uninstall it. After that, updates to the latest Eclipse platform should work again.

* _(Eclipse):_ There is an issue with the internal web browser opening HTTP URLs on macOS, showing an error popup from the operating system instead of opening the HTTP URL. The best way to workaround this is to switch to an external browser in the preferences via `Preferences -> General -> Web Browser` and then select `Use External Web Browser`.

* _(Spring Boot):_ Importing Spring Guides into the IDE using Gradle can result in an exception error dialog showing up, complaining about an incompatible class file version. This is most likely due to the IDE running on the embedded JDK17 by default, but the Gradle version in some Spring Guides is not yet updated to a JDK17-compatible version of Gradle. If you face this issue, please import the Spring Guide using Gradle, as usual, ignore the error dialog, and switch to Gradle 7.3 in the `gradle-wrapper.properties` file of the imported project. Then trigger a refresh of the Gradle project using the context menu.

## 2021-10-27 (4.12.1 RELEASE, no language server updates)

#### important updates to the Spring Tools for Eclipse distribution

* embedded runtime upgraded to JDK17 (across all distributions, including Apple Silicon)
* Java 17 support available ([via separate add-on](https://marketplace.eclipse.org/content/java-17-support-eclipse-2021-09-421))
* [early-access builds for upcoming Eclipse 2021-12 release available](https://github.com/spring-projects/spring-tools/wiki/Previous-Versions)
* [early-access builds for Apple Silicon platform (ARM M1) available](https://github.com/spring-projects/spring-tools/wiki/Previous-Versions)

#### additional changes

* _(Eclipse)_ fixed: Alway Download sources and javadoc when I open sts (distribution includes latest m2e 1.18.2 release now) ([#692](https://github.com/spring-projects/spring-tools/issues/692))
* _(Eclipse)_ fixed: docker integration doesn't work on Apple Silicon ([#684](https://github.com/spring-projects/spring-tools/issues/684))
* _(Eclipse)_ fixed: Annoying error message on every eclipse startup if CF destination is not reachable ([#688](https://github.com/spring-projects/spring-tools/issues/688))

#### known issues

* _(Eclipse):_ There is an issue with the internal web browser opening HTTP URLs on macOS, showing an error popup from the operating system instead of opening the HTTP URL. The best way to workaround this is to switch to an external browser in the preferences via `Preferences -> General -> Web Browser` and then select `Use External Web Browser`.

## 2021-09-15 (4.12.0 RELEASE, incl. language servers version 1.28.0)

#### major changes to the Spring Tools for Eclipse distribution

* updated to Eclipse 2021-09 release (including support for Java 16) ([new and noteworthy](https://www.eclipse.org/eclipseide/2021-09/))
* Java 17 support available ([via separate add-on](https://marketplace.eclipse.org/content/java-17-support-eclipse-2021-09-421))
* [early-access builds for Apple Silicon platform (ARM M1) available](https://github.com/spring-projects/spring-tools/wiki/Previous-Versions)

#### additional changes

* _(VS Code, Spring Boot)_ fixed: [codespaces] vscode extension crashes if specified log output location doesn't work ([#676](https://github.com/spring-projects/spring-tools/issues/676))
* _(Eclipse, Spring Boot)_ improvement: Little UX improvement for Tags Editor in the Properties View ([#649](https://github.com/spring-projects/spring-tools/issues/649))
* _(Eclipse, Spring Boot)_ fixed: symbols don't work anymore in Eclipse ([#682](https://github.com/spring-projects/spring-tools/issues/682))
* _(Eclipse, Spring Boot)_ fixed: Problem with the STS/eclipse initializr for custom project types ([#660](https://github.com/spring-projects/spring-tools/issues/660))

#### known issues

* _(Eclipse):_ There is an issue with the internal web browser opening HTTP URLs on macOS, showing an error popup from the operating system instead of opening the HTTP URL. The best way to workaround this is to switch to an external browser in the preferences via `Preferences -> General -> Web Browser` and then select `Use External Web Browser`.
* _(Eclipse):_ The docker integration inside of the Boot Dashboard doesn't work on Apple Silicon ([#684](https://github.com/spring-projects/spring-tools/issues/684))

## 2021-08-18 (4.11.1 RELEASE, incl. language servers version 1.27.0)

* _(VS Code, Spring Boot)_ fixed: [codespaces] spring boot extension starting up multiple times in Codespaces setting ([#669](https://github.com/spring-projects/spring-tools/issues/669))
* _(VS Code, Spring Boot)_ fixed: [codespaces] spring boot extension doesn't find the right JDK when connecting to a codespace ([#670](https://github.com/spring-projects/spring-tools/issues/670))
* _(VS Code, Spring Boot)_ fixed: JAVA_Home should be right but still shows "Note Java 8 can still be used in your own projects" ([#664](https://github.com/spring-projects/spring-tools/issues/664))
* _(Eclipse)_ improvement: progress view shows many AsyncLiveExpression refresh messages and doesn't respond anymore ([#653](https://github.com/spring-projects/spring-tools/issues/653))
* _(Eclipse)_ improvement: latest CI builds do not show port of running app anymore ([#659](https://github.com/spring-projects/spring-tools/issues/659))
* _(Concourse)_ improvement: Property 'commit_message' not recognized for semver resources ([#655](https://github.com/spring-projects/spring-tools/issues/655))
* _(Concourse)_ improvement: GitResource schema, add missing properties ([#671](https://github.com/spring-projects/spring-tools/issues/671))
* _(Concourse)_ improvement: Unknown property 'fetch_tags' for type 'GitSource'(YamlSchemaProblem) ([#668](https://github.com/spring-projects/spring-tools/issues/668))

#### known issues

* _(Eclipse):_ There is an issue with the internal web browser opening HTTP URLs on macOS, showing an error popup from the operating system instead of opening the HTTP URL. The best way to workaround this is to switch to an external browser in the preferences via `Preferences -> General -> Web Browser` and then select `Use External Web Browser`.

## 2021-06-18 (4.11.0 RELEASE, incl. language servers version 1.26.0)

#### major changes to the Spring Tools for Eclipse distribution

* updated to Eclipse 2021-06 release (including support for Java 16) ([new and noteworthy](https://www.eclipse.org/eclipseide/2021-06/))
* early-access builds for Apple Silicon platform (ARM M1) available

#### reminder

* the Eclipse-based distribution of the Spring Tools requires a JDK11 (or newer) to run on
* the Eclipse-based distribution ships with an embedded JDK16 runtime, no need to install or configure a specific JDK to run the IDE on anymore

#### additional changes

* _(Spring Boot)_ fixed: Live data highlights disapearing after closing and reopening editor ([#616](https://github.com/spring-projects/spring-tools/issues/616))
* _(Spring Boot)_ fixed: In application.yml deprecated 'spring.profiles' is not showing a warning ([#615](https://github.com/spring-projects/spring-tools/issues/615))
* _(Spring Boot)_ fixed: Rename BootLanguagServerBootApp to BootLanguageServerBootApp ([#631](https://github.com/spring-projects/spring-tools/issues/631))
* _(VS Code, Spring Boot)_ new: new walkthrough contribution to get started with Spring Boot in VS Code
* _(VS Code, Spring Boot)_ fixed: not work when change LightWeight mode to Standard ([#628](https://github.com/spring-projects/spring-tools/issues/628))
* _(VS Code, Spring Boot)_ fixed: spring boot language server causing long waits for Java outline view when running in lightweight mode ([#642](https://github.com/spring-projects/spring-tools/issues/642))
* _(VS Code, Spring Boot)_ fixed: language server processes doesn't get shutdown properly in VSCode ([#636](https://github.com/spring-projects/spring-tools/issues/636))
* _(VS Code, Spring Boot)_ fixed: nothing shown in VS Code Outline view ([#627](https://github.com/spring-projects/spring-tools/issues/627))
* _(VS Code, Spring Boot)_ fixed: vscode spring boot language server not starting up ([#635](https://github.com/spring-projects/spring-tools/issues/635))
* _(VS Code, Spring Boot)_ fixed: VSCode extension JDK version ([#612](https://github.com/spring-projects/spring-tools/issues/612))
* _(Eclipse)_ improvement: Hide from Boot Dash" has no effect ([#613](https://github.com/spring-projects/spring-tools/issues/613))
* _(Eclipse)_ improvement: Boot Dash: flexible and configurable filters ([#614](https://github.com/spring-projects/spring-tools/issues/614))
* _(Eclipse)_ improvement: hide projects without a main class from boot dashboard automatically ([#605](https://github.com/spring-projects/spring-tools/issues/605))
* _(Eclipse)_ fixed: Very faint warnings in embedded property editor ([#611](https://github.com/spring-projects/spring-tools/issues/611))
* _(Concourse)_ improvement: VSCode extension doesn't understand glob patterns in group config ([#639](https://github.com/spring-projects/spring-tools/issues/639))
* _(Concourse)_ improvement: Step and properties not recognized ([#633](https://github.com/spring-projects/spring-tools/issues/633))

#### known issues

* _(Eclipse):_ There is an issue with the internal web browser opening HTTP URLs on macOS, showing an error popup from the operating system instead of opening the HTTP URL. The best way to workaround this is to switch to an external browser in the preferences via `Preferences -> General -> Web Browser` and then select `Use External Web Browser`.

_We skipped further 4.10.x release due to no major updates or bug fixes around at that time, and focused our work on the 4.11.0 release instead._

## 2021-03-17 (4.10.0 RELEASE, incl. language servers version 1.25.0)

#### major changes to the Spring Tools for Eclipse distribution

* updated to Eclipse 2021-03 release ([new and noteworthy](https://www.eclipse.org/eclipseide/2021-03/))

#### reminder

* the Eclipse-based distribution of the Spring Tools requires a JDK11 (or newer) to run on
* ships with an embedded JDK15 runtime, no need to install or configure a specific JDK to run the IDE on anymore

#### additional changes

* _(Spring Boot)_ enhancement: `.sts4` dir location now configurable ([#601](https://github.com/spring-projects/spring-tools/issues/601))
* _(Spring Boot)_ fixed: sometimes live hovers do not disappear ([#609](https://github.com/spring-projects/spring-tools/issues/609))
* _(Eclipse)_ fixed: debugger didn't connect automatically to apps deployed to docker from the boot dashboard
* _(Eclipse)_ fixed: STS 4.8.0 template proposals invalid ([#579](https://github.com/spring-projects/spring-tools/issues/579))
* _(Eclipse)_ fixed: Fresh sts-4.9.0 starts with errors - no way to add Task repository ([#606](https://github.com/spring-projects/spring-tools/issues/606))
* _(Eclipse)_ fixed: Error on installing Mylyn JIRA Connector in STS 4.9.0 ([#599](https://github.com/spring-projects/spring-tools/issues/599))
* _(Eclipse)_ fixed: Duplicate com.sun.xml.bind installed screw other plugins ([#588](https://github.com/spring-projects/spring-tools/issues/588))
* _(Eclipse)_ update: remove WTP-based HTML tooling from Spring Tools distribution ([#572](https://github.com/spring-projects/spring-tools/issues/572))
* _(CF Manifest)_ fixed: Error writing config: `rename ~\.cf\temp-config025076595 ~\.cf\config.json: Access is denied.` ([#577](https://github.com/spring-projects/spring-tools/issues/577))
* _(OpenVSX)_ fixed: the Spring extensions are back on the OpenVSX marketplace ([#583](https://github.com/spring-projects/spring-tools/issues/583))
* _(Concourse)_ improvement: Add display property to pipeline schema ([#607](https://github.com/spring-projects/spring-tools/pull/607)) - contributed by [@jghiloni](https://github.com/jghiloni)

_We skipped further 4.9.x release due to no major updates or bug fixes around at that time, and focused our work on the 4.10.0 release instead._

## 2020-12-16 (4.9.0 RELEASE, incl. language servers version 1.24.0)

#### major changes to the Spring Tools for Eclipse distribution

* updated to Eclipse 2020-12 release (including support for Java 15) ([new and noteworthy](https://www.eclipse.org/eclipseide/2020-12/))

#### reminder

* the Eclipse-based distribution of the Spring Tools requires a JDK11 (or newer) to run on
* ships with an embedded JDK15 runtime, no need to install or configure a specific JDK to run the IDE on anymore

#### additional changes

* _(Spring Boot)_ new: show bean startup performance metrics in live hovers and code lenses (details in the user guide)
* _(Spring Boot)_ new: show basic request mapping performance metrics in live hovers and code lensses (details in the user guide)
* _(Spring Boot)_ new: provide content-assist for constructor-arg name in Spring XML config files ([#562](https://github.com/spring-projects/spring-tools/issues/562))
* _(Spring Boot)_ fixed: language-server-internal exception happening when saving a file that has a space or other special characters in its name or path
* _(Eclipse)_ improvement: added support for custom scripts to create docker images when deploying a boot app to docker in the boot dashboard (details in the user guide)
* _(Eclipse)_ fixed: enable live hover action for more docker-related nodes in the boot dashboard
* _(Concourse)_ fixed: navigation in pipeline files with VSCode Concourse CI extension doesn't work everytime ([#483](https://github.com/spring-projects/spring-tools/issues/483))

_We skipped the 4.8.2 release due to no major updates or bug fixes around at that time, and focused our work on the 4.9.0 release instead._

## 2020-10-23 (4.8.1 RELEASE, incl. language servers version 1.23.0)

#### reminder

* the Eclipse-based distribution of the Spring Tools requires a JDK11 (or newer) to run on
* ships with an embedded JDK15 runtime, no need to install or configure a specific JDK to run the IDE on anymore

#### additional changes

* _(Spring Boot)_ fixed: Spring Boot Language Server processing java.util.Properties type configuration logic error ([#534](https://github.com/spring-projects/spring-tools/issues/534))
* _(Spring Boot)_ fixed: Add support for Spring Boot multi-document properties files ([#533](https://github.com/spring-projects/spring-tools/issues/533))
* _(Spring Boot)_ fixed: Support escaping of map keys with '[]' in Spring Boot property yaml files
* _(Spring Boot)_ fixed: Tolerate '.[' for map navigation in .properties file
* _(Eclipse)_ new: early adopter support for Eclipse 4.18 (2020-12) ([#544](https://github.com/spring-projects/spring-tools/issues/544))
* _(Eclipse)_ improvement: support container image creation and container deployment of Spring Boot apps without maven wrapper
* _(Eclipse)_ improvement: better process label for live hovers from boot apps running in docker
* _(Eclipse)_ improvement: allow docker-deployed boot apps to find each other (via simple network setup inside of docker)
* _(Eclipse)_ improvement: automatically disable code hotswap when running a Spring Boot app with devtools in debug mode (to avoid conflicts between devtools and hot swap both try to update code in the running process)
* _(Eclipse)_ update: updated embedded JRE to JDK15, including the src.zip now
* _(Eclipse)_ update: re-organized Spring-related preference pages
* _(Eclipse)_ update: removed `-Xverify:none` and `-noverify` from the default fast startup settings for boot app launch configs
* _(Eclipse)_ update: default PWS endpoint URL removed from the dialog to create Cloud Foundry targets in the boot dashboard (since PWS is going away)
* _(Eclipse)_ fixed: errors appear in log when pausing docker containers
* _(Eclipse)_ fixed: do not show breakpoint warning when starting up a Spring Boot app
* _(Eclipse)_ fixed: added missing high-res and dark-mode-compatible icons for docker support in Spring Boot dashboard
* _(Eclipse)_ fixed: sometimes live hovers do not show up automatically after launching a boot app in docker
* _(Eclipse)_ fixed: improved stability when deploying multiple apps simultaneously to docker via the boot dashboard
* _(Eclipse)_ fixed: problem showing live request mappings for eureka-based apps
* _(Eclipse)_ fixed: dropdown in Spring Symbols view shows up with transparent background on Linux
* _(Concourse)_ fixed: support pipeline directory as well see ([#524](https://github.com/spring-projects/spring-tools/issues/524), [#525](https://github.com/spring-projects/spring-tools/issues/525)) - contributed by @ramonskie

## 2020-09-17 (4.8.0 RELEASE, incl. language servers version 1.22.0)

#### major changes to the Spring Tools for Eclipse distribution

* updated to Eclipse 2020-09 release
* requires a JDK11 to run on
* ships with an embedded JDK14 runtime, no need to install or configure a specific JDK to run the IDE on anymore
* includes Eclipse Docker tooling by default now (in addition to the nice docker integration for the Spring Boot Dashboard)
* includes Wild Web Developer tooling now ([#354](https://github.com/spring-projects/spring-tools/issues/354)), including advanced support for JavaScript, TypeScript, HTML, and more

#### additional changes

* _(Spring Boot)_ fix: Eclips shows error on `@ConditionalOnExpression("${downlink.active:false}")` ([#529](https://github.com/spring-projects/spring-tools/issues/529))
* _(Eclipse)_ improvement: added action to jump from boot dashboard docker integration to docker explorer
* _(Eclipse)_ improvement: added actions to pause an resume docker containers
* _(Eclipse)_ change: local cloud services are now hidden by default and can be enabled via the boot dashboard view drop-down
* _(Eclipse)_ fixed: run spring boot app in debug mode in docker container now works with Spring Boot Devtools being enabled
* _(Eclipse)_ fixed: add starters wizard now updates the projects definition automatically after pressing finish to get new resources into the right configuration automatically
* _(Eclipse)_ fixed: improved a few icons for dark theme ([#472](https://github.com/spring-projects/spring-tools/issues/472))
* _(Eclipse)_ fixed: check for JDK vs. JRE improved for JDK >= 9 case ([#530](https://github.com/spring-projects/spring-tools/issues/530), [#531](https://github.com/spring-projects/spring-tools/issues/531))

#### known limitations

* _(Eclipse)_: due to the introduction of Wild Web Developer components to the default distribution package, you might hit a wrong error message when working with Spring Integration XML config files in your projects. This is caused by the project-related XSD namespace solution mechanism not yet being ported to the new XML tooling of the Wild Web Developer package. Therefore the XML language server which is embedded in there creates a wrong error message in certain cases. While we are working on porting the project-related XSD namespace resolution mechanism to this new context, you can workaround this issue by disabling the XML language server in the preferences. The details of this are described here: https://github.com/spring-projects/spring-tools/issues/447

## 2020-08-27 (4.7.2 RELEASE, incl. language servers version 1.21.0)

#### new wizard to add Spring Boot starters to existing projects

* _(Eclipse)_ new: this releases introduces a completely new wizard in Eclipse to add Spring Boot starter modules to existing projects. Take a look at the user guide section about it to learn all about this new and way more flexible way to add modules to your Spring Boot projects.

#### new experimental early version of support for Spring Boot on Docker (incl. Spring Boot container image support)

* _(Eclipse)_ new: this releases introduces an experimental early version of support for the Spring Boot OCI image building support in combination with Docker. You can now use the Spring Boot Dashboard in Spring Tools for Eclipse to create images and run them on docker, debug the app on Docker and use Spring Boot Devtools on Docker - and all this is just one click away. Check out the preliminary section about it in the user guide.

#### additional changes

* _(Eclipse)_ enhancement: Spring Tools for Eclipse distributions now have the standard Eclipse tooling for Docker pre-installed
* _(Eclipse)_ fixed: wizard to grab Spring guide projects now shows errors that happen while downloading the projects in dialog title section
* _(Eclipse)_ fixed: live hover caused exceptions in certain situations, fix contributed to lsp4e project
* _(Eclipse)_ enhancement: deploy Java 11 based Spring apps to Cloud Foundry now easier via the boot dashboard

## 2020-07-30 (4.7.1 RELEASE, incl. language servers version 1.20.0)

* _(Spring Boot)_ enhancement: Syntax check for Annotations with Spring Expression Language ([#475](https://github.com/spring-projects/spring-tools/issues/475))
* _(Spring Boot)_ fixed: hard to reproduce BadLocationException inside of language server fixed now, occurred e.g. in ([#451](https://github.com/spring-projects/spring-tools/issues/451))
* _(Concourse)_ fixed: Typo in README ([#494](https://github.com/spring-projects/spring-tools/issues/494))
* _(Eclipse)_ new: early access update sites and distribution builds for Eclipse 2020-09 available now (and requires JDK11 to run)
* _(Eclipse)_ new: Spring Symbols view has a button to refresh the output (re-run the search)
* _(Eclipse)_ update: outdated support for Buildship 2 removed
* _(Eclipse)_ improvement: old Spring Boot launch configs are now "fixed" automatically to exclude test classes again
* _(Eclipse)_ improvement: new Spring Symbols view now works a lot better when selecting the file scope (also takes selections from package explorer into account)
* _(Eclipse)_ improvement: cursor is now set to the end of the filter text field after selecting a predefined search (fixed on macOS)
* _(Eclipse)_ improvement: boot dashboards properties page for live data of cf-deployed apps now show better hint when live data is missing
* _(Eclipse)_ fixed: "software user agreement" refers to untraceable license ([#484](https://github.com/spring-projects/spring-tools/issues/484))
* _(Eclipse)_ fixed: Spring Tools Does Not Start After Installing Papyrus Plugin ([#499](https://github.com/spring-projects/spring-tools/issues/499))
* _(Eclipse)_ fixed: language server now being shutdown correctly when used by new Spring Symbols view
* _(Eclipse)_ fixed: it is possible now to install the Spring Tools into an existing Eclipse via the Spring Tools p2 repo only - the main Eclipse update site doesn't have to be enabled anymore ([#497](https://github.com/spring-projects/spring-tools/issues/497))

## 2020-06-18 (4.7.0 RELEASE, incl. language servers version 1.19.0)

* _(Spring Boot)_ bugfix: automatic live hover detection works again reliably
* _(Eclipse)_ update: Spring Tools for Eclipse distribution updated to Eclipse 2020-06 release
* _(Eclipse)_ improvement: added support for multiple instances of symbols view
* _(Eclipse)_ improvement: added favorites dropdown to symbols view
* _(Eclipse)_ improvement: boot dashboard shows request mappings, beans, and the environment of running apps now if SSH tunnel is enabled for the app on CF
* _(Eclipse)_ update: Support SemVer format in Spring Initializr wizard ([#473](https://github.com/spring-projects/spring-tools/issues/473))
* _(Eclipse)_ bugfix: STS 4.6.2 and Eclipse 2020-06 RC1: FrameworkEvent ERROR ([#477](https://github.com/spring-projects/spring-tools/issues/477))
* _(Eclipse)_ bugfix: select manifest action for cf apps in boot dashboard doesn't show SSH option anymore
* _(VSCode)_ improvement: Flag to configure the "JAVA_HOME or PATH..." message display ([#478](https://github.com/spring-projects/spring-tools/issues/478))
* _(VSCode)_ bugfix: green live hovers markers are no longer gone after switching to a different editor

## 2020-05-28 (4.6.2 RELEASE, incl. language servers version 1.18.0)

* _(Spring Boot)_ improvement: additional check to auto-connect live hovers only when actuators are on the project classpath ([#450](https://github.com/spring-projects/spring-tools/issues/450))
* _(Spring Boot)_ improvement: added content assist for keys that exist in YAML and properties files ([#427](https://github.com/spring-projects/spring-tools/issues/427))
* _(Spring Boot)_ improvement: Yaml editor gives error when using @..@ placeholders ([#190](https://github.com/spring-projects/spring-tools/issues/190))
* _(Spring Boot)_ bugfix: super type hierarchy lookup might fail
* _(Spring Boot)_ bugfix: quickly restarting app caused error popup from live hover mechanism to show up
* _(Eclipse)_ improvement: early access version of new Spring symbols view
* _(Eclipse)_ performance: fixed several issues that could have caused slowing down source code editing in the Java editor ([#435](https://github.com/spring-projects/spring-tools/issues/435)) ([#405](https://github.com/spring-projects/spring-tools/issues/405))
* _(Eclipse)_ improvement: manually registered servlet mapping is missing from live request mapping tab in boot dashboard ([#452](https://github.com/spring-projects/spring-tools/issues/452))
* _(Eclipse)_ bugfix: fixed compatibility issue with newer m2e versions that ship with Eclipse 2020-06
* _(Eclipse)_ bugfix: fixed lots of NPE when scrolling down in live hovers
* _(VSCode/Theia)_ bugfix: Fix null reference when no JVM was found - contributed by [@tfriem](https://github.com/tfriem)
* _(Concourse)_ improvement: add support for set-pipeline step ([#464](https://github.com/spring-projects/spring-tools/issues/464)) - contributed by [@deepakmohanakrishnan1984](https://github.com/deepakmohanakrishnan1984)

## 2020-04-23 (4.6.1 RELEASE)

* _(Spring Boot)_ improvement: Spring yaml validation doesn't understand the "<<:" syntax ([#440](https://github.com/spring-projects/spring-tools/issues/440))
* _(Spring Boot)_ improvement: YAML Property completion: Superclass properties not detected in case of List or Map ([#449](https://github.com/spring-projects/spring-tools/issues/449))
* _(Spring Boot)_ improvement: improved performance for content-assist for Spring XML config files
* _(Spring Boot)_ bugfix: Quick Fix for unknown properties broken ([#442](https://github.com/spring-projects/spring-tools/issues/442))
* _(Eclipse)_ improvement: early access builds on Eclipse 2020-06 milestone builds available
* _(Eclipse)_ improvement: reduced timeout for ls-based content-assist for the Java Editor, so broken or slow language server behavior should not damage JDT content-assist experience anymore
* _(Eclipse)_ improvement: vastly reduced communication traffic around classpath changes between Eclipse and the Spring Boot language server
* _(Eclipse)_ improvement: async retrieval of properties of remote apps in boot dashboard to avoid UI freezes or delays
* _(Eclipse)_ bugfix: org.eclipse.mylyn.wikitext.markdown required to update to 4.6.0 ([#429](https://github.com/spring-projects/spring-tools/issues/429))
* _(Eclipse)_ bugfix: remote targets in boot dashboard always re-appeared after deleting them
* _(Eclipse)_ bugfix: errors being logged at language server startup, related LSP4E rename handler
* _(VSCode)_: Visual Studio Code extensions now available from the https://open-vsx.org marketplace

## 2020-03-19 (4.6.0 RELEASE)

* _(Spring Boot)_ performance: improved performance while scanning projects for symbols
* _(Spring Boot)_ performance: improved performance when multiple files change at once (e.g. after a switch to a different branch or a git pull + refresh)
* _(Eclipse)_: Spring Tools for Eclipse distribution updated to Eclipse 2020-03 release
* _(Eclipse)_ bugfix: source lookup for Spring Boot launch configs works again
* _(Eclipse)_ documentation: There is a new section in the user documentation that focuses on migrating an existing workspace from Spring Tool Suite 3 to Spring Tools 4: https://github.com/spring-projects/spring-tools/wiki/STS3-Migration

## 2020-01-22 (4.5.1 RELEASE)

* _(Spring Boot)_ improvement: live hover mechanism now reports connection failures
* _(Eclipse)_ improvement: Add support for async completions in 4.15 ([#402](https://github.com/spring-projects/spring-tools/issues/402)) - PR from @gayanper
* _(Eclipse)_ improvement: Early access builds for Eclipse 4.15 available
* _(Eclipse)_ fixed: auto-completion inserted extra newline for params in `@Value` annotations
* _(Eclipse)_ fixed: Boot Dashboard cannot start app when Eclipse project name contains spaces ([#403](https://github.com/spring-projects/spring-tools/issues/403))
* _(Eclipse)_ fixed: NPE in PropertiesJavaDefinitionHandler.adjustedHighlightRangeForKey ([#401](https://github.com/spring-projects/spring-tools/issues/401))
* _(Eclipse)_ fixed: builds on Eclipse 4.14 include latest m2e snapshot components to fix an issue when running JUnit 5 tests

## 2019-12-19 (4.5.0 RELEASE)

* various improvements to the Spring Tools user guide
* _(Spring Boot)_ improvement: better and more consistent labels for running processes in live hover actions across the board
* _(Eclipse)_: Spring Tools for Eclipse distribution updated to Eclipse 2019-12 release
* _(Eclipse)_ improvement: progress updates from new live hover mechanism now appears in Eclipse as well
* _(Eclipse)_ bugfix: fixed NPE when deleting apps from CF via the boot dashboard
* _(Eclipse)_ bugfix: finish button was disabled after selecting an org/space when creating a CF target in the boot dashboard


## 2019-11-21 (4.4.2 RELEASE)

* _(Spring Boot), (Eclipse)_ enhancement: new actions to connect/refresh/disconnect live hover information for running Spring Boot projects now available from the Boot Dashboard menus (context-menu + view toolbar)
* _(Spring Boot), (Eclipse)_ enhancement: additional preference options added for live hover mechanism
* _(Spring Boot), (Eclipse)_ enhancement: Optional link console tab with Boot Dashboard selection ([#386](https://github.com/spring-projects/spring-tools/issues/386))
* _(Spring Boot), (Eclipse)_ bugfix: live hovers show up again for projects based on newer versions of Spring Boot and being deployed to a CF target
* _(Spring Boot), (Eclipse)_ bugfix: strange sorting of content-assist proposals for property keys in `@Value` annotation params
* _(Spring Boot), (VSCode)_: early version of more detailed progress reporting for live hover information mechanism
* _(Spring Boot)_ bugfix: CTRL-click in yaml file inaccurate (for 'nested' properties)
* _(Eclipse)_ bugfix: Eclipse refactoring crash when rename a class with refactoring ([#399](https://github.com/spring-projects/spring-tools/issues/399))
* _(Concourse)_ enhancement: Concourse extension doesn't know about check_every for a resource type
   ([#382](https://github.com/spring-projects/spring-tools/issues/382))
* _(Concourse)_ enhancement: Concourse extension doesn't know about on_error for jobs
   ([#383](https://github.com/spring-projects/spring-tools/issues/383))
* _(Concourse)_ enhancement: complains about old_name in a job
   ([#388](https://github.com/spring-projects/spring-tools/issues/388))
* _(Concourse)_ enhancement: Fix concourse task schema
   ([#387](https://github.com/spring-projects/spring-tools/issues/387)) - PR from @z4ce
* _(Concourse)_ enhancement: Add support for `build_log_retention` attribute in 'Job'
   ([#389](https://github.com/spring-projects/spring-tools/issues/389))
* _(Concourse)_ enhancement: Support validation and completions inside `params` of `resource_type`
   ([#390](https://github.com/spring-projects/spring-tools/issues/390))
* _(Concourse)_ enhancement: Concourse 'aggregate' property is now marked as deprecated


## 2019-10-24 (4.4.1 RELEASE)

* _(Spring Boot)_ Provide UI to allow user to explicitly connect/disconnect to/from processes to collect Live Hover data from. See the [wiki](https://github.com/spring-projects/spring-tools/wiki/Live-Application-Information#managing-live-data-connections-to-local-processes) for details.
* _(Spring Boot)_, _(Eclipse)_ enhancement: Goto Symbol now also works from XML bean files.
* _(Spring Boot)_, _(Eclipse)_ fixed: Completion in `application.properties` sometimes leaves some 'garbage' text.
* _(Spring Boot)_: improve performance of xml symbol scanning.
* _(Spring Boot)_: updated lsp4xml to 0.9.1 to address ([CVE-2019-18212](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2019-18212)) + ([CVE-2019-18213](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2019-18213))
* _(Spring Boot)_: improve performance of xml symbol scanning.
* _(Concourse)_ enhancement: added support for `registry-image` resource type.
   ([#380](https://github.com/spring-projects/spring-tools/issues/380))

## 2019-09-19 (4.4.0 RELEASE)

#### Quick Text Search now contributed to Eclipse

* starting with the Eclipse 2019-09 release, the famous Quick Text Search feature of the Spring Tools will be part of the Eclipse platform. The feature got successfully contributed to the Eclipse platform by the Pivotal team.
* as a consequence, distributions of the Spring Tools for Eclipse 2019-09 will not include the old version of the Quick Text Search anymore.

#### Changes

* _(Spring Boot)_ fixed: Adding/removing bean in XML file doesn't update the symbol index
* _(Concourse)_ fixed: in_parallel - support both array of steps; and explicit "steps" child ([#345](https://github.com/spring-projects/spring-tools/issues/345))
* _(Concourse)_ fixed: support 'inputs' property for type 'PutStep' ([#341](https://github.com/spring-projects/spring-tools/issues/341))
* _(Eclipse)_ fixed: IDE hangs on startup due to deadlock
* _(Eclipse)_ fixed: Pixelated icon in dark theme ([#359](https://github.com/spring-projects/spring-tools/issues/359))
* _(Eclipse)_ fixed: Wrong coloring during debugging for Spring components in the dark theme ([#357](https://github.com/spring-projects/spring-tools/issues/357))
* _(Eclipse)_ fixed: Text cut of in Spring Dependency wizard ([#350](https://github.com/spring-projects/spring-tools/issues/350))
* _(VSCode)_ fixed: show error message when manually configured JDK is not there

## 2019-08-14 (4.3.2 RELEASE)

#### Quick Text Search now contributed to Eclipse

* starting with the Eclipse 2019-09 release (coming up in late September 2019), the famous Quick Text Search feature of the Spring Tools will be part of the Eclipse platform. The feature got successfully contributed to the Eclipse platform by the Pivotal team.
* as a consequence, distributions of the Spring Tools on Eclipse 2019-09 will not include the old version of the Quick Text Search anymore. Spring Tools for Eclipse based on earlier versions of Eclipse (like this one, which is based on Eclipse 2019-06) will continue to include the Quick Text Search from Pivotal.

#### Changes

* _(Spring Boot)_ fixed: CTRL-click navigation does not handle properties on super class correctly ([#326](https://github.com/spring-projects/spring-tools/issues/326))
* _(Spring Boot)_ fixed: Configuration property analysis does not handle properties written in snake_case correctly ([#327](https://github.com/spring-projects/spring-tools/issues/327))
* _(CF Manifest)_ fixed: docker not supported in vscode manifest extension ([#302](https://github.com/spring-projects/spring-tools/issues/302))
* _(Concourse)_ fixed: VS Code Extensions missing Cloud Foundry params options ([#330](https://github.com/spring-projects/spring-tools/issues/330))
* _(Concourse)_ fixed: Snippet completions in vscode-concourse not working
* _(Eclipse)_ fixed: language server processes not being terminated correctly under specific circumstances, resulting in many language server processes keep running while Eclipse is open
* _(Eclipse)_ fixed: Eclipse Language Server cannot be resolved because of a uses constraint violation ([#325](https://github.com/spring-projects/spring-tools/issues/325))
* _(Eclipse)_ fixed: UI freezes caused by xmlnamespace support? ([#318](https://github.com/spring-projects/spring-tools/issues/318))
* _(Eclipse)_ fixed: Ignore unrelated property files ([#320](https://github.com/spring-projects/spring-tools/issues/320))
* _(Eclipse)_ fixed: Edit Starters sometimes confused whether 'cloud-function' starter is selected ([#315](https://github.com/spring-projects/spring-tools/issues/315))
* _(Eclipse)_ fixed: missing javax.inject import causes CF integration in boot dashboard to fail
* _(Eclipse)_ fixed: Latest snapshot Spring Tools on eclipse 4.12 validates my .gitignore file as yaml
* _(Eclipse)_ fixed: In Eclipse 4.13 running spring boot app with ansi console output enabled breaks the console
* _(Eclipse)_ fixed: avoid timeout exception when language server is not ready yet
* _(Eclipse)_ update: Update Boot CLI and Cloud CLI
* _(VSCode)_ fixed: Spring boot tool vscode extension is causing system to run out of disk space ([#328](https://github.com/spring-projects/spring-tools/issues/328))

## 2019-07-12 (4.3.1 RELEASE)

* _(all language servers)_ performance: further improvements to the language server startup time
* _(Spring Boot)_ fixed: wrong error markers in properties files ([#314](https://github.com/spring-projects/spring-tools/issues/314))
* _(VS Code)_ fixed: vscode goto definition error with lsp ([#309](https://github.com/spring-projects/spring-tools/issues/309))
* _(Eclipse)_ fixed: Spring Tools can now be installed again into an existing Eclipse install when running on JDK8
* _(Eclipse)_ fixed: deadlock when starting up the Spring Boot language server for workspaces with many projects
* _(Eclipse)_ fixed: cannot launch apps in boot dashboard anymore when using early builds of Eclipse 2019-09 (4.13)
* _(Eclipse)_ improved, but not completely fixed yet: freeze when opening pom.xml file - if you still experience slowness here, please apply the workaround as documented in the issues comment ([comment on #314](https://github.com/spring-projects/spring-tools/issues/318#issuecomment-510851757))

## 2019-06-21 (4.3.0 RELEASE)

#### Theia now officially supported, Atom support depcrecated

* starting with the 4.3.0 release, Theia joins the list of officially supported client environments for the various language servers that are included in Spring Tools 4.
* the support for Atom is now deprecated and will no longer be part of the officially supported clients for the Spring Tools 4. If someone from the community would like to step up and continue to work on the support for Atom, please feel free to contact us.

#### Changes

- _(Spring Boot)_ improvement: project classpath notifications now happen in batch on startup to further optimize performance and job load on the Eclipse side
- _(Spring Boot)_ improvement: symbols are now being re-created if dependent types change
- _(Spring Boot)_ fixed: Slow code completion takes more than a 1 sec. ([#293](https://github.com/spring-projects/spring-tools/issues/293))
- _(Spring Boot)_ fixed: content-assist for Spring XML config files now working again in VS Code and Theia
- _(Spring Boot)_ fixed: ClassCast Exception in Boot LS while application.yml file opened in the editor
- _(Spring Boot)_ fixed: Anonymous inner type beans don't have boot hints
- _(CF Manifest)_ fixed: CF manifest editor supports manifest files with number of instances set to zero
- _(CF Manifest)_ fixed: content-assist in CF manifest editor showed error when it should not
- _(Concourse)_ fixed: Added support for `vars` property in task step ([#307](https://github.com/spring-projects/spring-tools/issues/307))
- _(Eclipse)_ fixed: quickly restarting apps in boot dashboard multiple times could cause failures
- _(Eclipse)_ fixed: strange exceptions being logged when deleting apps on CF that had SSH tunnels active
- _(Eclipse)_ fixed: icon background painting issue in boot dashboard on retina displays when running on Eclipse 4.12

## 2019-05-24 (4.2.2 RELEASE)

#### Attention

* there is a bug in the m2e support in Eclipse ([#547340](https://bugs.eclipse.org/bugs/show_bug.cgi?id=547340)) when using the maven-jar-plugin in version 3.1.2 in your project (which is the version that the latest Spring Boot release upgraded to). __The Spring Tools 4.2.2 distributions for Eclipse contain a fixed version of the m2e components__. Updates will get the fixed version automatically. An alternative workaround is to downgrade the maven-jar-plugin version to 3.1.1 in your pom file via:

```
<properties>
  <maven-jar-plugin.version>3.1.1</maven-jar-plugin.version>
</properties>
```

#### Changes

* _(all language servers)_ performance: additional improvements to language server startup time
* _(Spring Boot)_ new: additional fine-grained preferences for Spring XML config file support
* _(Spring Boot)_ new: navigation for bean identifiers, bean classes, and property names for Spring XML config files
* _(Spring Boot)_ new: content-assist rolled out for many more Spring XML config elements and attributes
* _(Spring Boot)_ new: live bean information now showing up in types from class files (when source code is shown) - _VSCode and Theia only at the moment_
* _(Spring Boot)_ improvement: hugely improved content-assist for bean class attribute in Spring XML config files (incl. package name proposals and vastly improved performance)
* _(Spring Boot)_ improvement: property name content-assist in Spring XML config files now shows proposals from properties defined in supertypes, too
* _(Spring Boot)_ improvement: symbol scanning skips output folders now
* _(Spring Boot)_ fixed: Detect @RequestMapping with path defined as constant instead of literal string ([#281](https://github.com/spring-projects/spring-tools/issues/281))
* _(Spring Boot)_ fixed: NPE when invoking property name content-assist in XML file without bean class being defined
* _(Spring Boot)_ fixed: tags in yaml files with dollar signs throw IllegalGroupReference in properties editor
* _(CF Manifest)_ new: added support for anchors and references
* _(CF Manifest)_ fixed: zero instances in manifest file now supported
* _(Concourse)_ fixed: Concourse VSCode Does not recognize "initial_path" param for S3 resource ([#284](https://github.com/spring-projects/spring-tools/issues/284))
* _(Eclipse)_ new: added project-related XSD schema resolution
* _(Eclipse)_ improvement: replaced old CF manifest editor with new one based on the generic editor + language server
* _(Eclipse)_ fixed: high CPU and memory spikes when code minings and live hovers are active ([#292](https://github.com/spring-projects/spring-tools/issues/292))
* _(Eclipse)_ fixed: Cannot find the option Run On Server under Run As ([#283](https://github.com/spring-projects/spring-tools/issues/283))
* _(Eclipse)_ fixed: focus lost in Spring starter wizard when going forth and back between the wizard pages
* _(Eclipse)_ fixed: pushing an app to CF via the boot dashboard caused exception when health-check-type was set to http

## 2019-04-18 (4.2.1 RELEASE)

* _(all language servers)_ performance: language server startup time reduced
* _(Spring Boot)_ performance: additional performance and memory footprint improvements to symbol indexing, eats now less memory and is faster while doing the initial indexing run
* _(Spring Boot)_ new: content-assist for bean types in Spring XML config files
* _(Spring Boot)_ new: content-assist for property names in Spring XML config files
* _(Spring Boot)_ new: content-assist for bean references in property definitions in Spring XML config files (very rough early cut, needs a lot more work on proposal content, number of proposals, and sorting)
* _(Spring Boot)_ improvement: limit the number of XML files that are scanned for bean symbols, output folders now ignored
* _(Spring Boot)_ fixed: Ctrl-click in Java editor in Eclipse wasn't working due to issue with hyperlink detector
* _(Eclipse)_ fixed: empty property values in custom properties not set when launching boot apps ([#275](https://github.com/spring-projects/spring-tools/issues/275))
* _(Eclipse)_ fixed: content-assist doesn't activate (restart) old language servers anymore
* _(Eclipse)_ fixed: Double click on any Live Beans Graph node yields to NullPointerException ([#300](https://github.com/spring-projects/spring-ide/issues/300))
* _(VSCode, Atom, Theia)_ improvement: JVM args can now be configured for language server processes

## 2019-03-28 (4.2.0 RELEASE)

* _(Spring Boot)_ new: Allow configuration of VM arguments for LSP process "PropertiesLauncher" ([#211](https://github.com/spring-projects/spring-tools/issues/211))
* _(Spring Boot)_ performance: major performance improvements to symbol indexing infrastructure by caching created symbols across language server starts
* _(Spring Boot)_ performance: replaced internal type indexing with communication to JDT (language server) to save time and memory spend for keeping our own type index
* _(Eclipse)_ new: distribution updated to Eclipse 2019-03
* _(Eclipse)_ new: enables Spring JMX support now by default in Spring Boot launch configs
* _(Eclipse)_ fixed: bug that caused language servers (especially live hovers) to be totally out-of-sync when editing java source code
* _(Eclipse)_ fixed: several limitations for live beans navigating to bean types and bean resources
* _(Eclipse)_ fixed: eclipse 4.10 install sts4 4.1.2,all source java class Ctrl+left mouse button will fail ([#205](https://github.com/spring-projects/spring-tools/issues/205))
* _(Eclipse)_ fixed: Plug-in "org.springframework.ide.eclipse.boot.wizard" was unable to instantiate class ([#202](https://github.com/spring-projects/spring-tools/issues/202))
* _(Eclipse)_ update: switched p2 update repositories to https

## 2019-02-21 (4.1.2 RELEASE)

* _(Spring Boot)_ new: live hover information for bean wirings now supports war-packaged boot apps running in a local server installation
* _(Spring Boot)_ new: live hover information for `@Value` annotations ([#177](https://github.com/spring-projects/spring-tools/issues/177))
* _(Spring Boot)_ new: property completion now works for `.yaml` files as well ([#191](https://github.com/spring-projects/spring-tools/issues/191))
* _(Spring Boot)_ new: bean symbols from XML config files now include exact location information
* _(Spring Boot)_ new: bean symbols from XML config files now generated for beans without a bean ID, too
* _(Spring Boot)_ fixed: navigate to resource in live hovers for apps running on CF works again
* _(Spring Boot)_ fixed: ConcurrentModificationException while retrieving symbols from language server
* _(Spring Boot)_ fixed: race condition that sometimes caused initial project to be not indexed for symbols
* _(Spring Boot)_ fixed: search for symbols in project now happens on the server side to avoid no project-related symbols showing up on the client side before you start typing in a query
* _(Spring Boot)_ performance: improvement to further reduce the CPU load when checking processes for live hovers ([#140](https://github.com/spring-projects/spring-tools/issues/140))
* _(Spring Boot)_ performance: the language server doesn't trigger a full source and javadoc download for Maven projects anymore
* _(Concourse)_ new: support for hierarchical symbols in file added, produces nice outline view information now
* _(Concourse)_ new: support for YAML anchors, references, extend added ([#58](https://github.com/spring-projects/spring-tools/issues/58))
* _(Concourse)_ fixed: Concourse extension doesn't know about tag_file for docker-image resource ([#197](https://github.com/spring-projects/spring-tools/issues/197))
* _(Concourse)_ fixed: Concourse extension confused by docker-image resource type ([#196](https://github.com/spring-projects/spring-tools/issues/196))
* _(Concourse)_ fixed: valid uri's are flagged as errors in git resource ([#194](https://github.com/spring-projects/spring-tools/issues/194))
* _(Concourse)_ fixed: content-assist can't deal with empty lines
* _(VSCode)_ fixed: "class" snippet is not available ([#192](https://github.com/spring-projects/spring-tools/issues/192))
* _(Eclipse)_ new: quick text search can be switched to non-modal mode ([#189](https://github.com/spring-projects/spring-tools/issues/189))
* _(Eclipse)_ new: quick text search allows results to be filtered for certain file types ([#185](https://github.com/spring-projects/spring-tools/issues/185))
* _(Eclipse)_ new: boot dashboards live beans view allows navigation to types and resources
* _(Eclipse)_ new: navigate to symbol dialog now shows the mode it is in (symbols in workspace, project, file)
* _(Eclipse)_ fixed: startup performance regression found in early builds on Eclipse 4.11
* _(Eclipse)_ fixed: jumping to symbols from XML config files now works and selects the right range in the XML source editor

## 2019-01-24 (4.1.1 RELEASE)

#### Contributions

* [gayanper](https://github.com/gayanper): [navigation] Allow filtering by project in Find Spring Elements list ([#173](https://github.com/spring-projects/spring-tools/issues/173)) _- (limited to the Eclipse client at the moment)_

#### Other changes

* _(Spring Boot)_ quick navigation via symbols now available for non-Boot Spring projects
* _(Spring Boot)_ live hover informations for bean wirings now available for non-Boot Spring projects - _for details how to enable this for your apps, take a look at the [user guide](https://github.com/spring-projects/spring-tools/wiki/Live-Application-Information) section for that_
* _(Spring Boot)_ added support for deprecated properties (including corresponding quick-fix) 
* _(Spring Boot)_ quick fix to generate default metadata for missing properties ([#101](https://github.com/spring-projects/spring-tools/issues/101))
* _(Spring Boot)_ first steps towards generating symbols for Spring XML config files ([#108](https://github.com/spring-projects/spring-tools/issues/108#issuecomment-455135918))
* _(Spring Boot)_ fixed: live hovers don't show up for classes with a name starting with multiple upper case charatecters
* _(Spring Boot)_ fixed: type and resource navigation in bean live hovers don't work for types and resources from dependencies
* _(Eclipse)_ Spring Boot Dashboard now includes a new tab that shows all the defined properties (including their values) of a live running Spring Boot application
* _(Eclipse)_ Spring Tools distribution now includes m2e-wtp extensions by default, allowing war-packaged Spring (Boot) projects to be deployed to a local Tomcat installation via the Servers integration in Eclipse ([#154](https://github.com/spring-projects/spring-tools/issues/154))
* _(Eclipse)_ content-assist in property editors now shows up automatically while typing ([#182](https://github.com/spring-projects/spring-tools/issues/182))
* _(Eclipse)_ live hovers in Eclipse how show up with a separator between live hover and regular JDT content)
* _(Eclipse)_ content-assist details containing markdown now rendered nicely
* _(Eclipse)_ fixed: Run As Spring Boot App does not ignore test classpath ([#264](https://github.com/spring-projects/spring-ide/issues/264))

## 2018-12-20 (4.1.0 RELEASE)

* _(Spring Boot)_ first initial version of content-assist for Spring Data repository definitions
* _(Spring Boot)_ live hover links to types now work for projects using JDK 9 and beyond, too
* _(Spring Boot)_ fixed an issue with stopped apps on CF causing boot language server to get stuck when connected to JMX via SSH tunnel
* _(CF Manifest)_ fixed Cloud Foundry Manifest buildpack deprecated in vs code extension ([#161](https://github.com/spring-projects/spring-tools/issues/161))
* _(Eclipse)_ fixed Eclipse's Javadoc live hover is unavailable without a dependency on spring-boot-actuator ([#148](https://github.com/spring-projects/spring-tools/issues/148))
* _(Eclipse)_ updated to Eclipse 2018-12 release (including language support for JDK11)
* _(Eclipse)_ improved JDK compatibility version checks (when Maven build issues being detected)
* _(Eclipse)_ boot dashboard shows live request mappings and live beans for reactive web boot apps, too
* _(Eclipse)_ fixed Shortcut key comment not following cursor ([#159](https://github.com/spring-projects/spring-tools/issues/159))
* _(Eclipse)_ fixed MissingConfigurationProcessorRule produces a false positive when developing Spring Boot ([#329](https://github.com/spring-projects/spring-ide/issues/329))

## 2018-11-30 (4.0.2 RELEASE)

* _(Spring Boot)_ Make CTRL-CLICK navigation from `application.properties` to Java work
* _(Spring Boot)_ Make CTRL-CLICK navigation from `application.yml` to Java work
* _(Spring Boot)_ Made content-assist for values in lists more consistent across `.yml` and `.properties` editors.
* _(Spring Boot)_ Bugfix: Adding eureka client starter to classpath breaks requestmapping live hovers.
* _(Spring Boot)_ More precise autowiring live hovers for `@Bean` method parameters.
* _(Spring Boot)_ `server.servlet.context-path` now supported for Request Mapping live hover links.
* _(Spring Boot)_ Improved 'Goto Symbol' support for functional style WebFlux requestmappings. 
* _(Spring Boot)_ Improved 'Live Hover' support for functional style WebFlux requestmappings. 
* _(Spring Boot)_ Bugfix: Insertion of mapping templates now takes into account leading `@` in editor.
* _(Spring Boot)_ Added support for Spring Boot [log groups](https://docs.spring.io/spring-boot/docs/2.1.0.M4/reference/htmlsingle/#boot-features-custom-log-groups) in properties and yaml editor.
* _(Spring Boot)_ (Concourse) Bugfix: Quickfix not working (anymore?) in LSP editors.
* _(Spring Boot)_ After adding Spring Boot configuration processor editor automatically becomes aware of new properties metadata.
* _(Eclipse)_ Boot launch config editor 'override properties' now uses full-featured embedded properties editor. It provides content-assist and validation of property names and types.
* _(Eclipse)_ Convert properties to yaml action now available from editor context menu.
* _(Eclipse)_ Bugfix: Toggle comment CTRL+/ not working in generic .properties editor
* _(General)_ Various bugfixes for bugs causing language servers to hang and become unresponsive.

## 2018-10-31 (4.0.1 RELEASE)

* _(Spring Boot)_ fixed NPE from SpringIndexer ([#105](https://github.com/spring-projects/spring-tools/issues/105))
* _(Spring Boot)_ filed: Spring Boot configuration property auto-completion does not offer properties on super classes ([#116](https://github.com/spring-projects/spring-tools/issues/116))
* _(Spring Boot)_ fixed: Lots of NPE noise in language server ([#90](https://github.com/spring-projects/spring-tools/issues/90))
* _(Spring Boot)_ fixed: Live Boot Hint Decorators not working when app ObjectMapper configured with NON_DEFAULT inclusion  ([#80](https://github.com/spring-projects/spring-tools/issues/80))
* _(Spring Boot)_ fixed: property support now understand nested project structure
* _(Eclipse)_ added support for Buildship 3.0
* _(Eclipse)_ distribution includes server adapters for Apache Tomcat again
* _(Concourse)_ added support for new attributes for S3 resource

## 2018-09-25 (4.0.0 RELEASE)

* _(Spring Boot)_ `Cmd-6` in Eclipse shows `Go To Symbols in Workspace` first, second `Cmd-6` switches to `Go To Symbols in File`
* _(Spring Boot)_ various bug fixes
* _(Eclipse)_ allow Spring Tools for Eclipse to run on JDK11
* _(Eclipse)_ action added to convert application property files to YAML format
* _(Eclipse)_ preference pages consolidated

## 2018-08-30 (M15)

* _(Spring Boot)_ improved the overall content of bean wiring live hovers
* _(Spring Boot)_ live hover information for bean wirings now show up more precisely on autowired fields and constructors as well as at `@Bean` definitions, including more complete information about the wirings
* _(Spring Boot)_ improved performance of live hovers for remote boot apps
* _(Spring Boot)_ added experimental option to show code lenses for live hover information, including bean wiring and request mapping URLs (use the preferences to switch that on)
* _(Spring Boot)_ added detailed information to the boot dashboard property view about JMX tunnels over SSH to boot apps running on CloudFoundry
* _(Spring Boot)_ added action to enable/disable JMX tunneling through SSH for already deployed and running apps
* _(Spring Boot)_ improved performance and reduced footprint of live hover update mechanism
* _(Spring Boot)_ bugfix: fixed missing line break in live hover for request mappings
* _(Spring Boot)_ bugfix: resource links in live hovers for remote boot apps now working
* _(Spring Boot)_ bugfix: make the overall classpath detection mechanism more reliable in case of project deletions ([#69](https://github.com/spring-projects/spring-tools/issues/69))
* _(Eclipse)_ updated versions of the Spring Boot CLI and Spring Cloud CLI that is being used for local cloud services in the boot dashboard
* _(Eclipse)_ added preference to manually define JMX connections for remote apps (as a fallback)
* _(Eclipse)_ fixed tabs setting in YAML editors, now use spaces for tabs automatically
* _(Eclipse)_ fixed a NPE when trying to apply quick fixes in property editors
* _(VSCode)_ updated extension pack definition to use new extension dependency declarations ([#68](https://github.com/spring-projects/spring-tools/issues/68))
* _(VSCode)_ fixed warning about missing scheme in document selector


## 2018-08-09 (M14)

* _(Spring Boot)_ added support for showing live hovers for Spring Boot apps running remotely (on Cloud Foundry)
* _(Spring Boot)_ improved and simplified content for live hovers showing bean wiring information
* _(Spring Boot)_ improved look of live hover highlights
* (_Spring Boot)_ improved error handling when source code parsing goes wrong
* (_Spring Boot)_ added specific bean wiring live hovers for `@Autowired` fields and constructors
* (_Spring Boot)_ user-defined values in property files showing up as suggestions for `@Value` completions
* (_Spring Boot)_ bean symbols now directly contain additional annotations (like `@Conditional...` or `@Profile`)
* (_Spring Boot)_ added option to match running process directly to specific project in the workspace (for live hovers) via system property (set `-Dspring.boot.project.name=<project-name-in-workspace>` to show live hovers of that running process exclusively on the project with that name).
* (_Spring Boot)_ fixed bug that prevented property editing support to work on Windows ([#59](https://github.com/spring-projects/spring-tools/issues/59))
* _(Concourse)_ added support for `tags` property in `resources` ([#66](https://github.com/spring-projects/spring-tools/issues/66))
* _(Eclipse)_ removed old property editors

## 2018-07-23 (M13)

* _(Spring Boot)_ early prototype for detecting changed bean definitions in live-running (and restarted) boot applications
* _(Spring Boot)_ @Inject annotation now supported for live hovers
* _(Spring Boot)_ added option to match live running apps and workspace projects manually
* _(Spring Boot)_ improved JMX connector reuse (internal optimization)
* _(Concourse)_ Added support for missing attributes to `GitGetParams`, `GitPutParams`, `Job` and `Step` schemas ([#64](https://github.com/spring-projects/spring-tools/issues/64)), ([#65](https://github.com/spring-projects/spring-tools/issues/65))
* _(Concourse)_ fixed: Concourse VSCode Extension: Does not recognize GCS buckets in semver resource ([#60](https://github.com/spring-projects/spring-tools/issues/60))
* _(Eclipse)_ distribution updated to final Eclipse Photon release
* _(Eclipse)_ added action to close language server log console
* _(Eclipse)_ single non-signed bundle is now signed as well
* _(Eclipse)_ New Spring Starter wizard and Edit Spring Starters wizard both now display information for disabled starter modules (explains why they are disabled)
* _(Eclipse)_ fixed: Edit Starters doesn't properly handle removal of all dependencies ([#52](https://github.com/spring-projects/spring-tools/issues/52))
* _(Eclipse)_ fixed: Edit Starters doesn't handle cross selections well ([#52](https://github.com/spring-projects/spring-tools/issues/52))
* _(Eclipse)_ fixed: old language server starts up again even if not directly used
* _(Atom)_ fixed: Function.extractParams is deprecated ([#61](https://github.com/spring-projects/spring-tools/issues/61))
* _(Atom)_ fallback project resolution works now when running on JDK9 and beyond

## 2018-06-14 (M12)

* _(Spring Boot)_ live hovers now updated in all open editors, not just the active one
* _(Spring Boot)_ more detailed context shown in hover documentation when editing property files ([#265](https://github.com/spring-projects/spring-ide/issues/265))
* _(Spring Boot)_ performance improvement: project symbols now show up a lot faster for the open editors/projects (in a multi-root folder workspace)
* _(Spring Boot)_ bugfix: JDK9 and JDK10 projects supported now even if main editor and/or language server runs on JDK8
* _(Spring Boot)_ bugfix: various NPEs in Spring indexer fixed
* _(Spring Boot)_ bugfix: webflux route document highlights message show up for property files
* _(Concourse)_ add support for new attributes of DockerImageSource (aws_session_token, max_concurrent_downloads, max_concurrent_uploads) and DockerImagePutParams (additional_tags, cache_from, load_bases, target_name) ([#56](https://github.com/spring-projects/spring-tools/issues/56))
* _(Concourse)_ bugfix: quick fixes work again
* _(Eclipse)_ default editors for Boot properties (application.properties and application.yml files) now based on the generic editor and the language server support - the old editors are still around, but will be removed in future versions of Spring Tools
* _(Eclipse)_ bugfix: filter in wizard to import Spring guides works again
* _(Eclipse)_ bugfix: fixed change event with bad version exception

## 2018-05-14 (M11)

* _(Spring Boot)_ major performance improvements and footprint reductions (due to a groundbreaking change to how projects are being resolved, this is now delegated to the surrounding Java tooling)
* _(Spring Boot)_ support for JDK10 added
* _(Spring Boot)_ bugfix - custom JMX domains now supported for live hovers ([#44](https://github.com/spring-projects/spring-tools/issues/44))
* _(Spring Boot)_ bugfix - live hovers now show up for all open editors (not limited to the one with focus anymore)
* _(Eclipse)_ Spring Tools builds on Eclipse are now based on the latest Eclipse Photon (4.8) milestone builds only, there are no 4.7-compatible builds available anymore
* _(Eclipse)_ code lenses for webflux handler methods for mapped route visualization work now in Eclipse
* _(Eclipse)_ keybindings added to Sprig Boot Dashboard
* _(Eclipse)_ property editors now show line/column numbers in status bar
* _(Eclipse)_ bugfix - debugging apps on Cloud Foundry via Boot Dashboard works again 
* _(all)_ JVM used to run the language servers can now be specified via custom settings ([#51](https://github.com/spring-projects/spring-tools/issues/51))

## 2018-03-15 (M10)

* _(Spring Boot)_ support added for request-mapping-like symbols for webflux router definitions
* _(Spring Boot)_ code lenses for webflux handler methods implemented that visualize the mapped route (VSCode only at the moment)
* _(Spring Boot)_ document highlight support added for webflux router definitions that highlight parts of the routes that belong together
* _(Spring Boot)_ request mapping symbols now include accept and content type defintions
* _(Spring Boot)_ support for direct navigation from live injection reports to source code added for Eclipse
* _(Spring Boot)_ abstract @Bean-annotated methods are now ignored when creating symbols for bean definitions
* _(Spring Boot)_ URLs from hovers (like request mapping URLs from running boot apps) now open in an internal browser that has a navigation and an address bar
* _(Spring Boot)_ bugfix for NPE that happened occasionally when creating a new Java file
* _(Concourse)_ added support for symbols for groups
* _(Concourse)_ updated URLs in documentation to point to new Concourse domain
* _(Atom integration)_ improved JDK/JRE identification mechanism
* _(all)_ language server processes now show up with their real name when using `jps` instead of just `JarLauncher`

## 2018-02-23 (M9)

__Attention:__ We merged the two different extensions for Spring Boot (for Java code and for properties) into a single extension for the various platforms (Eclipse, VSCode, Atom). This might require that you manually uninstall the old extensions and install the new ones. Automatic updates don't work here. For the Eclipse case, you might want to start with a fresh Spring Tools M9 distribution and go from there to avoid manual uninstall/install steps.

* _(Spring Boot)_ support added for Spring Data repositories, they show up as bean symbols now
* _(Spring Boot)_ fixed a bug that caused an exception when using content-assist for a non-Spring-Boot java project
* _(Spring Boot, VSCode)_ support for navigation added to live injection reports, they allow you to directly navigate to the source code of the bean type and the resource where the bean got defined. Limitation: this works for VSCode only at the moment, support for Eclipse and Atom still in progress
* _(Spring Boot, Eclipse integration)_ fixed a bug that caused content-assist to be turned off in the java editor
* _(Concourse)_ Concourse CI Pipeline Editor reports errors on valid `pipeline.yml` fixed (([#41](https://github.com/spring-projects/spring-tools/issues/41)))
* _(Eclipse integration)_ log output from language server processes are now streamed to the Console view, this can be disabled via the `Language Servers Spring Tools` preference page
* _(Eclipse integration)_ individual language servers can now be easily enabled/disabled (via the `Language Servers` preference page)
* _(Eclipse integration)_ bug fix to avoid multiple language server processes being started
* _(Eclipse integration)_ bug fix to not block the Java editor from opening while starting up the language server process
* _(Eclipse integration)_ bug fix to prevent exception in the IDE when initial project got deleted
* improved the way the JDK to run the language server is found together with an improved error message if no JDK can be found

## 2018-01-30 (M8)

* _(Spring Boot Java)_ function declarations are now being parsed into symbols for functions that directly inherit from `java.util.Function` ([#18](https://github.com/spring-projects/spring-tools/issues/18))
* _(Spring Boot Java)_ updated live hover mechanics to work with latest Spring Boot 2.0 snapshot versions 
* _(Spring Boot Java)_ improved the way the JDK (to run the language server) is found
* _(Spring Boot Java)_ improved warning message about missing tools.jar
* _(Spring Boot Java)_ live hovers now show up on class flies that are displayed as source
* _(Spring Boot Java)_ fixed a problem with outdated symbols showing up after file deletion/rename
* _(Spring Boot Java)_ fixed a deadlock issue
* _(Spring Boot Java)_ reduced number of threads used behind the scenes
* _(Spring Boot Java)_ reduced number of CPU cycles used by live hover mechanism
* _(Spring Boot Java, Spring Boot Properties)_ reduced memory footprint
* _(Spring Boot Properties)_ fixed an issue with wrong indentation after inserting property node
* _(Eclipse Integration)_ updated distribution to be based on early milestones of Eclipse Photon
* _(Eclipse Integration)_ improved goto symbol in file/workspace dialog
* _(Eclipse Integration)_ validation and quickfix support for ConfigurationProperties from STS3 added to Spring Tools
* _(Eclipse Integration)_ fixed an issue with the Spring Starter wizard on Eclipse Photon
* _(Concourse)_ added support for cache attribute in tasks
* _(Concourse)_ added missing version attribute in image_resource

## 2017-12-15 (M7)

* _(all)_ issues solved when running on Windows ([#25](https://github.com/spring-projects/spring-tools/issues/25), [#26](https://github.com/spring-projects/spring-tools/issues/26), [#29](https://github.com/spring-projects/spring-tools/issues/29))
* _(Spring Boot Java)_ live hover information now works for inner classes
* _(Spring Boot Properties)_ boot property editing now activated for bootstrap*.yml files in VSCode automatically
* _(Concourse)_ getstep.version property in concourse pipeline now accepts a Map<String,String> ([#24](https://github.com/spring-projects/spring-tools/issues/24)) as well as special values 'every' and 'latest' ([#28](https://github.com/spring-projects/spring-tools/issues/28)). 

## 2017-12-04

* initial public beta launch