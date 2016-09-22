## Authentication
In order to use RData-Server functionality, user must connect and authenticate.
RData-Server doesn't handle any specific way of authentication. It's up to you to implement your own authentication module. One requirement is that each user must be provided with their own unique **userId**. 

By default, simple **"authenticate"** method is provided that accepts single parameter **userId**. You need to call this method before you can start sending other requests. **userId** will be assigned to the connection. You can provide your own authentication method, see **exposing custom methods** and **custom controllers**.

Here is the example of the default authentication:

**Request**
```javascript
{
    "jsonrpc": "2.0",
    "method": "authenticate",
    "params": {"userId": "USERTOKEN"},
    "id": 1
}
```

**Result**
```javascript
{
    "jsonrpc": "2.0",
    "result": true,
    "id": 1
}
```

To write your own authentication module, see Extending the functionality.