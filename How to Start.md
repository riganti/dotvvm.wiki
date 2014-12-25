Redwood is currently somewhere between versions 0.1 and 0.2. It is a very early preview and we don't have a NuGet package yet. We'll create it when we are 100% sure about the syntax and control property names. There are still many refactorings planned so the only way today is to **grab the latest version of source code and compile it on your machine**. 
We try to do as little breaking changes in RWHTML and binding syntax however it is not always possible.

Please be patient, the first stable version is planned on February 2015.

## Instructions
1. Download the latest version of source code and open it in Visual Studio.
2. Build the Redwood.Framework project and reference the DLL in your web app.
3. Create an empty ASP.NET application project in second instance of Visual Studio, or open your existing website.
4. Create a folder called _Scripts_ and put there following files from the Redwood.Framework.BasicSamples project:
    - knockout.3.2.0.js
    - knockout.mapper.js
    - redwood.js
5. Copy the _redwood.json_ configuration from the BasicSamples project to the web app root directory.
6. Add the NuGet package Microsoft.Owin.StaticFiles.
7. In Solution Explorer, click on the project with right mouse button and choose Add / New Item. In the dialog, choose the OWIN Startup Class template.
8. Put the following code in the Configuration method:
    ```C#
    var applicationPath = System.Web.Hosting.HostingEnvironment.ApplicationPhysicalPath;
    
    RedwoodConfiguration configuration;
    app.UseRedwood(applicationPath, out configuration);
    app.UseStaticFiles(new StaticFileOptions()
    {
        FileSystem = new PhysicalFileSystem(applicationPath)
    });
    ```
9. Build the web app. It should download all missing NuGet packages and it should compile.