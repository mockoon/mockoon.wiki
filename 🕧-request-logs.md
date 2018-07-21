Starting with v1.0.0 all requests are logged per environment in a new tab even if no route catched them.  
It show basic infos about the request (path, method, etc) together with complete list of headers, route and query params and body raw content.

Request logs are limited to 50 per environment and not persisted on the disk which means that they will be lost when restarting the application. 
