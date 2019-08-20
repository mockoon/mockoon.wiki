Mockoon uses ExpressJS behind the scene which does not allow to directly declare a route with query params. Declaring a route like this `/myroute?param1=xxx` will throw an error. Actually, query params don't need to be declared at all!

To use query params, first the endpoint needs to be declared **without** the query params like this `/myroute`.
Then any query param can be added at the call time, they will be automatically available in the body templating.

For example, if you call GET `/myroute?param1=xxx&param2=xxx` both `param1` and `param2` will be available in the `queryParam` helper like this: 

```json
{
  "param1": "{{queryParam 'param1'}}",
  "param2": "{{queryParam 'param2'}}"
}
```
