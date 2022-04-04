The engine provide a web socket based network system.

For this, he use a [socket.io-client](https://github.com/socketio/socket.io-client#readme) module.

---
# Functions definition

## `isServerConnected()`

Know if the server is connected.

**Return:** *boolean* `true` if the server is connected.

---
## `getSocket()`

Get the socket object.

**Return:** *[Socket](https://socket.io/docs/v4/typescript/#types-for-the-client)* A socket object.

---
## `setServerURL(url: string)`

Set the URL of your server.

**Arguments:**
- `url` *string* URL of the server `http(s)://xxxx:yyy`

**Return:** *Void*