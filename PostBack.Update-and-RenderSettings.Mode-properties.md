## PostBack.Update property
Do you know ```<asp:UpdatePanel>``` control is ASP.NET WebForms? It allowed us to replace part of the page with dynamic content on postback. We have something similar in Redwood. It is not a control, it is a property you can apply to almost any element!

```HTML
<div PostBack.Update="true">
...
</div>
```

When **PostBack.Update** is specified, the HTML of the control is sent to the client on postback and the page is updated. You'll need to use this property when you use server-side rendering.


## Server-side Rendering
Most controls allow to use the **RenderSettings.Mode** property. There are two possible values of the property - **Client** (default) and **Server**.

In the **Client** mode, the bindings are translated to the Knockout expressions and all the magic is done on the client.

In the **Server** mode the bindings are evaluated on the server and the output HTML does not contain any Knockout stuff. You'll need this mode for sites that must be optimized for search engines (e-shops, blogs, magazines etc.). 

Please note that even if you use Server mode for everything, the application won't be fully functional then the client has the javascript disabled. The page content can be displayed without javascript when the whole page renders in the server mode. But even in the server mode, you won't be able to do a postback without javascript.