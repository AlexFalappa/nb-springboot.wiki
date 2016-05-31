The plugin adds two items to the *Maven* category in the *New Project* wizard:

![new project dialog](images/boot-templates.png)

### Basic Project

After selecting *Spring Boot project (basic)* on the second wizard page choose the project directory name and location.

The generated project structure is as follows:

![](images/basic-project.png)

The generated project includes the `spring-configuration-processor` already set-up as a dependency in its `pom.xml`. The wizard also configures the **Run** and **Debug** actions for the project to invoke the `run` goal of the maven spring-boot plugin.

### Initializr Project

After selecting *Spring Boot project (from Initializr)* on the wizard retrieves some metadata from the service and presents some generation parameters on the second page:

![](images/initializr-wizard-1.png)

The second wizard page allows to select the desired Spring Boot version and choose the desired dependencies. Dependencies not available for the chosen boot version are grayed out and hovering on the checkboxes a description tooltip is shown:

![](images/initializr-wizard-2.png)

On the final wizard page choose the project directory name and location.

![](images/initializr-wizard-3.png)

With the choices made in the pictures above the generated project structure is as follows:

![](images/initializr-project.png)
