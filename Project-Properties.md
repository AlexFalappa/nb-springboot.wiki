The plugin adds a **Spring Boot** page to the project properties of maven projects when spring boot dependencies are detected and the project is run/debugged trough the maven spring-boot plugin.

When running/debugging the project trough the _maven spring-boot plugin_ the standard _Run_ page is disabled due to the custom configuration the plugin makes in the _Actions_ page.

**Note**: all the options take effect after application relaunch.

![](images/project-properties.png)

### Devtools manual application restart

The checkbox allows to enable or disable spring boot developer tools manual restart trigger.

**Note**: this checkbox is enabled only if the project actually has a `spring-boot-devtools` maven dependency.

### Launch options

The **Debug mode** checkbox activates Spring Boot debug reporting by defining a `DEBUG` environment variable.

The **Force color output** checkbox activates color logging in NetBeans Output window.

### Application arguments

This textfield allows to specify command line arguments passed to the launched application.

### VM Options

This textfield allows to specify JVM options used to run the application. The **Add options for launch optimization** add a set of VM options to reduce application startup time (as indicated [here](https://github.com/dsyer/spring-boot-startup-bench) by one of the Spring Boot developers).

### Override configuration properties

This table guides the user in specifying externalized configuration properties values as command line arguments. These values will override those specified in the `application.properties` file.

Only the values with a selected checkbox are passed as command line arguments in the launch.

By clicking on the plus button the following property selection dialog is shown:

![](images/cfgprop-override.png)

The dialog allows to filter the available configuration properties and shows their documentation, data type and deprecation state.
