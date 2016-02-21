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

When reporting an error code to the browser (`4xx` or `5xx`), it is recommended that you throw an exception
rather than returning a status code. This is because there is a common interception mechanism for logging
exceptions which is not triggered when status results are returned directly. The `Status` instances for
HTTP error statuses have a method, `CreateException()`, which creates an exception that you can throw in
your controller:

    // throws an HTTP 451 status code
    throw Status.NotAvailableForLegalReasons.CreateException();

## String or StringBuilder

By default, these are rendered as plain text, with a MIME type of `text/plain`, encoded in UTF-8.

## XML-ish

By default, anything XML-ish (`XDocument`, `XmlDocument`) will be rendered as XML, with a MIME type of `application/xml`, encoded in UTF-8.

## Plain Old CLR Objects (POCOs)

If you return a POCO from your controller, Dolstagis.Web will do some content negotiation to figure out
how to handle it. This is based on the `Accept:` HTTP header sent by the client; the best matching
format will be chosen. Content will be returned as UTF-8.

By default, Dolstagis.Web will serialise your object as XML or JSON if either of these is specified, otherwise
it will fall back to plain text using the default implementation of `.ToString()`.

## Async support

Dolstagis.Web supports asynchronous controller actions:

```c#
public async Task<object> Get(string name)
{
    return await _userService.GetUserAsync(name);
}
```

These will automatically be awaited.