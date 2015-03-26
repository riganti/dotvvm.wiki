The page content is defined in files with RWHTML extension. Basically RWHTML is HTML that contains Redwood controls. You can recognize Redwood control easily because it has custom tag prefix (e.g. <rw:Button />). The prefixes are configured in the redwood.json file. If you want to use some third party controls, you'll have to register them in this file and set a prefix to be able to use them.

## Creating Simple Page
1. In Visual Studio, right-click the project in the Solution Explorer window and select Add / New Item. 
2. In the dialog, select Redwood Page and enter the name. The RWHTML file will be crated and added to your project.
3. Click Add / New Item again and this time select Redwood C# ViewModel and enter the name. 
We recommend to give the viewmodel the same name as the page and add the "ViewModel" suffix (e.g. default.rwhtml and DefaultViewModel). Also, it may be a good idea to put views in the Views folder and the viewmodels to the ViewModels folder in your project, but technically you can put the files wherever you want.

## Example RWHTML
The page.rwhtml page looks like this:

    ```HTML
    @viewModel MyTestApp.PageViewModel, MyTestApp
    <html xmlns="http://www.w3.org/1999/xhtml">
    <head>
        <title>Hello from Redwood!</title>
    </head>
    <body>
        <!-- Place your content here -->
        
    </body>
    </html>
    ```

Make sure that the namespace, assembly name and class name points to the ViewModel class you created in the second step. To be really sure, you can delete the content after the @viewmodel and write it by yourself - the IntelliSense will help you with picking the correct type.


## Routing
To make things work, you'll also need to register the entry in the route table. Open the Startup.cs file and add this line after the last route registration.


    ```C#

    configuration.RouteTable.Add("MyRoute", "page.rwhtml", "/Page", defaultValues: null);
    ```


    The first parameter is route name. You'll need it when you want to generate a hyperlink that targets the specified page.
    The second parameter is the path to the rwhtml file that will handle the request. If the file is in the Views folder, the value will be "Views/page.rwhtml". 
    The third parameter is the URL pattern that determines whether the route will be used or not.
    The fourth parameter specifies default values of route parameters. The parameters in route are placed in curly braces `/products/{ProductId}`. The default value will be used when nothing was passed on that place in the URL.
