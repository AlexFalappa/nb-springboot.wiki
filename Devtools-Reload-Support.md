The plugin allows to manually trigger spring boot devtools reload instead of relying on normal devtools class compilation detection.

Devtools manual reload is exposed trough an action bound to a new toolbar button and to the `Ctrl` + `Shift` + `L` shortcut key by default:

![](images/todo.png)

When the action is invoked and the devtools manual trigger was enabled in the [project properties](Project-Properties) before launch, a *trigger file* is written in the project output dir.
