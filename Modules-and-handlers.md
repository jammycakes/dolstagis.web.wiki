Modules are at the very heart of a Dolstagis.Web application.
Each module encapsulates a feature within your application, and
consists of definitions of:

 * Routes and handlers
 * Static file and template locations
 * IOC container bindings.

This approach will allow us to implement features such as A/B
testing, feature switches, and degradation under load, very easily.
In most other MVC frameworks, these have to be added on with
additional code; Dolstagis.Web will have these built into the framework
at a very fundamental level.

A module is a class that is derived from `Dolstagis.Web.Module`:

```c#
using Dolstagis.Web;

namespace WebApp
{
	public class HomeModule : Module
	{
		public HomeModule()
		{
			AddStaticFiles("~/content");
			AddViews("~/", "views");
			AddHandler<Index>();
		}
	}
}
```

Handlers are classes that handle individual requests. These are derived
from `Dolstagis.Web.Handler`; each handles `GET`, `POST`, `PUT`, `DELETE`,
`OPTIONS` or `PATCH` requests for a single route:

```c#
using Dolstagis.Web;

namespace WebApp
{
    [Route("/user/{name}")]
    public class Index : Handler
    {
        public object Get(string name)
        {
            return View("~/hello.nustache", new { Message = "Hello " + name });
        }
    }
}
```