In most web applications, you need all pages to have common header, menu and footer. Redwood solves this by using **Master Pages**. If you are familiar with ASP.NET WebForms, the concept of master pages is the same.

There is a **master page** that contains the common parts and it also defines one or more **content place holders**. 

Then, there is one or more **content pages** that define one or more **contents**. These contents will be placed in the corresponding **place holders** in the master page. The content page also specifies which master page it is nested in using the `@masterPage` directive at the top of the file.

It is not possible to make a HTTP request to the master page, therefore should not be registered in the _Startup.cs_. Only content pages can receive HTTP requests. You can also nest a master page to another master page and so on. Also note that the master page doesn't specify the `@viewmodel` directive. The viewmodel is always specified in the content page.

You can create a master page when you select _Redwood Master Page_ in the Add / New Item dialog.

## How the Master Page looks like
```HTML
<html xmlns="http://www.w3.org/1999/xhtml">
<head>...</head>
<body>
    <div class="container">
        <div class="row">
            <div class="col-xs-3 well">
                <!-- Menu is always the same -->
                <ul>
                    <li>First menu item</li>
                    <li>Second menu item</li>
                    <li>Third menu item</li>
                </ul>
            </div>

            <div class="col-xs-9">
                <!-- Dynamic content goes here -->
                <rw:ContentPlaceHolder ID="MainContent" />
            </div>
        </div>
    </div>
</body>
</html>
```

You can see that the master page contains normal HTML markup. Next, there is a place where the content from the **content page** will be placed. This is the `<rw:ContentPlaceHolder />` control.  You have to give it some unique ID. When the user navigates to the content page, the content from the page will be placed inside the ContentPlaceHolder. 

You can put some content in the rw:ContentPlaceHolder element. If you do so, it will serve as the default content. If you don't specify the content for this **ContentPlaceHolder** in the content page, the default content would be used.


## How the Content Page looks like
```HTML
@viewModel MyTestApp.MyContentPageViewModel, MyTestApp
@masterPage masterpage.rwhtml

<rw:Content ContentPlaceHolderID="MainContent">
    <h1>My Home Page</h1>
    <p>Lorem ipsum ... </p>
    ...
</rw:Content>
```

You can create the content page in the Add / New Item dialog window when you select the _Redwood Content Page_ template.

You can see that we have `@viewModel` directive which we had in the previous chapter, but we also have `@masterPage` directive which specifies the master page that will be used. Again, the IntelliSense will help you to pick correct viewmodel type and file, so don't worry to delete the default values and provide your own ones.

The content page can contain one or more `<rw:Content>...</rw:Content>` controls, nothing else. Each **Content** control must specify the **ContentPlaceHolderID** which is the **ID** of the **ContentPlaceHolder** control in the master page. Currently we have no IntelliSense for that, but it is planned for the next version of the Visual Studio Extension.