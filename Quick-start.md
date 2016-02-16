_Note: these instructions apply to version 0.4.0 of the Dolstagis.Web framework, which has not yet been released to NuGet._

## Your first "Hello World" Dolstagis application

Create a new empty web project then add references to the following packages:

 * Dolstagis.Web
 * Dolstagis.Web.Aspnet
 * Dolstagis.Web.StructureMap

Add a controller to your project:

```c#
namespace WebApp
{
    [Route("/")]
    public class Index
    {
        public object Get()
        {
            return "Hello world";
        }
    }
}
```

Add a feature to your project, this is derived from `Dolstagis.Web.Feature` and wires up
your controllers, configures your IOC container, and provides various other configuration
capabilities:

```c#
using Dolstagis.Web;
using Dolstagis.Web.StructureMap;

namespace WebApp
{
    public class HomeFeature : Feature
    {
        public HomeFeature()
        {
            Container.Is<StructureMapContainer>();
            Route.AllControllersInAssembly();
        }
    }
}
```

