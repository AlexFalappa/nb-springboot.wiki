The plugin enhances the standard NetBeans properties file editor when *Spring Boot* is detected on the project classpath.

The enhanced properties file editor adds Spring Boot configuration properties name and value completion and documentation based on processing of standard [Spring Boot configuration metadata](https://docs.spring.io/spring-boot/docs/current/reference/html/configuration-metadata.html).

See it in action [here](https://www.youtube.com/watch?v=80eYU2Sw79Q).

##### Properties name completion

Properties names are completed trough a substring search. Documentation of the currently selected property in the completion list is shown.

![](images/cfgeditor-namecompletion.png)

##### Properties value completion

Property values from the [`hints` attribute](https://docs.spring.io/spring-boot/docs/current/reference/html/configuration-metadata.html#configuration-metadata-hints-attributes) in spring configuration metadata are completed when completion is invoked after an equal sign.

![](images/cfgeditor-valuecompletion.png)

##### Custom properties support

If the spring configuration processor has been added as a maven dependency to the project, for example trough the [maven code generators](Maven-Pom-Code-Generators) provided by the plugin, spring configuration properties metadata is also generated for `@ConfigurationProperties` classes in the project and used to provide completion and documentation for user defined properties.

![](images/cfgeditor-customprops.png)

To [provide list of allowed values](https://docs.spring.io/spring-boot/docs/current/reference/html/configuration-metadata.html#configuration-metadata-providing-manual-hints) for user defined properties create an `additional-spring-configuration-metadata.json` file in the `/META-INF` subdirectory of the project.
