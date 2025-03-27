# Working with projects on Cloud Foundry

In this section we will move beyond local applications and take a look using the Boot Dash with remote apps deployed to a cloud runtime.

## Creating a Cloudfoundry 'Target'

You can add a Cloud Foundry section to the boot dashboard clicking the big plus icon in the toolbar.

[[/images/09-cloudfoundry.png|Boot Dashboard Create Cloud Foundry Target]]

Once you entered your credentials and selected an org/space, a new section will appear in the boot dashboard, listing the apps that are deployed to this space on Cloud Foundry. You can see the name of the app as well as the number of instances that are configured and that are up and running.

[[/images/10-cloudsection.png|Boot Dashboard Cloud Foundry Section]]

The basic actions work for one or multiple apps on CF in the same or a very similar way to how they work for local apps. You can jump to the console output and it will appear in the console view of STS/Eclipse, you can start and stop apps, you can double-click them to get to a browser window for the running app, you can configure a default path for the app, and you can add/remove tags to/from those apps. You can even execute some of the actions (like start and stop) across targets, if you select multiple entries in the boot dashboard across those target sections.

[[/images/11-multiple-apps.png|Boot Dashboard Stop Multiple Apps]]

In addition to the common actions that are suitable accross local and Cloud Foundry apps, there are also actions specifically for apps on Cloud Foundry. The boot dashboard allows you, for example, to delete an app entirely from Cloud Foundry, or to easily jump to the web console.

[[/images/12-cloud-specific-actions.png|Boot Dashboard Open Cloud Admin Console]]

## Deploying to Cloudfoundry

Up to here, we talked about existing apps on Cloud Foundry. But how do you get your apps deployed to Cloud Foundry? There are various ways, for example using the [`cf`` CLI](https://docs.cloudfoundry.org/cf-cli/)  or the [Concourse Cloudfoundry Resource](https://github.com/concourse/cf-resource). The boot dashboard offers you another option: you can drag&drop your Spring Boot application directly onto the Cloud Foundry target in the dashboard and it will deploy the Spring Boot app to CF. This is as easy as its sounds.

[[/images/13-dnd-deploy.png|Boot Dashboard CF Deploy]]

After dropping the app on the the CF target, a dialog opens that allows you fill in some details
about how you want the app to be deployed.

[[/images/14-deployment-properties.png|Boot Dashboard CF Deployment Properties]]

Most of the properties for the deployment are specified using the standard 
[Cloudfoundry Manifest](https://docs.cloudfoundry.org/devguide/deploy-apps/manifest.html) format that is also used by the `cf push` CLI. 

The dialog lets you choose between two modes 'manual' and 'file'. With the manual option you are performing a one-time deployment. The properties are entered into the dialog but not saved anywhere after deployment is performed. With the 'file' option you can pick an existing deployment manifest from your workspace and the deployment parameters will be read from that file. In both cases you can edit the parameters in the dialog prior to pressing the OK button to proceed with the deployment. 

At the bottom of the dialog is a option to 'Enable JMX Ssh Tunnel'. This tells STS to Activate JMX support in the app and, after the app is deployed successfully, create an ssh tunnel that makes this accessible locally over an SSH tunnel. This feature and its uses are discussed in more detail in this [[section|https://github.com/spring-projects/spring-tools/wiki/Live-Application-Information#automatic-app-deployed-from-boot-dashboard]].

Once the app is deployed, the boot dashboard will keep the association between the project in your workspace and the deployed app on Cloud Foundry (and will show this association in the boot dashboard).

[[/images/15-project-association.png|Boot Dashboard CF Deployment Properties]]

Keeping the association between your workspace project and the app on Cloud Foundry makes changes to this app a lot easier. If you change the code in your workspace and press the (re)start button for the app on CF, the boot dashboard will automatically re-push the app (the changes) to Cloud Foundry.

Additionally, for an app deployed via the 'file' option, the contetns of deployment manifest in the file
will be compared against the current state of the cloudfoundry deployment to check for discrepancies. This could happen, if either the contents of the file, or the state of the deployment has changed since the
last time the app was deployed.  If any discrepancies are found, you will be alerted of this via a dialog that 
highlights the differences. You are given the choice to either abort the deployment; or manually
reconcile the differences before proceeding with the deployment. 

[[/images/15b-redeploy-diff.png|Boot Dashboard CF Re-deployment Diffing]]

## NGROK Tunneling local services for mixed deployments

Once you have deployed your apps on Cloud Foundry, you often don’t need to work on everything locally at the same time. Usually you focus on certain parts of the application and sometimes you would like to use use even both: some services running on Cloud Foundry and some services running on your local machine in your IDE. But how do they interact?

As an early experiment, we built a specific feature into the boot dashboard that lets you use all your services and apps on CF and have them call individual services running on your local machine. That way you can focus on individual projects of your landscape and continue to use Cloud Foundry for the rest of your world. You can quickly iterate and work on the code locally - and test it while working with the other parts on Cloud Foundry.

The way this works is: You have a service discovery mechanism for your microservices in place. At the moment we support the Eureka service discovery service for this feature. You can start your local Spring Boot app using a special action called “(re)start and expose app via ngrok”. Executing this action will (re)start your local app on your machine. At the same time the action will create a public visible tunnel to this app using the ngrok service. As a result, you get a publicly visible URL that routes all its traffic to your local machine and to the local Spring Boot app that is running on your local machine. The app is automatically configured to register with the remote Eureka using this publicly visible tunnel URL.

[[/images/16-ngrok-tunnel.png|Boot Dashboard CF Re-deployment Diffing]]

Clients to this service will now get this tunnel URL from Eureka instead of (or in addition to) the default instance of your service that might be running on Cloud Foundry already - and will call your locally running service instead of the one on CF. You can iterate on your local service quickly or even debug it.

This mixed deployment scenario is obviously not useful for production or team environments, where multiple people are using the applications on CF simultaneously. But this is extremely useful for testing and development environments.

## Spring Boot Dev Tools Integration

In section we will take a deeper look at using the [Spring Boot Devtools](https://spring.io/blog/2015/06/17/devtools-in-spring-boot-1-3) in combination with the boot dashboard.

### Quickly deploy code changes

For local apps, using the Spring Boot Devtools is straightforward. As soon as you add the Spring Boot Devtools to your project as a dependency (there is an easy menu option for that in the Spring category of the Project exlorer context menu) and start your app, it will listen for local changes to configuration and class files and kick a restart of the app for you automatically. You don’t even need to restart the app yourself, the Spring Boot Devtools will do that for you automatically. Since STS/Eclipse produces and updates class files whenever you save a file, all this happens automatically for you when working within STS.

[[/images/17-enable-devtools.png|Enable Devtools]]

This story gets more interesting if you run your Spring Boot apps on a remote runtime like Cloud Foundry. In principle, you can use the Spring Boot Devtools in such a remote setting as well, but it requires a bit more work. The good news is that the Spring Boot Dashboard helps you with that.

As soon as you deploy or restart (and therefore update) a Spring Boot app on Cloud Foundry (using the boot dashboard) that has the Spring Boot Devtools on its classpath, the boot dashboard will configure the boot app on CF for the remote usage of the devtools automatically. This includes primarily the setting of a remote secret - to allow remote devtools access to it.

Once the devtools-enabled boot app is running on Cloud Foundry, you can easily start the boot devtools remote client application for it. This client application runs locally on your machine and connects to the remote application on Cloud Foundry. It watches for file changes, uploads them to the app on Cloud Foundry and triggers a restart of the app on Cloud Foundry.

[[/images/18-devtools-client.png|Start Devtools Client]]

Since the remote client app will watch for file changes within the project on your local machine, you can continue to work within your IDE as usual. Changed files are automatically updated to the Cloud Foundry version of the app by the remote client app. The counterpart on Cloud Foundry will restart the boot app once those changed files are stored to the app on Cloud Foundry. This works for newly compiled source code as well as for changed resource files.

This allows you to achieve quick turnaround cycles when working on your project even if it is deployed to a remote cloud runtime.

## Debugging Remote App over an SSH Tunnel

It is possible to attach the Eclipse/STS Java debugger directly to a remote application and debug it just like you would a local application.

The process for attaching the debugger to a remote application can be somewhat tedious to setup manually. For a CF application, for example, it
would involve steps such as:

- passing debug arguments to the remote JVM on launch
- establishing an SSH tunnel to the remote application to forward debug traffic to / from your local machine to the remote JVM.
- creating and properly configuring a remote debug launch configuration in STS/Eclipse to connect to the local tunnel.
- launching the remote debug configuration.

For applications deployed via the Boot Dashboard we make this process very easy. All you have to do is (Re)start your app in debug
mode from the Boot Dashboard by clicking the [[/images/bug-icon.png|Bug Icon]] icon in the toolbar. When you click that button. The app
is restarted and all of these above steps are performed automatically. The restart may take a little while (as it involves re-pushing the app
to set the right launch parameters on startup). Just sit back and wait and eventually the app will be deployed, an SSH tunnel created
and the Eclipse Java debugger is connected to the app.

[[/images/boot-dash-ssh-debug-tunnel.png|Starting CF App With Debug Tunnel]]

You can debug the application that is running on the cloud runtime in the same way as local applications, including setting breakpoints, inspecting variables, or even hot-swapping code.

[[/images/19-debugging.png|Debugging Remote App]]

Note while debugging remote apps in this way does work, you will notice a significant slowdown in debugging and the debu UI. This is caused by the tunneling of the remote debug protocol over the SSH tunnel. As an alternative, you might want to consider running and debugging the app locally and connecting it up with the rest of your application services via the [ngrok tunneling](https://github.com/spring-projects/spring-tools/wiki/Boot-Dashboard#ngrok-tunneling-local-services-for-mixed-deployments) feature that we described earlier.