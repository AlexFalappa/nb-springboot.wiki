The plugins options can be found in the _Spring Boot_ tab under the _Java_ category in the NetBeans option dialog (`Tools` > `Options`):

![](images/options.png)

#### Spring Boot Initializr

These options are used in the `Spring Boot Initializr project` wizard.

-   **Service URL**: this is the Spring Initializr web service URL to use
-   **Service Timeout**: web service timeout in seconds

#### Default project launch options

These options are used as default launch options for newly created projects. After wizard completion they can be customized on a per project basis trough the [Spring Boot project properties panel](Project-Properties).

-   **Devtools restart manual trigger**: if Spring Boot Devtools are used in the project enable manual trigger trough the toolbar button or key shortcut instead of restarting on class modification.
-   **Force color output**: enable color in NetBeans Output window
-   **VM Options**: default JVM options to use on launch
-   **Add options for launch optimization**: add JVM options to reduce startup delay (see [this GitHub project](https://github.com/dsyer/spring-boot-startup-bench) for more information)
