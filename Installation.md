This guides you through the various installation steps for the STS4 components on the different supported platforms (Eclipse, Visual Studio Code and Atom). All the variants require at least a JDK8, JDK9, JDK10, or JDK11 to be installed on your system as a prerequisite.

## Spring Tool Suite 4 (the Eclipse-based distribution)

Download the full featured Spring Tool Suite 4 distribution that has everything pre-installed:

* [STS 4.4.1.RELEASE for Windows 64bit (regular ZIP package)](https://download.springsource.com/release/STS4/4.4.1.RELEASE/dist/e4.13/spring-tool-suite-4-4.4.1.RELEASE-e4.13.0-win32.win32.x86_64.zip)
* [STS 4.4.1.RELEASE for Windows 64bit (self-extracting JAR)](https://download.springsource.com/release/STS4/4.4.1.RELEASE/dist/e4.13/spring-tool-suite-4-4.4.1.RELEASE-e4.13.0-win32.win32.x86_64.self-extracting.jar)
* [STS 4.4.1.RELEASE for macOS 64bit](https://download.springsource.com/release/STS4/4.4.1.RELEASE/dist/e4.13/spring-tool-suite-4-4.4.1.RELEASE-e4.13.0-macosx.cocoa.x86_64.dmg)
* [STS 4.4.1.RELEASE for Linux/GTK 64bit](https://download.springsource.com/release/STS4/4.4.1.RELEASE/dist/e4.13/spring-tool-suite-4-4.4.1.RELEASE-e4.13.0-linux.gtk.x86_64.tar.gz)

**Note:** Expand STS4 zip on Windows with 7-Zip to avoid [Path too long issue](FAQ#path-too-long-while-expanding-sts4-zip-on-windows) or use the new self-extracting JAR version for Windows. If extracts itself after double-clicking on the JAR file. Another options is edit Windows registry to accept long paths.

Alternatively, you can install Spring Tools 4 for Eclipse components into an existing Eclipse install. You need the latest Eclipse 2019-09 release as a prerequisite in this case (download Eclipse 2019-09 from here: https://www.eclipse.org/downloads/packages).

* Choose `Install New Software` in Eclipse and use this p2 repository URL:
  * Eclipse 4.14: https://download.springsource.com/release/TOOLS/sts4/update/e4.14/
  * Eclipse 4.13: https://download.springsource.com/release/TOOLS/sts4/update/e4.13/
  * Eclipse 4.12: https://download.springsource.com/release/TOOLS/sts4/update/e4.12/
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

## Theia
Theia IDE is not a "box" product that can be just downloaded. It is usually deployed either in a Cloud and served over the web or locally on the desktop as Electron application. For more information about Theia see https://www.theia-ide.org/

If Theia IDE is deployed and running somewhere then STS extensions can be installed into Theia with the [Extension Manager](https://www.youtube.com/watch?time_continue=37&v=1SwQbOL4gdQ). Search and install the following extensions:
- `@pivotal-tools/theia-spring-boot`
- `@pivotal-tools/theia-cf-manifest-yaml`
- `@pivotal-tools/theia-concourse`
- `@pivotal-tools/theia-bosh`

Otherwise Theia IDE can be deployed with STS extensions from scratch (as a browser application):
- Ensure **NPM** and **YARN** are installed on your machine.
- Create a folder and name it `Theia-IDE` for example.
- Create a `Theia-IDE/package.json` file with the following contents:
```
{
  "private": true,
  "name": "browser-app",
  "version": "0.0.0",
  "dependencies": {
    "@pivotal-tools/theia-spring-boot": "latest",
    "@theia/core": "latest",
    "@theia/editor": "latest",
    "@theia/file-search": "latest",
    "@theia/filesystem": "latest",
    "@theia/git": "latest",
    "@theia/java": "latest",
    "@theia/languages": "latest",
    "@theia/markers": "latest",
    "@theia/messages": "latest",
    "@theia/monaco": "latest",
    "@theia/navigator": "latest",
    "@theia/outline-view": "latest",
    "@theia/preferences": "latest",
    "@theia/process": "latest",
    "@theia/search-in-workspace": "latest",
    "@theia/terminal": "latest",
    "@theia/textmate-grammars": "latest",
    "@theia/workspace": "latest"
  },
  "devDependencies": {
    "@theia/cli": "latest"
  },
  "scripts": {
    "prepare": "theia build",
    "start": "theia start",
    "watch": "theia build --watch"
  },
  "theia": {
    "target": "browser"
  }
}
```
Feel free to substitute `"@pivotal-tools/theia-spring-boot": "latest"` with any other STS extension or simply add other extensions if you'd like to have more than one.
- Step into the `Theia-IDE` folder and run the terminal command `yarn`
- Run `yarn start` in the terminal (should prompt you to navigate to https://localhost:3000)
- Navigate to `https://localhost:3000` - Theia IDE UI should be served there

#### Another option is deploy Theia as a Desktop application based on Electron
- Ensure **NPM** and **YARN** are installed on your machine.
- Create a folder and name it `Theia-Desktop` for example.
- Create a `Theia-Desktop/package.json` file with the following contents:
```
{
  "private": true,
  "name": "electron-app",
  "version": "0.0.0",
  "dependencies": {
    "@pivotal-tools/theia-spring-boot": "latest",
    "@theia/core": "latest",
    "@theia/editor": "latest",
    "@theia/file-search": "latest",
    "@theia/filesystem": "latest",
    "@theia/git": "latest",
    "@theia/java": "latest",
    "@theia/languages": "latest",
    "@theia/markers": "latest",
    "@theia/messages": "latest",
    "@theia/monaco": "latest",
    "@theia/navigator": "latest",
    "@theia/outline-view": "latest",
    "@theia/preferences": "latest",
    "@theia/process": "latest",
    "@theia/search-in-workspace": "latest",
    "@theia/terminal": "latest",
    "@theia/textmate-grammars": "latest",
    "@theia/workspace": "latest",

    "@theia/electron": "latest"
  },
  "devDependencies": {
    "@theia/cli": "latest"
  },
  "scripts": {
    "prepare": "theia build",
    "start": "theia start",
    "watch": "theia build --watch"
  },
  "theia": {
    "target": "electron"
  }
}
```
Feel free to substitute `"@pivotal-tools/theia-spring-boot": "latest"` with any other STS extension or simply add other extensions if you'd like to have more than one.
- Step into the `Theia-Desktop` folder and run the terminal command `yarn`
- Run `yarn start` in the terminal (should open Electron app with Theia IDE UI)

**Note: Fails to launch with "symbol not found" or some other weird exceptions? Execute `theia rebuild:electron` in the terminal**

## Atom _(deprecated since Spring Tools 4.3.0 release)_

Download and Install latest Atom (any version >= 1.22)
* [Atom](https://atom.io)

Atom packages can be installed through `Atom -> Preferences` - on `Settings` window, select `Install`. Atom packages may prompt you to install missing prerequisite Atom packages (i.e. `ide-ui` and/or `ide-java`). It's recommended that you choose to install them.

Install the following from the Spring Team ([spring-projects](https://atom.io/users/spring-projects)):
- [spring-boot](https://atom.io/packages/spring-boot)
- [bosh-yaml](https://atom.io/packages/bosh-yaml)
- [concourse-pipeline-yaml](https://atom.io/packages/concourse-pipeline-yaml)
- [cf-manifest-yaml](https://atom.io/packages/cf-manifest-yaml)