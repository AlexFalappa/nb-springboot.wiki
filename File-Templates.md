The plugin adds a series of file templates useful when programming with the *Spring* and *Spring Boot* frameworks.

### Spring Boot

![](images/templates-springboot.png)

**CommandLineRunner class**: creates a class implementing the Spring Boot `CommandLineRunner` interface.

**ApplicationRunner class**: creates a class implementing the `ApplicationRunner` interface.

**Application properties**: creates a new configuration properties file.

**Additional properties metadata**: creates a `spring-boot-additional-metadata.json` file. Should be placed in `META-INF` subdirectory of `src/main/resources` folder.

### Spring

![](images/templates-spring.png)

**Configuration class**: creates a Spring beans Java configuration class, i.e. a class annotated with `@Configuration`.

**Component class**: creates a generic Spring bean class, i.e. a class annotated with `@Component`.

**Service class**: creates a Spring bean intended as a service implementation,  i.e. a class annotated with `@Service`.

### Spring MVC

![](images/templates-springmvc.png)

**Controller class**: creates a Spring MVC controller class, i.e. a class annotated with `@Controller`.

**REST Controller class**: creates a Spring MVC REST controller class, i.e. a class annotated with `@RestController`.

### Spring Data

![](images/templates-springdata.png)

**Repository interface**: creates a Spring Data repository interface, i.e. an interface extending `Repository<Object, Serializable>`.
