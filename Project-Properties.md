The plugin adds a **Spring Boot** page to the project properties of maven projects when spring boot dependencies are detected.

![](images/project-properties.png)

### Application command line arguments

Command line arguments are passed to the running application even when running/debugging the project trough the *maven spring-boot plugin*. In the latter case the standard *Run* page is disabled due to the custom configuration the plugin makes in the *Actions* page.

### Devtools manual restart trigger

The checkbox allows to enable or disable spring boot developer tools manual restart trigger.

**Note**: this checkbox appears only if the project actually has a `spring-boot-devtools` maven dependency.

**Note**: the option takes effect after application relaunch.
