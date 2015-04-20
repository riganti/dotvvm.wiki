Redwood is currently in version 0.5. It is an early preview and we don't have a NuGet package yet. We'll create it soon. We'll try to do as little breaking changes in RWHTML and binding syntax however it is not always possible. Until version 1.0, the API is not considered as 100% stable.

## Instructions

> In Visual Studio 2015 CTP 6 the installation sometimes complains about the "Nuget for Visual Studio 2015" dependency. In the Tools / Extensions and Updates, try to update the extension called "Nuget for Visual Studio 2015" to the latest version, or you can try to uninstall it and install it again. Then the Redwood will be able to install. It seems like a bug in CTP 6.

1. Install the **[Redwood Visual Studio Extension](http://riganti.cz/download/Redwood.VS2015Extension_v0.5.zip)**. It supports **Visual Studio 2015**.
2. Create a new project. In the Visual C# / Web category, you should see **ASP.NET Redwood Project**. If you don't, please make sure you have selected .NET Framework 4.5.1 or higher.
3. Visual Studio will create a new project with the following files:
    + **redwood.json** - this file contains a configuration of the application. In this file you can register third-party controls etc. This file also contains the security keys that are used to protect the viewmodel. The keys are generated when the project is created. Do not copy these keys into another project - it can make you app vulnerable.
    + **Startup.cs** - this is an OWIN startup class where the Redwood is initialized and where we define the routing rules.
    + **Views/default.rwhtml** - the RWHTML markup file that defines the page content.
    + **ViewModels/DefaultViewModel.cs** - a viewmodel that belongs to the default.rwhtml file.
