## Version Validation

Spring Tools compares the Spring Boot version of your project with the versions available and shows markers in your build file (`pom.xml` or `build.gradle`).

| Marker | Default severity |
|---|---|
| Newer patch version available | WARNING |
| Newer minor version available | INFO |
| Newer major version available | IGNORE |
| Version is out of OSS support | WARNING |
| Version is out of commercial support | WARNING |
| Spring Boot version incompatible with the Spring Cloud release in use | WARNING |

Markers for versions that are still supported (`SUPPORTED_OSS_VERSION`, `SUPPORTED_COMMERCIAL_VERSION`) exist as well and are ignored by default.

By default the available versions are also looked up in the repositories configured in your project build files (`use-project-build-file`), so private mirrors work.

[[/images/vscode-version-validation.png|Version validation markers in pom.xml]]

### Preferences

Each marker has its own severity in the "Versions and Support Ranges" category (`spring-boot.ls.problem.version-validation.*`). Set a marker to `IGNORE` to hide it, or the whole category to `OFF`.

### Quick fixes

Markers for newer versions offer quick fixes to open the release notes and, for patch versions in Maven projects, to update the version. See [Upgrade Support](Upgrade-Support).
