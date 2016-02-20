Adding static content is easy. Just declare a route to it in your feature configuration file:

    Route.From("/static").To.StaticFiles.FromDirectory(@"c:\StaticFiles");

If you're hosting your application in IIS using the Dolstagis.Web.Aspnet NuGet package, you can specify a path to your resources relative to your application root:

    Route.From("/static").To.StaticFiles.FromWebApplication("~/static");

You can also route to embedded resources in an assembly:

    Route.From("/static").To.StaticFiles.FromAssemblyResourcesRelativeTo<SomeClass>();

Specifying a route to a source of static files implicitly routes all sub-paths from that route as well. So for example, in the first example above, this route:

    /static/js/angular.js

would be served up from this directory:

    c:\static\js\angular.js

And so on.