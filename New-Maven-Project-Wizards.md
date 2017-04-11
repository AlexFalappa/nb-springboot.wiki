The plugin adds two items to the _Maven_ category in the _New Project_ wizard:

![new project dialog](images/boot-templates.png)

### Basic Project

This item creates a minimal maven project using Spring Boot. Its roughly equivalent to using the Spring Initializr service accepting all the default values.  
After selecting _Spring Boot basic project_ on the second wizard page choose the project directory name and location.  
The generated project structure is as follows:

![](images/basic-project.png)

The generated project includes the `spring-configuration-processor` already set-up as a dependency in its `pom.xml`. The wizard also configures the **Run** and **Debug** actions for the project to invoke the `run` goal of the [maven spring-boot plugin](http://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-running-your-application.html#using-boot-running-with-the-gradle-plugin).

The generated project respects the default launch options specified in the [global plugin options](Plugin-Options).

### Initializr Project

This item creates a maven project using the _Spring Initializr_ web service. See a working session [here](https://www.youtube.com/watch?v=Z4kriMqNTrI).

After selecting _Spring Boot Initializr project_ on the wizard retrieves some metadata from the service (see the [options chapter](https://github.com/AlexFalappa/nb-springboot/wiki/Options) for configuration details) and presents some generation parameters on the second page:

![](images/initializr-wizard-1.png)

Parameters are validated and advance to next page is blocked in case of malformed values.

The third wizard page allows to select the desired Spring Boot version and choose the desired dependencies. Hovering on the checkboxes a description tooltip is shown. The two small buttons on some dependencies open related  documentation links, respectively the reference and the guide, in the platform browser. Dependencies not available for the chosen boot version are grayed out and the required boot versions are highlighted in the tooltip:

![](images/initializr-wizard-2.png)

Dependencies can be filtered by name using the top right textfield:

![](images/initializr-wizard-2-filter.png)

The last wizard page allows to choose the project directory name and location. There are also options to:

-   remove the maven wrapper files from the generated project (useful only when building from the command line and not supported by NetBeans)
-   configure the **Run** and **Debug** actions for the project to invoke the `run` goal of the [maven spring-boot plugin](http://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-running-your-application.html#using-boot-running-with-the-gradle-plugin)

![](images/initializr-wizard-3.png)

The wizard marks the devtools dependency, if selected, as optional as [recommended in the documentation](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#using-boot-devtools).

The generated project respects the default launch options specified in the [global plugin options](Plugin-Options).
