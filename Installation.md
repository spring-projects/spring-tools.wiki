## Spring Tools for Visual Studio Code

Install from the Visual Studio Marketplace (from inside of the extension tab in Visual Studio Code):

* [Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
* [Spring Boot Extension Pack](https://marketplace.visualstudio.com/items?itemName=vmware.vscode-boot-dev-pack)

The Spring Tools need a Java tooling extension and work with either of these:

* [Language Support for Java by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.java) (included in the Java Extension Pack)
* [Java and Kotlin by IntelliJ IDEA](https://marketplace.visualstudio.com/items?itemName=JetBrains.intellij-server)

If none is installed, you are prompted to install one when the Spring Tools are activated.

## Spring Tools for Cursor, Antigravity, and Theia

Install from the Open VSX marketplace (from inside of the extension tab in Cursor, Antigravity, or Theia):

* [Java Extension Pack](https://open-vsx.org/extension/redhat/java)
* [Spring Boot Extension Pack](https://open-vsx.org/extension/VMware/vscode-boot-dev-pack)

## Spring Tools for AI agents

Install the Spring Tools agent plugin for Claude Code (also available for GitHub Copilot CLI, Codex and OpenCode), see [AI Agent Support](AI-Agent-Support).

## Spring Tools for Eclipse

### Spring Tools for Eclipse - as ready-to-use distribution package

* [Spring Tools Main Page](https://spring.io/tools)

### Spring Tools for Eclipse - installation as an add-on into an existing Eclipse (via the Marketplace)

You can install Spring Tools into your existing Eclipse installation using the Eclipse Marketplace. Search for "Spring Tools" and install:

[[/images/marketplace-spring-tools.png|Spring Tools on the Eclipse Marketplace]]

### Spring Tools for Eclipse - installation as an add-on into an existing Eclipse (manually via `Install New Software` in Eclipse)

Go to `Help -> Install New Software` and paste this repository URL into the dialog:

* https://cdn.spring.io/spring-tools/release/update/latest/

Select the main features you wish to install and proceed. The standard set of features is this:

[[/images/p2-repo-install.png|Manually installing Spring Tools into Eclipse]]

For the reference, the feature IDs are:

* `org.springframework.boot.ide.main.feature`
* `org.springframework.tooling.boot.ls.feature`
* `org.springframework.ide.eclipse.boot.dash.feature`
* `org.springframework.ide.eclipse.xml.namespaces.feature`

In addition, there are specific p2 repositories for specific versions of Eclipse, in case you don't use the latest Eclipse release:

  * Eclipse 4.41: https://cdn.spring.io/spring-tools/release/update/e4.41/

These p2 repository URLs always point at the latest Spring Tools release for the related Eclipse version.

## Snapshot builds

We provide up-to-date snapshot builds of the Spring Tools for Visual Studio Code, Cursor, and Theia via corresponding marketplaces.
Selecting the installed extension in your environment reveals a button "switch to pre-release", which then downloads and installs the
latest snapshot build.

You can also download the latest builds for Visual Studio Code, Cursor, and Theia as `.vsix` file and install it manually into your
environment. The VSIX files are available from:

https://cdn.spring.io/spring-tools/snapshot/nightly-distributions.html

There, you can also find the latest snapshot builds as full distribution builds for the various Eclipse base versions as well as p2 update site URLs for those snapshot builds.

## Configuring the internal JDK

The Spring Tools contain an isolated component that runs in a separate process and provides most of the services that the Spring Tools add to their environment. This separate process is a so-called "language server", it uses the Language Server Protocol to communicate with the surrounding editors and IDEs.

This language server itself is written in Java and requires Java 21 or newer to run. In most cases, the JRE to run this separate process will be the same JRE that is used to either run the IDE (for the Eclipse case) or the JRE that is used by the Java tooling extension (in the VS Code case).

In case the tooling can't identify those JREs, it looks in these places and uses the first `java` executable found to run this process:

- the location configured via the `spring-boot.ls.java.home` setting
- the location in `JAVA_HOME` environment variable
- a `java` executable in the `PATH`

It is possible to use the Spring Boot and Java tooling with projects that require older JRE to compile and run since the JRE used for this purpose is independent of the JRE used to launch the language server itself. If the tooling can't identify the correct JRE automatically, set `spring-boot.ls.java.home` in the VS Code user or workspace settings.
