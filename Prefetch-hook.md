The prefetch hook is executed before any request is made to the target.
It is designed to allow the plugin to alter the libwhisker hash before
the request.

In normal execution, the prefetch hook should not report vulnerabilities.

```
prefetch_method(mark, parameters, request, result);

hashref mark

hashref parameters

hashref request

hashref result
```