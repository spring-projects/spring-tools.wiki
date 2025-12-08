## FAQ (Spring Tools 5 GA)

### Can I update my existing Eclipse-based installation to Spring Tools 5?
No. We don’t support upgrading Eclipse-based installations when jumping from Spring Tools 4 to Spring Tools 5. We recommend that you start with a fresh installation of the Spring Tools 5 for Eclipse distribution from https://spring.io/tools or with a fresh Eclipse 2025-12 installation and install Spring Tools via the Eclipse marketplace.

### Do I need to uninstall and re-install the Spring Tools for VSCode in order to get the new version?
No. The Spring Tools for VSCode, Theia, and Cursor, will automatically be updated to the new version (2.0 for those extensions).

### Can I re-use my existing Eclipse-based workspaces with Spring Tools 5 for Eclipse?
Yes. You can continue to use the same workspace with your new installation of Spring Tools 5. There is no need to create new workspaces or re-import projects. However, be aware that the default configuration for annotation-based null checks using JSpecify might require some manual configuration.

### Is Spring Tools 5 compatible with older versions of Eclipse prior to 2025-12?
No. Spring Tools 5 for Eclipse runs on top of Eclipse 2025-12 and we don’t provide versions, packages, or updates sites for older Eclipse versions.

### The default configuration for JSpecify doesn’t show up in my installation. What is going wrong here?
Most likely nothing is really going wrong here. The default configuration for the JSpecify annotations for the annotation-based null analysis happens at the product level of the Spring Tools for Eclipse distribution package. So if you install the Spring Tools into an existing Eclipse installation yourself, the default configuration for those annotations will not appear. But you can manually add those annotations.

### Importing my Gradle projects into Spring Tools doesn’t work anymore. What is causing this?
The Spring Tools 5 for Eclipse distribution ships with and runs on top of the JDK 25. This means that the Gradle integration (the piece that is responsible for importing your Gradle projects into Eclipse) will use this JDK 25 by default to import Gradle projects. This causes failures when the project uses a Gradle version that is not yet compatible with JDK 25. There are two options to solve this: (1) update your projects to use Gradle 9.1.0 or beyond, or (2) configure the corresponding JDK in the Gradle import wizard when importing the project.

### Will there still be updates for Spring Tools 4.x?
Since Spring Tools version 5 is the direct successor, we will not ship updates for the Spring Tools 4.x anymore. Please update to the latest Spring Tools 5 release.


## FAQ (prior to Spring Tools 5)

### What will happen to the old STS 3.9.x tooling?
_[Updated]_ We will continue to ship updates for STS 3.9.x as a full distribution until mid of 2020 and will update the distribution to the upcoming Eclipse releases (2020-03 and 2020-06). In case you still need important parts of the old tooling in Eclipse that haven’t been supported in Spring Tools for Eclipse, you will be able to install those parts as add-on features into the Spring Tools Eclipse distribution and those parts will continue to receive maintenance updates until mid of 2020. After mid of 2020, the old STS 3.9.x tooling will receive no maintenance updates anymore.

### Are the Spring Tools ready for the latest Spring Boot and Spring Framework versions?
Yes, the Spring Tools are ready for usage with the latest Spring Boot versions as well as the latest Spring Framework versions.

### Do the Spring Tools include Java language support?
The ready-to-use Spring Tools distribution on top of Eclipse includes the standard Java language tooling of Eclipse out-of-the-box. For Visual Studio Code, you should install the Java Extension Pack, which is a combination of the regular Java language tooling (provided from RedHat and Eclipse) and the launching, testing, and debugging support for Java for Visual Studio Code (from Microsoft). For Theia, you can use the same Java extensions as you would install into Visual Studio Code.

### Do the Spring Tools support JDK8?
Yes. While you need to use a JDK 11+ to run the Spring Tools language servers this is independent of the Java version used to run and build the code in your own projects. Use the vscode settings of the form `${language-server-name}.ls.java.home` to control what JVM is used to launch our language servers and refer to [VSCode-Java extension documentation](https://code.visualstudio.com/docs/java/java-tutorial#_supported-java-versions) to control the JRE configurations used for building and launching code from your own projects.  

### Do the Spring Tools support Lombok?
Yes, you can use Lombok in your projects when using the Spring Tools in the various environments.

### Can I install and use Spring Tools in IntelliJ IDEA?
No. We implemented a prototype to integrate the Spring Tools with IntelliJ IDEA, but the third-party support for the language server protocol for IntelliJ isn’t mature, stable, and feature-rich enough to implement a meaningful version of the Spring Tools for IntelliJ yet. However, there is awesome support for Spring available out-of-the-box in the IntelliJ Ultimate Edition that you can use instead if you prefer IntelliJ.

### Which other IDEs and editors will be supported in the future?
We don’t have exact plans yet, but we constantly monitoring the language server community for new and emerging clients and environments that might be good candidates for the Spring Tools 4.

### Why does STS start additional background processes?
The Spring Tools run as extensions for VSCode, Theia, and Eclipse as so called "language-servers" in their own processes. Those processes are created as soon as the client (the editor or IDE) detects a situation where the extension can be useful and kicks-off that additional process. This has a number of benefits (a crashing extension can't crash the editor or the IDE).

The total number of processes that are being created depends on the client. VSCode usually starts just one language server process per workspace window for each language server type. The Eclipse integration behaves in a similar way. The processes can be found via `jps`, since they are all JVM processes. The name of the process will be something like '${server-type}-language-server-${version}.jar'.

### I can't find a server adapter for Apache Tomcat anymore. What happened?
If you install a fresh and ready-to-use STS 4.0.1 distribution, the Apache Tomcat server adapters are included by default again. If you have an older version of Spring Tools installed, it doesn't contain those adapters out of the box, since we tried to reduce the overall size of the distribution for various reasons (reduced startup time, reduced size, etc.). If you want to get the Apache Tomcat server adaptors back, you can install the `JST Server Adaptor` features from the main Eclipse 2018-09 p2 repository via Install `New Software`, select the main Eclipse update site (the right one depends on the base Eclipse version that you have, but it will show up in the drop-down list for you, either the Eclipse Photon one or the Eclipse 2018-09 one), scroll down the list, expand the `Web` category, and select the `JST Server Adaptor` features.

### Where is my nice editor for JSP files gone?
As with the Apache Tomcat server adapters, we don't include everything by default in the distribution anymore, especially those pieces that we think the majority of our users don't need. But our assumptions might be wrong from time to time, so please continue to let us know what else you are missing. The JSP editing support is one of those features. But you can get it back into your Spring Tools via `Install New Software`, select the 2018-09 p2 repository, and check the `Eclipse Java Web Developer Tools`, they will bring you the JSP editing back.

### Path too long while expanding Spring Tools zip on Windows?
Here are the options to workaround *Path too long* problem on Win with Spring Tools:
1. Use 7zip to unzip the downloaded Spring Tools zip file
2. Use JRE to unzip the downloaded Spring Tools zip file:` jar xf spring-tool-suite-4-4.3.0.RELEASE-e4.12.0-win32.win32.x86_64.zip`
3. Edit Windows registry to enable long paths thus Windows standard zip archiver would work. See intructions below to edit the Windows registry:
- Type `RegEdit` in the Win 10 search and open the `RegEdit` app
- Navigate to `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem` in the tree (left pane)
- Find `LongPathsEnabled` setting in the right pane (should be set 0 by default). Set it to '1' by right-clicking and then `Modify`
![Screen Shot 2019-06-02 at 10 23 45](https://user-images.githubusercontent.com/6433390/58762717-88147300-8520-11e9-92dc-08727614fe5e.png)
(Create the setting key-value pair if it's not there)
- Restart your PC
