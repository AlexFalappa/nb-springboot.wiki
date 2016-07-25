The plugin adds a series of file templates useful when programming with the *Spring* and *Spring Boot* frameworks.

### Spring Boot

![](images/templates-springboot.png)

**CommandLineRunner Class** and **ApplicationRunner Class** create a class, respectively implementing the Spring Boot `CommandLineRunner` and `ApplicationRunner` interfaces.

![](images/templates-cmdlinerunner.png)

**Configuration Properties Class** creates a class annotated with `@ConfigurationProperties` to be used for [Spring Boot type safe configuration properties](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#boot-features-external-config-typesafe-configuration-properties).

**Application properties**: creates a new configuration properties file. The wizard produces files in `src/main/resources/` (optionally in a `config/` subdirectory) adhering to the [standard naming convention](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#boot-features-external-config-application-property-files) that can also be [profile specific](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#boot-features-external-config-profile-specific-properties).

![](images/templates-applproperties.png)

**Additional properties metadata**: creates a `spring-boot-additional-metadata.json` file. The file is automatically placed in `META-INF` subdirectory of `src/main/resources` folder and overwrites a pre-existing one. The wizard allows to choose which sections to create in the file.

![](images/templates-additionalmeta.png)

### Spring

![](images/templates-spring.png)

**Configuration class**: creates a Spring beans Java configuration class, i.e. a class annotated with `@Configuration`.

**Component class**: creates a generic Spring bean class, i.e. a class annotated with `@Component`.

**Service class**: creates a Spring bean intended as a service implementation, i.e. a class annotated with `@Service`.

### Spring MVC

![](images/templates-springmvc.png)

**Controller class**: creates a Spring MVC controller class, i.e. a class annotated with `@Controller`, with a basic method annotated with `@RequestMapping`.

**REST Controller class**: creates a Spring MVC REST controller class with , i.e. a class annotated with `@RestController` and `@RequestMapping`, with a set of methods responding to the various HTTP verbs on a resource.

### Spring Data

![](images/templates-springdata.png)

**Repository interface**: creates a Spring Data repository interface. The wizard allows to choose the base repository interface to extend and to specify the entity and interface class names.

![](images/templates-repository.png)
