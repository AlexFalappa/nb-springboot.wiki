The plugin allows to manually trigger spring boot developer tools restart instead of relying on normal devtools classpath change detection.

Developer tools manual reload is exposed trough an action bound to a new toolbar button and to the `Ctrl` + `Shift` + `L` shortcut key (by default):

![](images/toolbar-action.png)

If the developer tools manual trigger is enabled in the [project properties](Project-Properties) the application is launched with a special argument, thus when the action is invoked a *trigger file* is written in the project output folder (typically `target/classes`). Developer tools monitor that trigger file and force an application restart.
