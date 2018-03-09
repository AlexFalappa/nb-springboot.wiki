## Creating Spring Boot projects

Two new maven project wizards gets added to NetBeans.
Click on the **New Project...** button (`Ctrl + Shift + N`) and select the _Maven_ category, you'll find _Spring Boot basic project_ and _Spring Boot Initializr project_.

The first one creates a simple project with a very basic Spring Boot setup, the second one is more advanced and interfaces with the [Spring Initializr web service](http://start.spring.io) to generate a project based on a set of inputs.

Choose for example the _Spring Boot Initializr project_ and click **Next >**.

![](images/tour/initializr-1.png)

Fill the parameters or accept the proposed defaults, the **Name** value will also be used to build the main class name, then click **Next >**.

![](images/tour/initializr-2.png)

Now you can choose the _Spring Boot_ version and the _starter dependencies_ you wish to use in the project.
The chosen Spring Boot version enables/disables certain dependencies as indicated in the information tooltip on disabled dependencies.
The _Filter_ textfield can be used to narrow down the list.

Choose for example the _Web_, _DevTools_, _Configuration Processor_ and _H2_ dependencies then click **Next >**.

![](images/tour/initializr-3.png)

Finally you can choose the project folder name and location on disk.
Leave the last two checkbox selected for a better experience in NetBeans then click **Finish**.

![](images/tour/initializr-4.png)

At this point the _Spring Initializr_ web service is queried and the resulting zip archive uncompressed in the chosen disk location, by default the maven wrapper bits contained in the project is removed (as the embedded NetBeans maven distribution is used instead) and a NetBeans configuration file is added at the project root (`nbactions.xml` file).


## Persistence

To support the following steps create a `Person` entity class with a `Long` primary key type using the dedicated NetBeans file template wizard paying attention to not select the _Create Persistence Unit_ checkbox.
You could also create the entity by hand.
A _persistence unit_ is not necessary as created automatically by _Spring Boot_.

NBSpringBoot plugin adds several new file templates, for example now you can create a _Spring Data_ repository: click on the **New File...** button (`Ctrl + N`), select the _Spring Framework_ category, select the _Repository Interface_ file type then click **Next >**.

![](images/tour/persistence-1.png)

Name it `PersonRepository`, choose a _Base Interface_ (for example `CrudRepository`) and fill in the _Entity Class_ and _Id Class_ appropriately based on the previously created `Person` entity then click **Finish**.

![](images/tour/persistence-2.png)


## Configuration Properties

_Spring Boot_ has a clever [configuration externalization mechanism](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html) based on binding values to `@ConfigurationProperties` annotated POJOs (see [the section on custom configuration properties below](#custom-configuration-properties) for details).
There are several binding sources: command line arguments, environment variables and configuration files (in Java properties or YAML format).
If the `spring-configuration-processor` dependency is added to the project, on every build an annotation processor scans the code base and gathers metadata on those annotated POJOs writing them out to a JSON file.

The NBSpringBoot plugins makes use of the configuration properties metadata and provides a specialized editor for _Spring Boot_ configuration properties files (`application.properties`).
That editor provides syntax highlighting, auto completion and error highlighting.
Those facilities are also available for user defined configuration properties if the project has been built.

Open the `application.properties` file and add some configuration values modifying the `server.port` property (type `port` then press `Ctrl + Space` to invoke autocompletion) also type `shsql` then press `Tab` to expand the predefined code template into a property setting that enables SQL statements logging.

![](images/tour/cfgpropseditor-1.png)

Deprecated configuration properties are shown with strike-trough red text and their replacement, if defined, is indicated in the documentation tooltip.


## Project Properties

the NBSpringBoot plugin here contributes a _Spring Boot_ dedicated panel to the _Project Properties_ dialog for maven projects having a `spring-boot-starter` dependency (right click on the project node in the _Projects_ view and choose _Properties_).
The panel is active only if the project has been configured at generation time to be run/debugged trough the spring boot maven plugin.

![](images/tour/projprops-1.png)

In this panel you can control how the Spring Boot application is launched: specify how to restart the application when the DevTools are in use (see [below](#devtools-restarting)), specify application arguments, custom JVM options, toggle the debug mode and the color output and finally override the application properties trough a helper dialog.

![](images/tour/projprops-2.png)

The default values used at project creation are specified in the plugin options (_Tools_ > _Options_ in the _Java_ > _Spring Boot_ tab).

For example try to select the _Debug Mode_ checkbox and override the `server.port` property clicking on the **+** button and filtering for `port` then click **OK** and immediately start typing the new port value as the focus is on the _Value_ column.

![](images/tour/projprops-3.png)

Activating the debug mode beside enabling logging statements at _DEBUG_ level makes the application log the _CONDITIONS EVALUATION REPORT_ detailing the _Spring Boot_ autoconfiguration decisions.

![](images/tour/projprops-4.png)


## Running and Debugging

A newly created project is setup to be run or debugged via the `spring-boot-maven-plugin` which compiles and runs/debugs the project in exploded form (no jar is created).
Simply clicking the **Run Project** button (`F6`) or the **Debug Project** button (`Ctrl + F5`) in the toolbar should do.

![](images/tour/run-1.png)

Keep the application running.

## REST web services

NBSpringBoot provides file templates for _Spring MVC_, for example to create a new `@RestController` annotated class.

![](images/tour/rest-1.png)

You can then specify whether to generate sample CRUD methods and an error handling method.

![](images/tour/rest-2.png)


## DevTools Restarting

When a project has the `spring-boot-devtools` dependency, the development cycle is shortened because fast restart of the application is available.
When the application is running, the _DevTools_ facility monitors the classpath and whenever a new/modified class file is detected or a special trigger file is altered the application is restarted.
The flag specified in the project properties _Spring Boot_ panel, allows to choose between the two modes: automatic restart (upon modification of class files) or manual restart (trigger file).
The alteration of the trigger file is made by clicking on the **Spring Boot Restart** (`Ctrl + Shift + A`) button that NBSpringBoot plugin adds to the NetBeans _Run_ toolbar.

Try clicking on the **Spring Boot Restart** to trigger a restart and verify that new web endpoints corresponding to the previously added REST controller class are there.

Even modifications to the application configuration are effective only after an application restart.
Open the `application.properties` file and modify the `server.port` value then click on the **Spring Boot Restart** to trigger a restart and verify in the _Output_ view that the embedded Tomcat server port has changed.

Stop running the application clicking on the stop button in the _Output_ view.

## Maven POM facilities

If you need to add some starter dependencies after project generation the NBSpringBoot plugin offers a convenient code generator available when editing maven `pom.xml` files.

Open the `pom.xml` file right click and choose _Insert Code..._ (`Alt + Ins`) then choose _Spring Boot Dependencies..._.
The resulting dialog allows to select the desired starter dependencies similarly to the _Spring Initializr project_ wizard.

![](images/tour/pomcodegen-1.png)


## Custom Configuration Properties

NBSpringBoot plugin also provides a new file template for _Configuration Properties_ classes.

![](images/tour/cfgprops-1.png)

Define a prefix and add some members together with their getters/setters, optionally provide a descriptive javadoc on the members, then rebuild the project.

![](images/tour/cfgprops-2.png)

You should now be able to get autocompletion on the newly created configuration properties class members.

![](images/tour/cfgprops-3.png)

To use the class in a bean annotate it with `@EnableConfigurationProperties(MyProps.class)` and autowire a `MyProps` object to automatically get an instance of `MyProps` with members values coming from configuration properties file, command line arguments or environment variables.
