## Json-RPC over Websockets server implementation
RData protocol is built on top of [JSon-RPC 2.0](http://www.jsonrpc.org/specification). This is a basic example of sending data to the server:
```javascript
{
    "jsonrpc": "2.0",
    "method": "authenticate",
    "params": {"userId": "USERTOKEN"},
    "id": 1
}
```
Where:
- "jsonrpc" - Json RPC version, must always be "2.0"
- "method" - RPC method to call
- "params" - params, must be array or object
- "id" - request id, must be unique per connection.

Server will answer with the result object:
```javascript
{
    "jsonrpc": "2.0",
    "result": true,
    "id": 1
}
```
