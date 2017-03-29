Message Objects are JSON objects used to hold, send and request data between server and client.

A **Message Object** is wrapped in a **Package**, which is then encrypted to become an **Encrypted Package**.

Message Objects have pre-defined members.

Here is an example:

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

Message Objects are designed to function in a request/response system.

E.g. Client sends request message object to download a certain resource. Server accepts the request and returns a response message object.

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

### Details Regarding Timestamps

Timestamps (`"ts"`) are in epoch format and represents the time the message in question is sent.
