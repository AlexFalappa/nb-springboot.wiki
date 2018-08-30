The plugin allows to manually trigger [spring boot devtools application restart](https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-devtools.html#using-boot-devtools-restart) instead of relying on devtools classpath change detection.

Developer tools manual reload is exposed trough an action bound to a new toolbar button and to the `Ctrl` + `Shift` + `A` shortcut key (by default):

![](images/toolbar-action.png)

If the developer tools manual trigger is enabled in the [project properties](Project-Properties) the application is launched with a special environment variable, thus when the action is invoked a _trigger file_ is written in the project output folder (typically `target/classes`). Developer tools [monitor that trigger file](https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-devtools.html#using-boot-devtools-restart-triggerfile) and force an application restart and/or live reload of resources in a web browser.
