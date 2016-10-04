The plugin adds a page to the project properties of maven projects when spring boot dependencies are detected.

![](images/todo.png)

### Application command line arguments

Command line arguments are passed to the running application.

This mechanism works even when running/debugging the project trough the spring maven plugin.

### Devtools manual reload trigger

The checkbox allows to enable or disable spring-boot devtools manual reload trigger.

**Note**: this checkbox appears only if the project actually has a dependency on `spring-boot-devtools` module.

**Note**: the option takes effect after application relaunch.
