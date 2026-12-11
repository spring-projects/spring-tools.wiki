## Live Application Information

Spring Tools can connect to running Spring processes and show their runtime data inline with your source code, for example which beans were created, how they are wired, and which conditions matched.

Source code that has live data is highlighted with a light green background. Hovering over it shows the data from the running app. For some information a quick summary is also shown as a code lens (VS Code setting `boot-java.highlight-codelens.on`; in Eclipse enable it under *Preferences > Language Servers > Spring Language Servers > Spring Boot Language Server*). If several instances of the app run on your machine, the data of all of them is shown.

[[/images/vscode-live-hover.png|Live hover with the injected beans]]

### Requirements

Live data is read from [Spring Boot Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html) endpoints via JMX. Your app needs the `spring-boot-starter-actuator` dependency and JMX must be enabled with `-Dspring.jmx.enabled=true`.

- **VS Code, Cursor, Theia:** when you launch the app from the editor (Java launch or Boot Dashboard extension), the JMX arguments are added and the process is connected automatically. This can be switched off with `boot-java.live-information.automatic-connection.on`. For other launch types add `"vmArgs": "-Dspring.jmx.enabled=true"` to `launch.json`.
- **Eclipse:** Spring Boot launch configurations and the Boot Dashboard enable JMX automatically.
- **Non-Boot Spring apps (Spring 4.3+):** start them with `-Dspring.liveBeansView.mbeanDomain` (for Tomcat, set it in the server's launch configuration). Only bean definitions and wiring are shown for such apps.

### Managing live data connections

You can connect, refresh and disconnect processes explicitly. Apps launched from the editor are connected automatically.

- **VS Code, Cursor, Theia:** run **Show/Refresh/Hide Live Data from Spring Boot Processes** from the command palette (`Cmd/Ctrl-Shift-P`). By default only Spring Boot processes are listed; `boot-java.live-information.all-local-java-processes` shows all local JVMs. The commands **Show/Hide/Refresh Live Data from launched Spring Boot App** act on the app you started last.
- **Eclipse:** type `live` into Quick Access (top right of the window), or use the context menu, view menu or toolbar menu of the Boot Dashboard (they filter by the selected apps). Automatic connection of dashboard-launched apps can be switched off in the Spring Boot Language Server preferences.

[[/images/eclipse-quickaccess-live.png|Live data commands in Eclipse Quick Access]]

[[/images/eclipse-live-bootdash-context-menu.png|Live data commands in the Boot Dashboard context menu (Eclipse)]]

## Live Information Details

This section provides an overview of the different types of live information that are currently supported and how each of them can be accessed from the editor.

### Live Request Mappings
Live Request Mappings information is displayed for a running Spring Boot application. Live Request Mappings data is fetched from the application process. The data is mapped onto the Request Mappings definitions in the source code. A typical Request Mapping definition is the `@RequestMapping` annotation. Such spots in the source code are highlighted with the light green background.

Hovering over such place in the source code displays Live Request Mapping information hover which shows the following:
- List of Live Request Mapping URLs defined by the Request Mapping definitions (hyper-links)
- Process information from which Live Request Mappings data has been fetched from
- [[/images/new.svg]] for versioned endpoints (API versioning), the API version in the version path segment of the URL

Code Lens is displayed on a dedicated line right above the green highlight in the source code. The Live Request Mapping URLs are displayed in a single line. Clicking on a URL opens this URL in the browser.

Both the hover and the Code Lens support multiple running Boot apps.

[[/images/live-rm-eclipse.png|Live Request Mapping in Eclipse]]

#### Rest endpoint metrics

Spring Boot collects basic metrics information for each RESTful endpoint. The live application information for request mappings display a summary of those metrics. Since the live information is not refreshed automatically or periodically, you need to hit the refresh action in order to display the metrics for request mapping endpoints in the source code. Keep in mind that initially, right after you started the app, the live information is display automatically (at least in many cases) and due to the lack of the endpoint already being executed does not show any metrics information. As soon as you invoke the endpoint (once or several times) and hit the live information refresh action, the metrics will appear and give you an idea about how much time was spend at this endpoint.

[[/images/live-rm-metrics-eclipse.png|Live Request Mapping Metrics in Eclipse]]
 
### Live Bean Information
Live Beans information is displayed for a running Spring Boot application. Live Beans data is fetched from the application process. The data is mapped right onto the source code. Namely at the source code pieces where beans are injected or defined. Typically such places in the source code are Spring annotations but there are other places such as Component constructors, Spring Data repositories etc. These spots in the source code are highlighted with light green background.

#### Hovers
Live Beans hover is displayed when hovering over green highlights in the source code where beans are injected or defined.
Typical Live Bean hover displays the following:
- List of beans current bean is injected into. Short summary list of beans in a single line followed by the detailed beans list
- List of beans wired into the current bean. Short summary list of beans in a single line followed by the detailed beans list 
- Process information from which Live Beans data has been fetched from

Detailed list of beans provides for each bean the following:
- Bean ID
- Bean Java type (hyper-link)
- Resource defining the bean (hyper-link)

[[/images/live-bean-hover-eclipse.png|Live Bean information hover in Eclipse]]

The hover can display Live Beans information for more than one running app as you can see below:

[[/images/live-bean-apps-hover-eclipse.png|Live Bean information hover for multiple running apps in Eclipse]]

#### Code Lenses
Code Lens is displayed on a dedicated line right above the green highlight in the source code. The Live Bean information displayed by the Code Lens is a short one line summary list of wired in beans and injected into beans for the current bean. 

[[/images/live-bean-codelens-eclipse.png|Live Bean Code Lens in Eclipse]]

#### Startup metrics
Spring Boot can collect information about how much time was spend during startup to initialize a specific bean. In order to collect this startup data, you need to modify the startup of your Spring Boot app slightly and use a buffering application startup. So instead of starting up your boot app like this:

```
SpringApplication.run(PetClinicApplication.class, args);
```

You need to use a buffering startup instead:

```
SpringApplication app = new SpringApplication(PetClinicApplication.class);
app.setApplicationStartup(new BufferingApplicationStartup(1000));
app.run(args);
```

Once you have this modification in place and start your app, the startup metrics will show up as part of the live application information for beans across the place (in the live hovers as well as in place with the code as part of the code lens):

[[/images/live-startup-metrics-eclipse.png|Startup Metrics in Eclipse]]

### Conditional Beans Information

Live conditional information is shown for running Spring Boot applications, if the conditions are matched at runtime. As with other live information, the `@ConditionalOn...` is highlighted in green when that conditional information is available.

[[/images/live-conditional-eclipse.png|Live Conditional highlight for a running app in Eclipse]]

Hovering over the highlighted conditional will display:

- Conditional matching information
- Process information from where the Live Conditional information was fetched

[[/images/live-conditional-eclipse-hover.png|Live Conditional hover for a running app in Eclipse]]


### Live Active Profiles Information

Hovering over a `@Profile` will show which profiles are currently active in running boot applications. 
Additionally, the names of the profiles inside the annotation parameters will be highlighted, dependending on whether that specific profile is active.

[[/images/screenshot-live-hover-profiles.png|Profile Live Hover]]

## Remote Applications

Live information is scraped from actuator-enabled apps using JMX. For local apps a JMX connection is established automatically and doesn't require any special actions. For remote apps the tools cannot discover the process nor enable JMX on the remote JVM, so besides having actuator enabled (the same as for local apps) you need to:

- enable JMX explicitly on the remote JVM when it is launched, by setting certain system properties
- make the remote host and port of the JMX service accessible from your local machine (e.g. via a tunnel)
- configure the editor so it knows where to find the remote JMX service

**Step 1:** Enabling JMX.

Add these system properties to the JVM arguments of the remote app (for example via the `JAVA_OPTS` environment variable):

```
-Dcom.sun.management.jmxremote.ssl=false
-Dcom.sun.management.jmxremote.authenticate=false
-Dcom.sun.management.jmxremote.port=33333
-Dcom.sun.management.jmxremote.rmi.port=33333
-Djava.rmi.server.hostname=localhost
-Dcom.sun.management.jmxremote.local.only=false
```

**Step 2:** Make the JMX port reachable locally

Create a tunnel (for example an SSH tunnel) so that the remote JMX port is available on your local machine, using the same port number locally and remotely (33333 in the example). Due to some JMX implementation details, you *must* use identical local and remote port numbers.

You can verify the tunnel by connecting to the remote JVM with `jconsole localhost:33333`.

**Step 3:** Configure the editor

Paste a JSON snippet like this into the remote apps setting:

```
[
    {
        "jmxurl" : "service:jmx:rmi://localhost:33333/jndi/rmi://localhost:33333/jmxrmi",
        "host" : "my-app-host-for-http.example.com"
    }
]
```

The snippet is a JSON *list*, so you can configure more than one remote app at the same time.

- **Visual Studio Code / Cursor / Theia:** set it as the value of the configuration key `boot-java.remote-apps` (in user or workspace settings).
- **Eclipse:** paste it into *Preferences >> Language Servers >> Spring Language Servers >> Spring Boot Language Server >> Remote Boot Apps*.
