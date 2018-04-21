Body with type `application/json` supports templating. It's based on Dummy JSON which offers a [wide range of helpers](https://github.com/webroo/dummy-json#available-helpers): 
`repeat`, `int`, `date`, `title`, `firstname`, `company`, `latitude`, etc.
Check their documentation for more information on how to use them.

Mockoon also supports the following template helpers which are directly linked to the request:

`urlParam 'paramName1'`: get a param from the URL **/:paramName1/:paramName2**  
`queryParam 'param1'`: get a param from the query string **?param1=xxx&param2=yyy**  
`header 'Header-Name'`: get content from any request header  
`hostname`: get request hostname  
`ip`: get request IP address  
`method `: get request method (GET, PUT, POST, etc.) 