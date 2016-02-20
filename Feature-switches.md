One of the key features of Dolstagis.Web is the ability to make features switchable. You do this
simply by specifying a condition using the `Active` option in your feature configuration. For example,
this feature will only be active when the HTTP connection is secure:

```c#
using Dolstagis.Web;

namespace WebApp
{
    public class HomeFeature : Feature
    {
        public HomeFeature()
        {
            Activate.When(req => req.IsSecure);

            /* snip */
        }
    }
}
```