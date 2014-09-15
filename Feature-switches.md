One of the key features of Dolstagis.Web is the ability to make features switchable. You do this
simply by applying an attribute that implements the `IFeatureSwitch` or `IFeatureSwitchFactory`
interface to your feature as follows:

```c#
using Dolstagis.Web;
using Dolstagis.Web.FeatureSwitches;

[AppSettingsSwitchable]
namespace WebApp
{
    [AppSettingsSwitchable]
	public class HomeFeature : Feature
	{
		public HomeFeature()
		{
			AddStaticFiles("~/content");
			AddViews("~/", "views");
			AddHandler<Index>();
		}
	}
}
```

The following feature switches are included out of the box with Dolstagis.Web:

`AppSettingsSwitchable`: this turns a feature on or off depending on its corresponding setting in
the `<appSettings />` section of your web.config file. By default, the setting name will be taken
from the full class name of the feature. If this is not present or can not be parsed to a Boolean
value, the feature will be left enabled. So this would disable the above feature:

```xml
<appSettings>
    <add key="WebApp.HomeFeature" value="false" />
</appSettings>
```

The `appSettings` key and default value can be overridden:

```c#
[AppSettingsSwitchable(appSettingName: "WebApp", enableByDefault: false)]
public class HomeFeature : Feature
{
    public HomeFeature()
    {
        AddStaticFiles("~/content");
        AddViews("~/", "views");
        AddHandler<Index>();
    }
}
```

`DateTimeSwitchable`: this turns a feature on or off at a specific date and time. 


Creating a custom feature switch
--------------------------------

If the out of the box feature switches do not meet your needs, you can easily create a custom one
by creating an attribute that implements the `IFeatureSwitch` or `IFeatureSwitchBuilder` interface.

`IFeatureSwitch` is the simplest. It defines one method and one property:

 * `IsEnabledForRequest` examines an `IRequest` instance and returns true or false to indicate
    whether the feature switch is enabled or not. Examining the request allows you to define
    switches that are specific to, say, a specific user agent, or a specific IP address (so, for
    example, you could deny the feature to anyone visiting your site from TechCrunch).
 * `DependentOnRequest` returns true or false depending on whether the state of the feature switch
    takes any aspect of the request into account. If it depends on the request, this property MUST
    return true; if it doesn't, it SHOULD return false.

Note that you should keep the number of feature switches that have `DependentOnRequest` set to true
to a minimum, as each combination of features with different settings here will create a new
feature set. There is a hard limit of sixty-four such feature switches, and if you create too many
request-specific feature switches, you run the risk of running out of memory.

If your feature switch requires more advanced functionality, such as access to the feature itself,
or dependency injection of services provided by StructureMap, your attrobute should implement the
`IFeatureSwitchBuilder` interface instead. This provides you with one method, `CreateSwitch`, which
gives you access to the feature being switched and the application-level StructureMap `IContainer`
instance.

Note: you only have access to the application-level `IContainer` instance. It is not possible to
give your feature switches access to the feature-level configurations, as there is no way of
knowing which features are to be loaded until all the switches' states have been fully evaluated.
