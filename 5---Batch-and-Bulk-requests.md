## Batch Requests (Json-RPC)
Since RData protocol is built on top of [JSon-RPC 2.0](http://www.jsonrpc.org/specification), it supports sending and receiving multiple requests at the same time using Batch Requests. You can do that by sending multiple **request** objects in the **Array** like this:

```javascript
[
{
    "jsonrpc": "2.0",
    "method": "logEvent",
    "params": {
        "name": "MissionStartedEvent",
        "time": 1474562400326
        "data": {
            "missionName": "FollowTheWhiteRabbit"
        }
    },
    "id": 1
},
{
    "jsonrpc": "2.0",
    "method": "logEvent",
    "params": {
        "name": "MissionFailedEvent",
        "time": 1474562400999
        "data": {
            "reason": "PlayerDeath"
        }
    },
    "id": 2
}
]
```

Server will return an array of responses for each request:
```javascript
[
    {
        "jsonrpc": "2.0",
        "id": 1,
        "result": true
    },
    {
        "jsonrpc": "2.0",
        "id": 2,
        "result": true
    },
]
```

Although this is a very useful way of batching requests that follows Json-RPC 2.0 specification, this way doesn't fit all the cases. If you need to send multiple requests that don't require individual responses (like most data logging requests), you can use Bulk Request that is not part of the Json-RPC protocol but was built on top of it to fit the RData needs.

## Bulk Request (RData-specific)
RData-Server has a special Bulk Request controller called RDataBulkRequestController. It exposes 1 non-anonymous method called **bulkRequest** that accept 1 parameter "**requests**" that must contain an array with other requests.
You can use it like this:

```javascript
{
    "jsonrpc": jsonRpcVersion,
    "method": "bulkRequest",
    "params": {
        "requests": [
            {
                "jsonrpc": "2.0",
                "method": "logEvent",
                "params": {
                    "name": "MissionStartedEvent",
                    "time": 1474562400326
                    "data": {
                        "missionName": "FollowTheWhiteRabbit"
                    }
                },
                "id": 2
            },
            {
                "jsonrpc": "2.0",
                "method": "logEvent",
                "params": {
                    "name": "MissionFailedEvent",
                    "time": 1474562400999
                    "data": {
                        "reason": "PlayerDeath"
                    }
                },
                "id": 3
            }
        ]
    },
    "id": 1
}
```

This will generate a single response that validates that all requests in the bulk request are successfully received:
```javascript
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": true
}
```

**Warning**: Having bulk requests inside another bulk requests is not supported and will return Invalid Request error. However, you can stack multiple Bulk Requests inside a Batch Request.



