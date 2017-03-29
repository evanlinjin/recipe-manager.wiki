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

* **`"cmd"` [string] (required)** <br>
Defines the command being sent between client/server.
E.g. `"new_key"`: Regards server/client agreement for a new key used for encrypting Packages.

* **`"data"` [any type] (optional)** <br>
Represents the data in question. Can be any type. Does not need to be defined if no data is defined for the request/response.
E.g. List of objects when responding to a `"sync"` request.

* **`typ` [int] (required)** <br>
...Represents the type of Message Object (whether it is a request or ...response).
..* Value of `0` represents a request.
..* Value of `1` represents a response.

* **`req` [object] (requred if `"typ": 1`)** <br>
