We have renamed Redwood to DotVVM. Everything including all namespaces, classes and file names was renamed so you will have to rename these in you application. We have made little tool to accomplish this which just string-replaces occurences of redwood and its forms using these rules:
* `Redwood` followed by a upper case letter => `Dotvvm`
* `redwood`/`Redwood` => `dotvvm`/`DotVVM`
* `rw`/`Rw` => `dot`/`Dot`

You can [download the tool here]().
Just run it in your repository directory or pass the path as argument.
If you have project using Redwood/DotVVM, we recommend you to rename everything using this tool. If you have cloned redwood repository we recommend you to delete it completely and clone it again, because of some generated files which are not in git. You will also need to update Visual Studio extension.
