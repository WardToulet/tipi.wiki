# Endpoint

In tipi endpoints are a collection of routing rules and bussinesslogic
that need to be accessed using HTTP. These collections are convieniently grouped
in an es module.

## Exports

There are a few required exports for a es module
to be considered a valid tipi endpoint.

If you see an endpoint that is missing one or more of these or contains
other exports it is likely that [preload](/Preload.md) was used
to add or modify to the module and make it complient.

### path

This is a string or array of strings (`string | string[]`) that defines the
path(s) relative to the root of the application where this endpoint can be
accessed from. If multiple paths are given in an array this endpoint is available
on each of the given endoints

In the path defenition you can allow for variables in the path defention by
prefixing them with an `@` (ex: `/users/@id`)

There are some constraints

- The path must start with a `/` (if it ends with one it will get ignored)
- If multiple paths are exported (as an array) and they include variables they
  must all contain the same variables
  (ex: `/user/@id/@name` and `/member/@uuid/@name` are invalid)

### method

This is the HTTP method a client has to use to reach this endpoint

### handle

This is the function that will handle the bussinesslogic for the endpoint.
It takes `Request` as a parameter an is generic over the types
of the `PathVariables`, `Queryvariables`, `RequestBody` and `ResponseBody`
(the first of these three are contained in the request object)
this is exported as the generic `HandleFunc`.

### middleware (optional)

These are an array of functions that like the `handle` function take a request
as a parameter but also return a request. They can be used to cancel the handling
of the request (by throwing an HTTPError) or add to the `context` member of
the request to expose data to other middleware and the handle function.

### decodeURLParameters (optional)

A function which takes a path (string) and returns the type expected by the handlerFunc.
If it fails to decode it throws an `HTTPError` witch can be forwared to the client.

### decodeQueryParameters (optional)

A function which takes a string and returns the type expected by the handlerFunc.
If it fails to decode it throws an `HTTPError` witch can be forwared to the client.

### decodeRequestBody (optional)

A function that takes the headers and raw body of a request and returns the body
typed like specified in the `Handle` function.
If it fails to decode it throws an `HTTPError` witch can be forwared to the client.

### encodeResponseBody (optional)

This function gets the output of the `Handle` function and converts it into a
string to be used as the body. It returns this body and the headers it needs to set
(currently only `content-type`).

## Example

```ts
export path = '/hello/@name';
export method = 'GET';

class URLParamerers {
    readonly name: string;

    constructor(name: string) {
        this.name = name;
    }
}

export decodeURLParameters = (path: string): URLParamerers => {
   const name = path.split('/')[2];
   if(!name) {
       throw new HTTPError({
            status: 400,
       })
   }
   return new URLParamerers(name);
}

export handle: HandleFunc<undefined, undefined, undefined, string> = async (req) => {
    return `Hello ${req.urlParameters.name}`;
}
```
