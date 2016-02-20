You can return anything you like from a controller. Dolstagis.Web will automatically figure out
the best course of action to take.

## IResult instances

If you want to retain full control over what happens with your result, return an instance of the
`IResult` interface. Dolstagis.Web provides a number of these out of the box. The ones you are most
likely to find useful are:

 * `ContentResult`: outputs a raw string to the browser as-is.
 * `JsonResult`: serialises a model as JSON.
 * `RedirectResult`: redirects to another URL.
 * `ResourceResult`: renders a resource, such as a static file.
 * `ViewResult`: renders the result using a specified view.
 * `XmlResult`: serialises a model (or XML-ish such as `XDocument`) as XML, optionally applying an XSLT
   stylesheet if one is specified.

There are also a couple of other options that are intended primarily for Dolstagis.Web internal use,
`StatusResult` and `ExceptionResult`. Since there are other, more advisable ways of achieving the same
result, their use is not recommended in your own code.

## Status codes, exceptions, and null.

Dolstagis.Web provides a class, `Status`, which defines instances of all the available HTTP status codes.
If you return one of these, it will render the default page for that status, if one has been defined.
Some status codes (such as `204 No Content`) should not send a body; in these cases, Dolstagis.Web will
only send a set of headers.

If you return null from a controller, a `404 Not Found` result will be sent to the browser.

