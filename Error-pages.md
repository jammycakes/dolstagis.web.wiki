By default, Dolstagis will render a basic page when an error occurs. If this is
not quite what you want, you can easily customise your own.

Just register a folder of views with a virtual path of `~/errors` and create
views within this folder for whichever custom errors you wish to show. You can
use whichever view engines you have registered for your application, whether
Nustache, Spark, Razor or something else of your own invention.

So for example, to create your own custom 404 error page, you would include
a line such as this in your feature's constructor:

```c#
this.AddViews("~/errors");
```

and then create a file in your `errors` folder called `404.mustache` or
`404.cshtml` or `404.spark` or whatever. If you haven't defined a view
for your specific error code, Dolstagis will look for one called `default`
and use that instead.

The error handler will pass the exception that was thrown (wrapping it in
an `HttpStatusException` if necessary) to your view engine as the Model.
So for example, you may have a view called `default.mustache` that looks
like this:

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title>{{ Model.Status.Code }} {{ Model.Status.Description }}</title>
</head>
<body>
    <h1>{{ Model.Status.Description }}</h1>

    <p>{{ Model.Status.Message }}</p>
</body>
</html>
```
