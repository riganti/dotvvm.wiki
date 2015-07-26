## Styles in dotVVM
**Styles are currently prototype. The API can change a lot.**

Styles allow you to define default behavior of controls. For example define default wrapper tag name for repeater and add class to it. It would be done as follows in your configuration method on startup.
```C#
dotvvmConfiguration.Styles.Register<Repeater>()
    .SetAttribute("class", "repeater")
    .SetDotvvmProperty(Repeater.WrapperTagNameProperty, "div");
```
The `Register` method on `StyleRepository` creates style builder for control Repeater. It allows you to specify html attributes using `SetAttribute`, dotVVM properties using `SetDotvvmProperty`. You can also use more 'friendly' `SetProperty` method:
```C#
    .SetProperty(r => r.WrapperTagName, "div")
```
If you want to specify more conditions than just control type use the `WithCondition` method or specify it in the `Register` method. Styles are applied also to derived classes and you can turn this off using `Register` method parameter.

The conditions are applied during compilation, so you will get `StyleMatchContext` instance as parameter which is only a wrapper on `ResolvedControl` stack. You can get the `ResolvedControl` using `Control` property. However, you will probably use `StyleMatchContext` helper methods like `HasProperty`, `HasHtmlAttribute`, ...