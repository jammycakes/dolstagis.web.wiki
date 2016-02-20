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

## Route syntax

Route definitions follow a simple syntax, based on the path to the route. The route may begin
with a slash (`/`) or an application-relative prefix (`~/`); these are ignored, so the following
route definitions are all equivalent:

```c#
    [Route("user/{name}")]
    [Route("/user/{name}")]
    [Route("~/user/{name}")]
```

Parts of the path in braces are route parameters. These consist of the parameter name, optionally
followed by a character to indicate what the parameter is to match.

 * `?` indicates that the parameter is optional: it will match the next part of the path, if present.
 * `+` indicates that the parameter is required and greedy: it will match the whole of the rest of the path.
 * `*` indicates that the parameter is optional and greedy: it will match the whole of the rest of the path.

So for example:

| Route specification | Path to be matched           | Result                    |
|---------------------|------------------------------|---------------------------|
| `/user/{name}`      | `/user`                      | *Will not match*          |
|                     | `/user/coriolanus`           | name = "coriolanus"       |
|                     | `/user/coriolanus/carpathia` | *Will not match*          |
| `/user/{name?}`     | `/user`                      | name = (default value)    |
|                     | `/user/rayford`              | name = "rayford"          |
|                     | `/user/rayford/everdeen`     | *Will not match*          |
| `/user/{name+}`     | `/user`                      | *Will not match*          |
|                     | `/user/caesar`               | name = "caesar"           |
|                     | `/user/caesar/stonagal`      | name = "caesar/stonagal"  |
| `/user/{name*}`     | `/user`                      | name = (default value)    |
|                     | `/user/hattie`               | name = "hattie"           |
|                     | `/user/hattie/trinkett`      | name = "hattie/trinkett"  |

There are a couple of other rules to bear in mind when defining routes. First, there can only be one greedy parameter in a route (whether required or optional), and it must occur at the end. Second, optional parameters (whether greedy or otherwise) can only be followed by other optional parameters. So for example, the following routes are valid:

    /user/{forename?}/{surname?}
    /user/{forename}/{surname+}
    /user/{forename?}/{surname*}

Whereas the following routes are not:

    /user/{forename?}/{surname}
    /user/{forename+}/{surname?}
    /user/{name*}/profile

