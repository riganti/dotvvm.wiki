We can use data binding almost everywhere in the RWHTML. The databinding connects the View (RWHTML markup) with the ViewModel. The databinding uses the following syntax: 
```HTML

<element property="{bindingType: bindingExpression}">
```
There are several binding types, the most common are **value** and **command** bindings. The binding expression is a piece of C# code (however there are many restrictions).
If you want to use the binding not as a value of attribute, you have to use double curly braces. This is because of `<script>` and `<style>` elements that can appear in the page and where the curly braces have special meaning.
```HTML

...some text {{bindingType: bindingExpression}} some text...
```

It is not possible to use the binding in the attribute value when another content is there:
```HTML
<!-- this is illegal !!! -->
<element property="something {bindingType: bindingExpression}">
```



## Value binding
This binding allows you to bind a property in the ViewModel with some control's property in the RWHTML file. 
Consider the following ViewModel:
```C#
public class MyViewModel {
    ...
    public string Url { get; set; }
    ...
}
```

In the RWHTML markup you can bind the property to the hyperlink:
```HTML

<a href="{value: Url}">Go To URL</a>
```

If you run the page and view the page source code, you'll see that Redwood translated the binding to KnockoutJS. This is the HTML that goes to the client:
```HTML

<a data-bind="attr: { 'href': Url }">Go To URL</a>
```

**value** means that this is a value binding. **Url** is the expression that is evaluated in the ViewModel.
The expression can only use public properties, access collection elements and there are several operators that are allowed. You cannot call functions from the value binding.

Allowed expressions:
* `SomeProperty`
* `SomeProperty.OtherProperty`
* `SomeCollection[6]`
* `SomeCollection[6].OtherProperty`
* `SomeProperty >= 0`
* `SomeProperty ? "active" : ""`
* `SomeProperty != OtherProperty`

Currently almost all operators are supported and also `ICollection.Count` and `Array.Length` properties are correctly translated to knockout binding.


## Command binding
This type of binding allows you to call a function in the ViewModel on the server from the client's browser. 
Consider the following ViewModel:
```C#
public class MyViewModel {
    ...
    public void MyFunction() {
        ...
    }
    ...
}
```

In the rwhtml markup you can use the Button control and this binding:
```HTML

<rw:Button Click="{command: MyFunction()}" Text="Submit Form" />
```

If you run the page and view the page source code, you'll see that Redwood translated the binding to a call to a function in DotVVM.js:
```HTML

<input type="button" onclick="dotvvm.postBack('root', this, [], 'id of the binding', '');" value="Submit Form"/>
```

The function makes AJAX POST request to the server. The request contains the JSON serialized ViewModel. When it arrives to the server, the server loads it and executes the function. Then, the ViewModel is serialized again and sent to the client which will apply the changes to the page.

The function in the ViewModel can have arguments. If you need to pass e.g. some id to the function, you can - just put the name of a property from the ViewModel. 

```C#
public class MyViewModel {
    ...
    public List<Task> Tasks { get; set; }
    public void DeleteTask(int taskId) {
        ...
    }
    ...
}
public class Task {
    public int TaskId { get; set; }
    public string Name { get; set; }
}
```

```HTML
<rw:Repeater DataSource="{value: Tasks}">
    <ItemTemplate>
        <p>
            <rw:Literal Text="{value: Name}" />
            <rw:Button Click="{command: _parent.DeleteTask(TaskId)}" Text="Delete" />
        </p>
    </ItemTemplate>
</rw:Repeater>
```

This is quite a complex sample. In the ViewModel, we have a collection of tasks and a method DeleteTask that accepts one integer argument. Each Task object has property **Name** and **TaskId**.

In the markup we used the **Repeater** control that takes items from the **Tasks** collection and renders the **ItemTemplate** for each item in the collection.

The template contains Literal control which just renders the Name property as a text in the page. Then, it renders a button that calls the DeleteTask method using the **command** binding.

Notice that we use **_parent.DeleteTask**, because the DeleteTask method is not in the `Task` class, but in the `MyViewModel` class. The Repeater control switches the _binding context_ on ItemTemplate so the bindings are evaluated in the `Task` object context and not in the top-level context. 
You can use the following reserved names in **command** and **value** expressions: 
* `_root` goes to the top-level ViewModel object.
* `_parent` goes to the parent context.
* `_parent{#number}` goes to the parent #number times
* `_this` goes to the current context. It is useful only if you want to bind directly to the ViewModel object (e.g. if you want to display a collection of strings, or pass current data context to method): ``{value: _this}``

Then we pass the `TaskId` as a parameter in the `DeleteTask` method. The TaskId is also evaluated in the current binding context, not in the function context - if you want to use value from parent, you'd have to use the `_parent.TaskId`.

The command binding is translated to delegate and you can use virtually any C# expression. There are some limitations but simple expression should work.
* `MyFunction()`
* `MyFunction(Argument)`
* `MyFunction(Argument.Collection[5].Property * 2)`
* `Property.MyFunction(42, "test")`
* `Collection[3].Property.MyFunction(Argument)`



## Resource binding
This binding is used to access values from resource files. The syntax is `{resource: Namespace.ResourceFile.ResourceKey}`. If the assembly name is the same as the default namespace, you can use only the part of the namespace relative to the default namespace. 
For example, if you have a file `Resources\Web\Strings.resx` in your project and you haven't changed the default namespace of the assembly, the syntax will be `{resource: Resources.Web.Strings.KeyFromResxFile}`.

You also need to specify the language that will be used for particular request. In **dotvvm.json** file, you can change the default culture that will be used for all requests.

```JSON
{
    "defaultCulture": "en-US",
    ...
}
```

In the ViewModel, you can modify the language used for the request. It is recommended to do this in the `Init` phase.

```C#
public class Sample9ViewModel : RedwoodViewModelBase
{
    public override Task Init()
    {
        var lang = Context.Query["lang"];
        if (lang == "cs-CZ")
        {
            Context.ChangeCurrentCulture("cs-CZ");
        }
        else
        {
            Context.ChangeCurrentCulture("en-US");
        }
        return base.Init();
    }
}
```


Currently there are few more binding types but they are useful for control developers only.
* {controlProperty: expression} is used when we declare the markup user control and we need to access some of the control properties. If the control property is bound to something in the RWHTML file that uses the control, the binding is copied and modified to be evaluated in the same context as the original binding.
* {controlCommand: expression} is used when we declare the markup user control and we need to call some method in the control.
* {controlState: propertyName} is used when we need to bind to the value which is stored in the control state (a collection that persists internal state of the control which is not bound to the ViewModel). This binding might be allowed to use only from C# code and not from markup because it should be used only in very special cases.
* {staticCommand: method call} is simpler command bidning. Does not launch full postback but only send the method argument and its identifier to server and the server only runs the method. [More info at separate page](Static command)

We plan to add the following bindings:
* {queryString: fieldName} will access the parameter from URL
* {routeParam: paramName} will access the parameter from route
* {routeUrl: routeName(param, value, param2, value2)} will build the URL for a specified route and parameter values