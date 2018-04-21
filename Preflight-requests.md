By default Mockoon will always respond with the following headers and status 200 to [CORS preflight request](https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request):

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET,POST,PUT,PATCH,DELETE,HEAD,OPTIONS
Access-Control-Allow-Headers: Content-Type, Origin, Accept, Authorization, Content-Length, X-Requested-With
```

If you provide any of these headers in a specific route configuration they will be overridden for this route only.