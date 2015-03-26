The **viewmodel** in Redwood can be any C# class that is JSON-serializable. The viewmodel holds the _data_ displayed on the page and _methods_ that can be called from the page (by clicking a button for example).

Here are the recommendations for the viewmodel:
+ The viewmodel is a C# class that derives from `RedwoodViewModelBase`. 
+ It contains several properties that hold the data. The property can be a simple type (string, int, double...), collection (List<T> or array) or other objects that comply with this paragraph.
+ It contains several methods that can be called from the UI. These methods don't do anything complicated - if there is some complex stuff that should be done, the method uses some other class to do the job. The viewmodel methods should only gather data from the viewmodel, call a method that does the job and update the viewmodel with results of the called method. Please don't put code that retrieves the data or updates records in the database, sends e-mails or does anything complicated directly in the viewmodel. You'll end with one big mess which will be difficult to maintain.

If the viewmodel derives from the `RedwoodViewModelBase`, it can override the `Init`, `Load` and `PreRender` methods. The lifecycle of the request looks like this. On the left side, you can see what's going on when the client access the page first time (the GET request). On the right side you can see what happens during the postback (when the user clicks a button).
![Redwood Page Lifecycle](http://riganti.cz/download/redwood_lifecycle.png)

You can also leverage the `Context` property that is defined in the `RedwoodViewModelBase` class. The Context has several properties and methods you can use:
+ `IsPostBack` - Determines whether the current request is postback, or whether the page is loaded for the first time.
+ `ModelState` - If you have some custom validation logic, you can report errors to the UI using this object's `AddModelError` method. Or you can use the `IsValid` property to determine whether there are some validation errors. However you can use the `FailOnInvalidViewModel` function that checks the validity itself and throws an exception if the viewmodel is not valid.
+ `Parameters` - If the page route contains some parameters, you can get them from this dictionary.
+ `Query` - Contains the querystring parameters int the URL.
+ `OwinContext` - Gives you access to the OWIN context of the current request. It's useful when you need to work with cookies etc.
+ `Redirect` and `RedirectPermanent` - Redirects the user to the specified URL. The request execution is interrupted by this call. If you put something after the Redirect call, it won't be executed.
+ `InterruptExecution` - You may use this function when you want to pass the request to the following OWIN middleware. It is used in special cases (like authentication etc.).
+ `ChangeCurrentCulture` - This function allows you to change the culture of the thread that executes the request.


## Binding directions
You may want to customize which properties are transferred from the server to client and from client to the server. You can achieve this by using the `[Bind(direction)]` attribute. The direction is an enum with the following options - `Both`, `ServerToClient`, `ClientToServer` and `None`.

> In the Redwood 0.5, this property is not applied on the client side so the client sends always the whole > viewmodel. When the `ServerToClient` or `None` is set, the value that came from the client side, is just ignored. 
> In the next versions, the property will be slightly changed. We plan to change the names to `TwoWay`, `OneWay`, `OneWayToServer` and `OneTime`. There will be also another options, like the ability to send only values that have changed during the postback. 