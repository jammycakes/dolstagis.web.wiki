Features are at the very heart of a Dolstagis.Web application.
Each feature encapsulates a feature within your application, and
consists of definitions of:

 * Routes and handlers
 * Static file and template locations
 * IOC container bindings.

This approach will allow us to implement features such as A/B
testing, feature switches, and degradation under load, very easily.
In most other MVC frameworks, these have to be added on with
additional code; Dolstagis.Web will have these built into the framework
at a very fundamental level.

A feature is a class that is derived from `Dolstagis.Web.Feature`:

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

Features also handle configuration of the IOC container. Dolstagis.Web uses
StructureMap for dependency injection, and includes a StructureMap `Registry`
class which you can configure like so:

```c#
public HomeFeature()
{
    Services.For<IUserManager>().Use<UserManager>();
}
```

Features are auto-discovered at load time. The order in which they are loaded
is non-deterministic.

## Handlers

Handlers are classes that handle individual requests, much like Controllers
in ASP.NET MVC. These are derived from `Dolstagis.Web.Handler`; each handles
`GET`, `POST`, `PUT`, `DELETE`, `OPTIONS` or `PATCH` requests for a single
route:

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

Note that you can only have one route per handler. This is by design: it
encourages you to stick more closely to the Single Responsibility Principle.
MVC controllers that handle numerous different actions very often require
you to inject several dependencies with every request that end up not being
used, and just wasting memory and CPU time, as well as being harder to
maintain.

Handlers are automatically created using StructureMap, so you can inject any
dependencies that you declared in your features like so:

```c#
using Dolstagis.Web;

namespace WebApp
{
    [Route("/user/{name}")]
    public class Index : Handler
    {
        private IUserManager _userManager;

        public Index(IUserManager userManager)
        {
            _userManager = userManager;
        }

        public object Get(string name)
        {
            var user = _userManager.GetUser(name);
            return View("~/hello.nustache", new { Message = "Hello " + user.FullName });
        }
    }
}
```

Handlers usually return a result type derived from `ResultBase`: there are several
of these, each of which has some helper methods:

 * `View`: returns a `ViewResult`: a view engine renders a template based on
   your model.
 * `Json`: returns a `JsonResult`: your model will be serialised as JSON with
   a content type of application/json.
 * `Static`: returns a `StaticResult`: the contents of a static file defined
   in your feature.
