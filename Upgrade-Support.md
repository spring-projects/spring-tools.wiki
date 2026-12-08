## Upgrade Support

### Patch versions

The quick fix on a "newer patch version" [version validation](Version-Validation) marker updates the Spring Boot version in your `pom.xml`. This quick fix is available for Maven projects only.

### Minor and major versions

Markers for newer minor or major versions offer a quick fix that opens the release notes of the new version. Automated minor and major upgrades inside the IDE were removed in Spring Tools 5. Use the OpenRewrite [Maven](https://docs.openrewrite.org/reference/rewrite-maven-plugin) or [Gradle](https://docs.openrewrite.org/reference/gradle-plugin-configuration) plugin on the command line with the Spring Boot migration recipes instead.

### Code modernization

Many [validations](Validations-And-Quick-Fixes) come with quick fixes that adjust code to current Spring practices, for example replacing removed APIs. These use [OpenRewrite](https://github.com/openrewrite) recipes behind the scenes.
