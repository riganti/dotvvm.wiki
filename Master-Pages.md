In most web applications, you need all pages to have common header, menu and footer. Redwood solves this by using **Master Pages**. If you are familiar with ASP.NET WebForms, the concept of master pages is exactly the same.

There is a **master page** that contains the common parts and it also defines one or more **content place holders**. 

Then there is one or more **content pages** that define one or more **contents**. These contents will be placed in the corresponding **place holders** in the master page. The content page also specifies which master page it is nested in using the directive at the top of the file.

It is not possible to make a HTTP request to the master page. It should not be registered in the _Startup.cs_. Only content pages can receive HTTP requests. You can also nest a master page to another master page and so on.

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
    <rw:IntegrationScripts />
</body>
</html>
```

You see that the master page contains normal HTML markup. There is also a place where the content from the **content page** should be placed. There is `<rw:ContentPlaceHolder />` control and it must have some unique ID. The content from the content page will be placed here. 

You can put something in the rw:ContentPlaceHolder element. If you do so, it will serve as the default content. If the content page does not specify content for this **ContentPlaceHolder**, the default content will be used.


## How the Content Page looks like
```HTML
@viewModel: MyTestApp.MyContentPageViewModel, MyTestApp
@masterPage: masterpage.rwhtml

<rw:Content ContentPlaceHolderID="MainContent">
    <h1>My Home Page</h1>
    <p>Lorem ipsum ... </p>
    ...
</rw:Content>
```

You can see that we have `@viewModel` directive which we had in the previous chapter, but we also have `@masterPage` directive which specifies the master page that will be used.

The content page can contain one or more `<rw:Content>...</rw:Content>` controls, nothing else. Each **Content** control must specify the **ContentPlaceHolderID** which is the **ID** of the **ContentPlaceHolder** control in the master page.