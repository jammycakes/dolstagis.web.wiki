Features are at the very heart of a Dolstagis.Web application. Each feature encapsulates a
unit of functionality within your application, and consists of definitions of:

 * Routes and controllers
 * Static file and template locations
 * IOC container bindings.

This approach will allow us to implement features such as A/B testing, feature switches,
and degradation under load, very easily. In most other MVC frameworks, these have to be
added on with additional code; Dolstagis.Web will have these built into the framework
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
            /*
             * This configures the feature switch. In this case, the feature is set to
             * go live on the first of May.
             */
            Active.When(req => DateTime.UtcNow >= new DateTime(2016, 5, 1));

            /*
             * This provides a text description for the feature. It is optional.
             */
            Description("The home page and static content.");

            /*
             * This configures the IOC container.
             */
            Container.Is<StructureMapContainer>()
                .Setup.Application.Bindings(bind => {
                    bind.From<ISessionStore>().Only().To<InMemorySessionStore>().Managed();
                });

            /*
             * This defines routes to controllers and static files.
             */
            Route.From("~/{language?}").To.Controller<Index>();
            Route.From("~/content").To.StaticFiles.FromWebApplication("~/content");

            /*
             * This defines the locations of view templates.
             */
            Views("~/views").FromWebApplication("~/views");
        }
    }
}
```

Features are auto-discovered at load time. There are two factors that determine
the order in which they are loaded, and their precedence.

First of all, switchable features always take precedence over non-switchable features.
Aside from that, you can specify a priority:

```c#
            Priority(10);
```

The default priority is zero. Negative values are permitted for low priority features.
Aside from switching and priority, the order in which features are loaded is non-deterministic.

## Controllers

Controllers are classes that handle individual requests, much like Controllers
in ASP.NET MVC or WebAPI. However, unlike most other MVC frameworks, controllers
are POCOs and do not need to derive from a specific base class.

Each controller handles a single route, and contains a single set of methods
corresponding to the HTTP `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS` or `PATCH`
requests that it has to handle:

```c#
using Dolstagis.Web;

namespace WebApp
{
    [Route("/user/{name}")]
    public class Index
    {
        public object Get(string name)
        {
            return "Hello " + name;
        }
    }
}
```

Note that you can only have one set of HTTP method actions per controller. This is by design,
and there is a good reason for it: it encourages you to stick to the Single Responsibility
Principle. It also keeps the number of dependencies that your controller requires to a
minimum. It is very common in ASP.NET MVC to see a controller with dozens of actions and
dozens of dependencies, yet each action only uses one or two of the dependencies that it
requires. This is a wasteful load on your IOC container which is something that Dolstagis.Web
is designed to discourage.

Unfortunately it is not yet possible to have different controllers handling different HTTP
methods for the same route. There are no plans at present to add this functionality, but it may
be added at a future date if there's sufficient demand (and someone sends me a pull request).

Controllers are automatically created by your IOC container, so you can inject any
dependencies that you declared in your features like so:

```c#
using Dolstagis.Web;

namespace WebApp
{
    [Route("/user/{name}")]
    public class Index
    {
        private IUserManager _userManager;

        public Index(IUserManager userManager)
        {
            _userManager = userManager;
        }

        public object Get(string name)
        {
            var user = _userManager.GetUser(name);
            return new ViewResult("~/hello.nustache", new { Message = "Hello " + user.FullName });
        }
    }
}
```
