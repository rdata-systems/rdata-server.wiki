## Events
Events are the simplest way of logging non-persistent data into the system. Main method to log event is **"logEvent"**.

###**logEvent**
Logs specific event.
```javascript
{
    "jsonrpc": "2.0",
    "method": "logEvent",
    "params": {
        "name": "MissionFailedEvent",
        "time": 1474562400326
        "data": {
            "missionName": "FollowTheWhiteRabbit"
        }
    }
}
```
Parameters:
- **name** - contains name, for example, MissionFailedEvent
- **time** - optional parameter, unix timestamp in milliseconds (UTC). If not provided, server time from Date.now() will be used.
- **data** - might contain any random data associated with event, for example missionName.
