
## User Variables
RData server supports logging user variables. This is helpful when you want to log some number that is changed over the time. All updates will be logged using built-in events, such as InsertVariableEvent, UpdateVariableEvent and ReplaceVariableEvent. Data sent with these events matches the data sent when the same methods are called.

###**insertVariable**
Inserts a specific variable associated with user authenticated.
```javascript
{
    "jsonrpc": "2.0",
    "method": "insertVariable",
    "params": {
        "key": "playerHp", 
        "value": 100
    },
    "id": 1
}
```
Parameters:
- **key** - variable name
- **value** - variable value. Can contain primitive or array/object

###**replaceVariable**
Replaces user variable. MongoDB method replaceOne will be used. This is helpful when you have a structural data that you want to fully overwrite. Must contain either "key" or "filter".
```javascript
{
    "jsonrpc": "2.0",
    "method": "insertVariable",
    "params": {
        "key": "playerHp", 
        "value": 100,
        "filter": { "value": {"var": 1234} },
        "options": {
            "upsert": false
        }
    },
    "id": 1
}
```
Parameters:
- **key** - variable name
- **value** - optional parameter, new variable value. Can contain primitive or array/object. If not provided, filter will be user.
- **filter** - optional parameter, filter that is used to replace variable using replaceOne. If not provided, key will be used.
- **options** - options that are passed to replaceOne. Currently one option is supported - "upsert". This will insert variable when it is not found.

###**update**
Updates user variable. MongoDB method updateOne will be used. Must contain either "key" or "filter".
```javascript
{
    "jsonrpc": "2.0",
    "method": "insertVariable",
    "params": {
        "key": "playerHp", 
        "value": 100,
        "filter": { "value": {"var": 1234} },
        "update": { "value": {"var": 3456} },
        "options": {
            "upsert": false
        }
    },
    "id": 1
}
```
Parameters:
- **key** - variable name
- **value** - new variable value. Can contain primitive or array/object. 
- **filter** - optional parameter, filter that is used to replace variable using replaceOne.
- **update** - update query, will be passed to updateOne. 
- **options** - options that are passed to updateOne. Currently one option is supported - "upsert". This will insert variable when it is not found.
