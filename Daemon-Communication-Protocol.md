# Server => Daemon
## New Request From a User
```json
{
  "endpoint": "<endpoint name [String]>",
  "tag": "<request tag [String, UUID]>",
  "user": "<user id [String, UUID]>",
  "data": {
    "foo": "bar"
  }
}
```
Calls a specific endpoint with the provided data.

# Daemon => Server
## Response To a User
```json
{
  "endpoint": "respond",
  "tag": "<request tag [String, UUID]>",
  "data": {
    "foo": "bar"
  }
}
```
Sends the provided data in response to a specific user.

## Send Data To a User
```json
{
  "endpoint": "send",
  "tag": "<tag [String, UUID]>",
  "user": "<user id [String, UUID]>",
  "data": {
    "foo": "bar"
  }
}
```
Sends the provided data as a push message to a specific user.