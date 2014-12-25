We'll publish Visual Studio extension with project and file templates soon. Until that time, you'll have to do following steps to create a Redwood page.

## Creating Simple Page
1. Create a file with the .rwhtml extension (_e.g. page.rwhtml_).
2. Create a C# class (_e.g. PageViewModel_). Use any convention you like. We recommend to put it in the ViewModels folder in your project and use the same name with *ViewModel suffix. 
3. Place this code in the .rwhtml page:
    ```HTML
    @viewModel: MyTestApp.PageViewModel, MyTestApp
    <html xmlns="http://www.w3.org/1999/xhtml">
    <head>
        <title>Hello from Redwood!</title>
    </head>
    <body>
        <!-- Place your content here -->
        
        <rw:IntegrationScripts />
    </body>
    </html>
    ```
4. Make sure that the namespace, assembly name and class name points to the ViewModel class you created in the second step.
5. Register a route in the Startup.cs file.
    ```C#

    configuration.RouteTable.Add("MyRoute", "page.rwhtml", "/Page", defaultValues: null);
    ```
    The first parameter is route name. It will be used when creating links between pages.
    The second parameter is the path to rhe rwhtml file that will handle the request.
    The third parameter is the URL pattern that determines whether the route will be used or not.
    The fourth parameter specifies default values of route parameters. The parameters in route are placed in curly braces `/products/{ProductId}`.
