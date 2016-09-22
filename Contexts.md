## Contexts
Contexts are the core of the RData API. Contexts are made to log continuous data, that has start time and end time.
Generally, there is no way to track when your application is closed, especially on mobile platforms. That makes logging the accurate time data insanely hard. This is one of the issues that RData Server is meant to solve. Since it is connection-based, RData-Server will **automatically close** all **non-persistent** **contexts**. That means that if your player started the contexst by calling StartContext, and then application crashed or user closed it, once user is disconnected/timed-out, the context will be closed automatically. 

Context can be marked as **persistent**. That means that this context will not be closed automatically when app crashes. This is useful if you have continuous context that can live even when app is closed. For example, if mission can be started continued after the app is closed, and finished weeks later, you can use persistent context to log this data.

Context can have **parentContextId**. If parent context id is presented, this context will be marked as "child context" to another context. When the parent context is closed, all it's child contexts will be automatically closed.

When working with contexts, built-in events will be logged, such as StartContextEvent, EndContextEvent, RestoreContextEvent and EndUserContextsEvent (logged when user is disconnected). The data of these events matches the data from methods called. 

Methods to work with contexts:


###**startContext**
Starts specific context.
```javascript
{
    "jsonrpc": "2.0",
    "method": "startContext",
    "params": {
        "id": "CONTEXTGUID", 
        "name": "StartMissionContext", 
        "timeStarted": 1474562400326,
        "persistent": false,
        "parentContextId": "PARENTCONTEXTGUID",
        "data": {
            "missionName": "SaveTheZion"
        }
    },
    "id": 1
}
```
Parameters:
- **id** - Id of the context. This should be unique id for the context, ideally GUID. You must keep track of it to be able to close the context later. Even if 2 identical contexts are logged (with the same name and data), they must have unique id.
- **name** - Name of the context. For example, "StartMissionContext".
- **timeStarted** - optional parameter, unix timestamp in milliseconds (UTC). If not provided, server time from Date.now() will be used.
- **persistent** - optional parameter, boolean, false by default. If true, context will be marked as "persistent" and will not be automatically closed when user is disconnected
- **parentContextId** - optional parameter, id of the parent context. If specified, when parent context is closed this context will also be closed.
- **data** - Custom data of the context.



###**endContext**
Ends context with given id. If context ID has child contexts, they will also be closed.
```javascript
{
    "jsonrpc": "2.0",
    "method": "endContext",
    "params": {
        "id": "CONTEXTGUID", 
        "timeEnded": 1474562400326
    },
    "id": 1
}
```
Parameters:
- **id** - Id of the context to close. 
- **timeEnded** - optional parameter, unix timestamp in milliseconds (UTC). If not provided, server time from Date.now() will be used.



###**restoreContext**
Restores previously closed context. This is useful if you want to restore the state of your app after it was closed. The context status will be marked as "static" and timeEnded will be reset to null.
```javascript
{
    "jsonrpc": "2.0",
    "method": "restoreContext",
    "params": {
        "id": "CONTEXTGUID"
    },
    "id": 1
}
```
Parameters:
- **id** - Id of the context to restore
