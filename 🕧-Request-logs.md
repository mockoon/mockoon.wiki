## This wiki page is deprecated. Please check [this tutorial](https://mockoon.com/tutorial/incoming-requests-logs/) on the official website.

---

Starting with v1.0.0 all entering requests are logged per environment in a new tab even if no route catched them.  
It shows basic information about the request (path, method, etc) together with complete list of headers, route params, query params and body raw content.

![Capture](https://mockoon.com/assets/images/tutorials/open-request-logs.gif)

Request logs are limited to 50 per environment and are not persisted which means that they will be lost when restarting the application. 
