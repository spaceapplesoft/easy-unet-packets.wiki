## Server API

* (event) `Ep.Server.Started` - invoked when server starts
* (event) `Ep.Server.ClientJoined` - invoked when client joins the server
* (event) `Ep.Server.ClientLeft` - invoked when client leaves the server
* `Ep.Server.IsServerRunning` - true, if server is running
* `Ep.Server.Peers` - dictionary of peers, connected to server. **Key** - peer id
* `Ep.Server.PeersByConnection` - dictionary of peers, connected to server. **Key** - UNET connection id
* `Ep.Server.GetPeer((int)peerId)` - retrieves a peer by peer id
* `Ep.Server.GetPeer((NetworkConnection)) connection` - retrieves a peer by UNET connection
* `Ep.Server.SetHandler(opCode, handler) ` - sets a handler for messages with given opCode
* `Ep.Server.RemoveHandler(opCode, (optional)handler)` - removes a handler. If handler is provided via parameters, it will only remove it if it's the exact same handler

#### Server Peers

Clients connected to the server are referred to as *peers*.

* (event) `peer.Disconnected` - invoked, when peer disconnects from server
* `peer.Connection` - UNET connection (`NetworkConnection`) of this peer
* `peer.State` - state object of the peer (you'll find examples below)
  * `peer.State.Set((string) key, (object) value)` - saves an object in peer state
  * `peer.State.Get((string) key, (optional) (object) defaultvalue)` - returns an object from peer state
  * `peer.State.Get<Type>((string) key, (optional) (object) defaultvalue)` - returns an object from peer state, and casts it to a given type
  * `peer.State.Set(extension)` - saves a state object without any key (stored by `Type`)
  * `peer.State.Get<Type>()` - returns a state object of the specific type (must be first set by the above method)
  * `peer.State.Has<Type>` - checks if state object is saved by type
  * `peer.State.Has(string key)` - checks if state object of a given key is saved
* `peer.Send(opCode, ...)` - sends a message from server to this peer.

## Client API

* (event) `Ep.Client.Connected` - invoked on client, when it connects to server
* (event) `Ep.Client.Disconnected` - invoked on client, when it disconnects from server
* `Ep.Client.Send(opCode, ...)` - sends a message to server (look bellow for explanations and examples)
* `Ep.Client.SetHandler(opCode, handler)` - sets a handler for messages with given opCode
* `Ep.Client.RemoveHandler(opCode, (optional) handler)` - removes a handler. If handler is provided via parameters, it will only remove it if it's the exact same handler
* `Ep.Client.DoWhenConnected(callback)` - Invokes a callback when connection to server is established, or instantly, if already connected

## Messaging API

Messaging API is the core of the EasyPackets asset - through it, you can easily send messages, handle and respond to them.

### Send Messages

* **opCode** - any number, by which we can choose what kind of message to handle
* **responseHandler** - method/function, called when a message is received 

#### From client to server

``` C#
// ------------------------------------------------------
// Without requesting a response
Ep.Client.Send((short) opCode, writeMethod);
Ep.Client.Send((short) opCode, writeMethod, channel);
Ep.Client.Send((short) opCode, INetSerializable);
Ep.Client.Send((short) opCode, INetSerializable, channel);

// Example
Ep.Client.Send(10, w => {w.Write(10);});

// ------------------------------------------------------
// With response
Ep.Client.Send((short) opCode, writeMethod, responseHandler);
Ep.Client.Send((short) opCode, writeMethod, responseHandler , channel);
Ep.Client.Send((short) opCode, INetSerializable, responseHandler);
Ep.Client.Send((short) opCode, INetSerializable, responseHandler, channel);

// Example
Ep.Client.Send(10, w => {}, response => {});

``` 

#### From server to client

Messages from server to client are sent directly to connected client (peer)

``` C#

// ------------------------------------------------------
// Without requesting a response
peer.Send((short) opCode, writeMethod);
peer.Send((short) opCode, writeMethod, channel);
peer.Send((short) opCode, INetSerializable);
peer.Send((short) opCode, INetSerializable, channel);

// Example
peer.Send(10, w => {w.Write(10);});

// ------------------------------------------------------
// With response
peer.Send((short) opCode, writeMethod, responseHandler);
peer.Send((short) opCode, writeMethod, responseHandler , channel);
peer.Send((short) opCode, INetSerializable, responseHandler);
peer.Send((short) opCode, INetSerializable, responseHandler, channel);

// Example
peer.Send(10, w => {}, response => {});

```

### Handle Messages

* **opCode** - any number, by which we can choose what kind of message to handle
* **handler** - method/function, called when a message is received 

#### On Client

``` C#
// Set handler
Ep.Client.SetHandler(opCode, handler)

// Example
Ep.Client.SetHandler(0, (message) => {});
```

#### On Server

``` C#
// Set handler
Ep.Server.SetHandler(opCode, handler)

// Example
Ep.Server.SetHandler(0, (message) => {});
```