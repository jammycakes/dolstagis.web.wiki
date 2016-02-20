## Specifying routes

There are two ways of routing to a controller in Dolstagis.Web.

### Attribute-based routing

Attribute-based routing is convenient because it allows you to define your routes on the
controllers where they are used. You simply attach a `[Route]` attribute to your controller
and instruct your feature to scan for all routes in its assembly. So your controller might
look like this:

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

For attribute-based routing, you must also instruct your feature to scan for controllers:

```c#
            Route.AllControllersInAssembly();
```

### Feature-based routing

Feature-based routing is less maintainable than attribute-based routing, because routes are
defined separately from the controllers where they are used. However, feature-based routes
do lend themselves to faster startup times, especially in large assemblies with a lot of
classes, and they also permit fine-grained control over which features are managed by which
switches. You do not need a `[Route]` attribute on controllers which are configured in the
feature configuration.

Simply configure the route in your feature's constructor like this:

```c#
            Route.From("/user/{name}").To.Controller<UserController>();
```

