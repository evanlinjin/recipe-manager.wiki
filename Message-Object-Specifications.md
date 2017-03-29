A **Message Object** is wrapped in a **Package**, which is then encrypted to become an **Encrypted Package**. Message Objects are used to hold, send and request data between server and client.

Message Objects are JSON objects with strictly defined members.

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