When CORS setting is enabled Mockoon will respond with the following headers and status 200 to [CORS preflight OPTIONS requests](https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request) which are not catched by a route:

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET,POST,PUT,PATCH,DELETE,HEAD,OPTIONS
Access-Control-Allow-Headers: Content-Type, Origin, Accept, Authorization, Content-Length, X-Requested-With
```

If you define an OPTIONS route you must define CORS headers manually for this route.
