This guides you through the various installation steps for the STS4 components on the different supported platforms (Eclipse, Visual Studio Code and Atom). All the variants require at least a JDK8, JDK9, JDK10, or JDK11 to be installed on your system as a prerequisite.

## Spring Tool Suite 4 (the Eclipse-based distribution)

Download the full featured Spring Tool Suite 4 distribution that has everything pre-installed:

* [STS 4.1.2.RELEASE for Windows 64bit](https://download.springsource.com/release/STS4/4.1.2.RELEASE/dist/e4.10/spring-tool-suite-4-4.1.2.RELEASE-e4.10.0-win32.win32.x86_64.zip)
* [STS 4.1.2.RELEASE for macOS 64bit](https://download.springsource.com/release/STS4/4.1.2.RELEASE/dist/e4.10/spring-tool-suite-4-4.1.2.RELEASE-e4.10.0-macosx.cocoa.x86_64.dmg)
* [STS 4.1.2.RELEASE for Linux/GTK 64bit](https://download.springsource.com/release/STS4/4.1.2.RELEASE/dist/e4.10/spring-tool-suite-4-4.1.2.RELEASE-e4.10.0-linux.gtk.x86_64.tar.gz)

Alternatively, you can install Spring Tools 4 for Eclipse components into an existing Eclipse install. You need the latest Eclipse 2018-12 release as a prerequisite in this case (download Eclipse 2018-12 from here: https://www.eclipse.org/downloads/packages). There is also an easy access update available for the latest Eclipse 2019-03 milestone builds, in case you would like to install Spring Tools 4 into Eclipse 2019-03 (4.11).

* Choose `Install New Software` in Eclipse and use this p2 repository URL:
  * Eclipse 4.10: https://download.springsource.com/release/TOOLS/sts4/update/e4.10/
  * Eclipse 4.11: https://download.springsource.com/release/TOOLS/sts4/update/e4.11/
* Select the main features you wish to install and proceed.

* In addition to those p2 repositories, we also provide an additional one:
  * https://download.springsource.com/release/TOOLS/sts4/update/latest/

This will provide you the latest Spring Tools 4 together with the latest Eclipse release and can be used to always stay on top of the latest Spring Tools 4 and the latest Eclipse version. Since it combines Spring Tools 4 and Eclipse release train repos, it is not recommended for manually installing Spring Tools 4.

**If you would like to try Spring Tools 4 features inside of an existing STS 3.9.x installation, please open the
Spring Dashboard in STS 3.9.x, go to the Extension Install page, and select the Spring Tools 4 Add-On item.**

## Visual Studio Code

Download and install Visual Studio Code:

* [Visual Studio Code](https://code.visualstudio.com/)

Install from the Visual Studio Marketplace:
* [Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
* [Spring Boot Extension Pack](https://marketplace.visualstudio.com/items?itemName=Pivotal.vscode-boot-dev-pack)

More detailed instructions on installing extension from Visual Studio Marketplace can be found [here](https://code.visualstudio.com/docs/editor/extension-gallery)

## Atom

Download and Install latest Atom (any version >= 1.22)
* [Atom](https://atom.io)

Atom packages can be installed through `Atom -> Preferences` - on `Settings` window, select `Install`. Atom packages may prompt you to install missing prerequisite Atom packages (i.e. `ide-ui` and/or `ide-java`). It's recommended that you choose to install them.

Install the following from the Spring Team ([spring-projects](https://atom.io/users/spring-projects)):
- [spring-boot](https://atom.io/packages/spring-boot)
- [bosh-yaml](https://atom.io/packages/bosh-yaml)
- [concourse-pipeline-yaml](https://atom.io/packages/concourse-pipeline-yaml)
- [cf-manifest-yaml](https://atom.io/packages/cf-manifest-yaml)