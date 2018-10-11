Starting with v1.0.0 all entering requests are logged per environment in a new tab even if no route catched them.  
It shows basic information about the request (path, method, etc) together with complete list of headers, route params, query params and body raw content.

![Capture](https://github.com/255kb/mockoon/raw/master/images/wiki/request_logs.jpg)

Request logs are limited to 50 per environment and are not persisted which means that they will be lost when restarting the application. 
