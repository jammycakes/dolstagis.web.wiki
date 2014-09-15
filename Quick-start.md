_Note: these instructions apply to version 0.2.0 of the Dolstagis.Web framework, which has not yet been released to NuGet._

Create a new empty web project then add references to the following packages:

 * Dolstagis.Web
 * Dolstagis.Web.Aspnet
 * Dolstagis.Web.Nustache

Add a file to your project called `DolstagisConfiguration` with the following contents:

```c#
using Dolstagis.Web.Aspnet;

namespace WebApp
{
    public class DolstagisConfiguration : IConfigurator
    {
        public void Configure(Dolstagis.Web.Application application)
        {
            application.ScanForFeatures();
        }
    }
}
```

Add a handler to your project, this is derived from `Dolstagis.Web.Handler` and performs
a role similar to classic MVC controllers:

```c#
using Dolstagis.Web;

namespace WebApp
{
    [Route("/")]
    public class Index : Handler
    {
        public object Get()
        {
            return View("~/hello.nustache", new { Message = "Hello from Nustache" });
        }
    }
}
```

Add a feature to your project, this is derived from `Dolstagis.Web.Feature` and defines
the handlers, static files and view template locations that it uses:

```c#
using Dolstagis.Web;

namespace WebApp
{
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

In this example, static files will be served up from a folder called "content"
and views will be placed in a folder called "views". Dolstagis.Web uses Nustache
as its view engine; support for other view engines is planned.

Each feature includes a StructureMap `Registry` where you can declare your
dependencies for injection. See the source code for examples on how to do this.
Dolstagis.Web also uses StructureMap to create your handlers, so you can
inject dependencies into these as required.
