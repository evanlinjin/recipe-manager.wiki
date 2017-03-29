Message Objects are JSON objects with predefined members that are used in a request/response system between server and client.

For example, a client can send a message object to request a certain resource from the server. Then the server accepts the request and returns a response message object.

Message objects are never sent in it's raw form. First, it is wrapped in a package, which is then encrypted to become an encrypted package. The encrypted package is what is actually being sent between server and client in the SSL-encrypted WebSocket connection.

Here is a message object:

```json
{
    "cmd": "say_hello",
    "data": "Oh, hello there!",
    "typ": 1,
    "req": {
        "id": 5,
        "ts": 1490790360
    },
    "meta": {
        "id": 4,
        "ts": 1490790360
    }
}
```

## Members of the Message Object

| Member   | Value      | Requirement    | Description |
| -------- | ---------- | -------------- | ----------- |
| `"cmd"`  | string     | Required.      | Defines the command being sent between client/server. |
| `"data"` | any type   | Optional.      | Represents the data in question. |
| `"typ"`  | integer    | Required.      | Represents the type of message.<br> - `0` for request.<br> - `1` for response. |
| `"req"`  | object     | For responses. | Provides metadata of the request in which the response is coming from.<br><br>Fields:<br> - `"id"` (int) - Request identifier.<br> - `"ts"` (int) - Request timestamp. |
| `"meta"` | object     | Required.      | Provides meta information.<br><br>Fields:<br> - `"id"` (int) - Identifier.<br> - `"ts"` (int) - Timestamp. |


### Details Regarding Identifiers

Identifiers (`"id"`) are incremented integers that identify a unique message. Messages sent from the server always have negative identifiers, while messages sent from clients always have even identifiers. This is to avoid having the same identifier for different messages.

* Negative identifiers (serverside) starts at `-1`, and decrements in single steps.
* Positive identifiers (clientside) starts at `1`, and increments in single steps.

### Details Regarding Timestamps

Timestamps (`"ts"`) are in epoch format and represents the time the message in question is sent.
