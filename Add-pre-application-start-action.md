Pre-application start actions are methods which execute before your application main method is called.
In general these methods are run in order to perform `AppDomain` level pre execution preparation. Specifically in `Saturn72.Core` we use this logic block in order to load all plugins into the `AppDomain` to make them visible to our runtime.

We use `PreApplicationStartMethodAttribute` which is part of `System.Web` namespace to decorate all classes contains the method to be execute as part of the pre-app start stage.
While you gain this behavior for free when running in web application, in stand alone executable we need to trigger this behavior manually. At the very first stage of the `EngineContext.Initilaize()` scope we scan the `AppDomain` for all classes decorated with `PreApplicationStartMethodAttribute` and run the required method.

**Important note:** in non-web applications the search for `PreApplicationStartMethodAttribute decorated methods is done in `AppDomain` scope only, so you need to add reference to the assembly contains the class and that it was loaded to your `AppDomain` before the the call for `EngineContext.Initialize(...)` method call

See: https://msdn.microsoft.com/en-us/library/system.web.preapplicationstartmethodattribute%28v=vs.110%29.aspx

Code example:
```
[assembly: PreApplicationStartMethod(typeof (AreaManager), "Initialize")]
namespace Saturn72.Web.Framework.Plugins
{
    public class AreaManager
    {
        public static void Initialize()
        {
            var areaSettings = AreaSettings.LoadStartupSettings();
            PluginManager.InitializeWithParameters(areaSettings.MainAreaFolder, areaSettings.ShadowCopyFolder,
                areaSettings.ClearAreasDirectoryOnStartup);
        }
    }
}
```