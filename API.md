## Handle Messages

* **opCode** - any number, by which we can choose what kind of message to handle
* **handler** - method/function/action,  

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

## Send Messages

#### From client to server

``` C#
// ------------------------------------------------------
// Without requesting a response
Ep.Client.Send((short) opCode, writeMethod);
Ep.Client.Send((short) opCode, writeMethod, channel);
Ep.Client.Send((short) opCode, INetSerializable);
Ep.Client.Send((short) opCode, INetSerializable, channel);

// ------------------------------------------------------
// With response
Ep.Client.Send((short) opCode, writeMethod, responseHandler);
Ep.Client.Send((short) opCode, writeMethod, responseHandler , channel);
Ep.Client.Send((short) opCode, INetSerializable, responseHandler);
Ep.Client.Send((short) opCode, INetSerializable, responseHandler, channel);
```

#### From server to client