Body with type `application/json` supports templating. It's based on Dummy JSON which offers a [wide range of helpers](https://github.com/webroo/dummy-json#available-helpers): 
`repeat`, `int`, `date`, `title`, `firstname`, `company`, `latitude`, etc.
Check their documentation for more information on how to use them.

I added some more helpers: 

- `array 'item1' 'item2' 'item3'`: create an array from items (to be used in the next helpers oneOf, someOf).  
- `oneOf (array 'item1' 'item2' 'item3')`: select a random item in the array passed in parameters.  
- `someOf (array 'item1' 'item2' 'item3') x y`: select x to y random items in the array passed in parameters.  
- `#switch ... #case ... #default`: select content depending on a variable, like a normal switch :) (see example below).  

Mockoon also supports the following template helpers which are directly linked to the request:

- `body 'path' 'default value'`: get a path from a request body JSON. Path has the following form: **key.0.key.5.key** (syntax is based on [NPM `object-path` package](https://github.com/mariocasciaro/object-path)). This helper will only look for the property in the body if the request has the `application/json` `Content-Type`, otherwise the default value will be shown.  
- `urlParam 'paramName1'`: get a param from the URL **/:paramName1/:paramName2**.  
- `queryParam 'param1' 'default value'`: get a param from the query string **?param1=xxx&param2=yyy** or a default value if param is not present. Supports query param arrays like `?array=one&array=two` which will output `one,two`.  
- `header 'Header-Name' 'default value'`: get content from any request header or a default value if header is not present.  
- `hostname`: get request hostname.  
- `ip`: get request IP address.  
- `method `: get request method (GET, PUT, POST, etc.). 

This allows you to write following type of content:
 
```json
Declared route: GET /user/:id

Body:
{
  "userId": "{{urlParam 'id'}}",
  "name": "{{queryParam 'name' 'John'}}",
  "lang": "{{{header 'Accept-Language' 'en'}}}",
  "elementTitle": "{{body 'elements.0.title' 'default'}}",
  "ip": "{{ip}}",
  "method": "{{method}}",
  "hostname": "{{hostname}}",
  "friends": [
    {{#repeat 2}}
    {
      "id": {{@index}},
      "name": "{{firstName}} {{lastName}}"
    }
    {{/repeat}}
  ], 
  "oneItem": "{{oneOf (array 'item1' 'item2' 'item3')}}", 
  "someItems": "{{someOf (array 'item1' 'item2' 'item3') 1 2}}",
  "userName": 
    {{#switch (urlParam 'id')}}
        {{#case "1"}}"John"{{/case}}
        {{#case "2"}}"Jack"{{/case}}
        {{#default}}"Peter"{{/default}}
    {{/switch}}
}
```

Result: 

```json
Request: 
GET /user/123456?name=john
Accept-Language: fr-FR,fr;q=0.9,en-US;q=0.8,en;q=0.7
Body:
{
  "element": [{"title": "My title"}]
}


Response:
{
  "userId": "5",
  "name": "john",
  "lang": "fr-FR,fr;q=0.9,en-US;q=0.8,en;q=0.7",
  "elementTitle": "My title",
  "ip": "::1",
  "method": "GET",
  "hostname": "localhost",
  "friends": [
    {
      "id": 0,
      "name": "Stephen Bradbury"
    },
    {
      "id": 1,
      "name": "Warren Caffey"
    }
  ],
  "oneItem":"item1",
  "someItems":"item2",
  "userName":"John"
}
```

Please note the triple curly braces used for the header in order to avoid escaping of special characters like '='.
