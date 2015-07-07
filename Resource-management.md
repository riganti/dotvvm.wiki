Redwood has built-in mechanism for managing reasources. `RedwoodResource` is any content attached to html like Javascript or Css. They are named and stored in global repository. Resources can also have dependencies that will be automatically resolved.
### Resource repository
All resources are registered in resource respository found in `RedwoodConfiguration.Resources`. You can register new resource using `Register` method and get the resource by its name using `FindResource` method. Or you can use configuration section resources to register them. Few fundamental resources are registered by default:
* Redwood.js, Redwood.Validation.js, Redwood.fileUplad.js and Redwood.Debug.js - fundamental Redwood javascript, are embedded in the `Redwood.Framework` assembly
* JQuery and Knockout are also embedded in Redwood assembly, Redwood depends on knockout and Redwood.Debug also on jQuery
* Bootstrap is also registered although it's not embedded in the assembly. `bootstrap` resource points to `~/Scripts/bootstrap.min.js` and `bootstrap-css` to `~/Content/bootstrap.min.css`. You can reregister them if you don't like the location
### Resource manager
Resources required in the page are registered in resource manager found in `RedwoodRequestContext`. You just call AddRequiredResource with its registered name and Redwood will take care about its dependencies and will render in at the right place. If you are in the Control you can (and should) use ResourceDependencies collection in the constructor. In the page use <rw:RequiredResource Name="..." /> control.
### Available resources
All resources have url, list of dependencies and can be embeden in assembly. Every resource is rendered in specific way and can contain more properties to specify it's behavior.
* **`ScriptResource`**: is rendered as `<script>` tag. Can have `CdnUrl` specified to load them from CDN and `GlobalObjectName` for fallback, if the cdn load failed. It is configured in scripts section in the resource configuration.
* **`StylesheetResource`**: is rendered as `<link rel="stylesheet" />` tag. These are configured in a styles section.

And you can implement your own resource types based on your needs.
### Resource processor
You can register `IResourceProcessor` in resource repository, that will preprocess resource collection before it's rendered. It is used for bundling in Redwood and you can implement your own processor, if you want to. See Startup class in samples for bundling example.