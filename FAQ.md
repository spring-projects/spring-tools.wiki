## Upgrading to Spring Tools 5

### Can I update my existing Eclipse-based installation to Spring Tools 5?
No. We don’t support upgrading Eclipse-based installations when jumping from Spring Tools 4 to Spring Tools 5. We recommend that you start with a fresh installation of the Spring Tools 5 for Eclipse distribution from https://spring.io/tools or with a fresh Eclipse installation (2025-12 or newer) and install Spring Tools via the Eclipse marketplace.

### Do I need to uninstall and re-install the Spring Tools for VSCode in order to get the new version?
No. The Spring Tools for VSCode, Theia, and Cursor, will automatically be updated to the new version (2.0 for those extensions).

### Can I re-use my existing Eclipse-based workspaces with Spring Tools 5 for Eclipse?
Yes. You can continue to use the same workspace with your new installation of Spring Tools 5. There is no need to create new workspaces or re-import projects. However, be aware that the default configuration for annotation-based null checks using JSpecify might require some manual configuration.

### Is Spring Tools 5 compatible with older versions of Eclipse prior to 2025-12?
No. Spring Tools 5 for Eclipse requires Eclipse 2025-12 or newer, and we don’t provide versions, packages, or updates sites for older Eclipse versions.

### The default configuration for JSpecify doesn’t show up in my installation. What is going wrong here?
Most likely nothing is really going wrong here. The default configuration for the JSpecify annotations for the annotation-based null analysis happens at the product level of the Spring Tools for Eclipse distribution package. So if you install the Spring Tools into an existing Eclipse installation yourself, the default configuration for those annotations will not appear. But you can manually add those annotations.

### Importing my Gradle projects into Spring Tools doesn’t work anymore. What is causing this?
The Spring Tools 5 for Eclipse distribution ships with and runs on top of the JDK 25. This means that the Gradle integration (the piece that is responsible for importing your Gradle projects into Eclipse) will use this JDK 25 by default to import Gradle projects. This causes failures when the project uses a Gradle version that is not yet compatible with JDK 25. There are two options to solve this: (1) update your projects to use Gradle 9.1.0 or beyond, or (2) configure the corresponding JDK in the Gradle import wizard when importing the project.

### Will there still be updates for Spring Tools 4.x?
Since Spring Tools version 5 is the direct successor, we will not ship updates for the Spring Tools 4.x anymore. Please update to the latest Spring Tools 5 release.

## General

### Are the Spring Tools ready for the latest Spring Boot and Spring Framework versions?
Yes. The Spring Tools support the latest Spring Boot and Spring Framework versions, including Spring Boot 4 and Spring Framework 7.

### Do the Spring Tools include Java language support?
The Eclipse distribution includes the standard Eclipse Java tooling. For Visual Studio Code, Cursor and Theia you need a Java tooling extension. Spring Tools works with the Red Hat Java tooling (part of the Java Extension Pack, together with launching, testing and debugging) as well as with the IntelliJ Java and Kotlin tooling for VS Code. See [Installation](Installation). The [Spring Boot Extension Pack](Installation) installs the Spring tooling together with Spring Initializr and the Boot Dashboard.

### Do the Spring Tools support older Java versions in my projects?
Yes. The language servers need Java 21 or newer to run, but this is independent of the Java version used to build and run your own projects. Use `spring-boot.ls.java.home` (VS Code) to control which JVM launches the language server.

### Do the Spring Tools support Lombok?
Yes, see [Known Limitations](Known-Limitations-&-Issues#lombok).

### Can I install and use Spring Tools in IntelliJ IDEA?
No. A prototype showed that the language server support for IntelliJ is not mature enough yet. IntelliJ IDEA Ultimate provides its own Spring support.

### Which other IDEs and editors are supported?
Spring Tools is available for Visual Studio Code, Cursor, Antigravity, Theia and Eclipse, and for AI agents through the [agent plugin](AI-Agent-Support).

### Why do the Spring Tools start additional background processes?
The Spring Tools run as language servers in their own JVM processes (visible via `jps`). They are started when the editor detects a situation where the extension is useful, usually one process per workspace window and language server type. See [Language Server Configuration](Custom-VM-Args) to configure memory and JDK.

### Path too long while expanding the Eclipse distribution zip on Windows?
Use 7zip to unzip the archive, or enable long paths in Windows (set `LongPathsEnabled` to `1` under `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem` and restart).
