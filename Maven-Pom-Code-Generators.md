The plugin contributes some code generators to those available when editing Maven `pom.xml` files.

See how code generators works [here](https://www.youtube.com/watch?v=zi_12-CNjEY)
![](images/codegen-pom.png)

Snippets are generated into the nearest location to the cursor allowing a `<dependencies>` tag according to the [pom model](https://maven.apache.org/ref/3.3.9/maven-model/maven.html).

-	**Spring configuration processor dependency**: adds the followung dependency block:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
<dependency>
```

-	**Spring Boot DevTools dependency**: adds the following dependency block:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
</dependency>
```

-	**Spring Actuator dependency**: adds the following dependency block:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-actuator</artifactId>
</dependency>
```
