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

Add a feature to your project:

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

## A quick explanation

Every Dolstagis.Web application has, at the very minimum, three essential components:

 * One or more features
 * One or more controllers
 * An IOC container

Web applications will also want to introduce other components, such as:

 * Views
 * Static content
 * Custom error pages

### Features

A feature is a grouping of functionality in Dolstagis.Web.

Features are derived from `Dolstagis.Web.Feature` and wire up your controllers, configure
your IOC container, and provide various other configuration capabilities. To this end they
provide a fluent interface that allows them to be configured in the constructor.

### Controllers

A controller is a class that responds to an individual web request. Controllers are POCOs:
they do not have to derive from any base class. They just have to define methods for each
HTTP method to which they wish to respond (GET, POST, PUT, DELETE, OPTIONS etc) and a route.

There are two ways of specifying a route to a controller. One is to define a route to it in
your feature:

```c#
            Route.From("/").To.Controller<Index>();
```

Or alternatively, you can annotate it with the `[Route]` attribute as shown above. In the
latter case, you must then configure your feature to scan its assembly for all routes
bearing this attribute:

```c#
            Route.AllControllersInAssembly();
```

Routes can include parameters:

```c#
using Dolstagis.Web;

namespace WebApp
{
    [Route("/{language?}")]
    public class Index
    {
        public object Get(string language = null)
        {
            switch(language?.ToLowerInvariant()) {
                case "de":
                    return "Guten Tag, die ganze Welt";
                case "gd":
                    return "Ceud Mìle Fàilte";
                case "en":
                default:
                    return "Hello world";
            }
        }
    }
}
```

Note that each controller can only handle requests for a single route. This is a deliberate
design decision: it keeps your controllers lightweight.

### IOC container

The original version of Dolstagis.Web included a hard-coded dependency on StructureMap.
As of version 0.4.0, however, Dolstagis.Web adopts a "Bring Your Own IOC Container" approach.
StructureMap is currently the only IOC container supported, but it should be possible to write
providers for other IOC containers as needed.

To specify an IOC container, you must do two things:

 1. Reference the NuGet package for the Dolstagis.Web IOC container provider that you
    wish to use (in this case, Dolstagis.Web.StructureMap);
 2. Specify the container in at least one non-switchable feature.

The fluent configuration interface allows you to configure the IOC container to specify your
own services.