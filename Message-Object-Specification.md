> A **Message Object** is wrapped in a **Package**, which is then encrypted to become an **Encrypted Package**.

Message Objects are JSON objects used to hold, send and request data between server and client. Message Objects have pre-defined members.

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

* **`"cmd"` (string)** - Defines the command being sent between client/server.

* **`"data"` (any type)** - Represents the data in question. Can be any type and left out if not needed. <br>

* **`"typ"` int** - Represents the type of message (whether it is a request or response).
  - `0` represents a request.
  - `1` represents a response.

* **`"req"` object** - Provides metadata of the request in which the response is coming from. For responses only. Fields include:
  - **`"id"` int** - Represents the identifier of the request.
  - **`"ts"` int** - Represents the timestamp in which the request is sent.

* **`"meta"` object** <br>


| Member   | Value Type | Requirement | Description |
| -------- | ---------- | ----------- | ----------- |
| `"cmd"`  | string     | Required.   | Defines the command being sent between client/server. |
| `"data"` | any type   | Optional.   | Represents the data in question. |
| `"typ"`  | integer    | Required.   | Represents the type of message.<br> - `0` for request.<br> - `1` for response. |
| `"req"`  | object     | For responses only. | Provides metadata of the request in which the response is coming from. Fields:<br> - `"id"` (int) - Represents identifier of the request.<br> - `"ts"` (int) - Represents the timespace in which the request is sent. |
| `"meta"` | object | | |
