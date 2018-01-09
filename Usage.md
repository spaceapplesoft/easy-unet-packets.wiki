## API Introduction

Don't forget to include the using statement

``` C#
using SpaceApple.EasyPackets;
```

Because both client and server code is written within the same application, for convenience, API is divided into two parts:

* `Ep.Client` - should be used *on the client*. For example, if you want to send a message from client to server, use `Ep.Client.Send()`, which would translate to something like "Easy Packets Client Sends a message to..."
* `Ep.Server` - used *on the server*.

## Sending and handling messages

### From Client to Server

Sending a simple message

``` C#
// Send a regular message from client to server
// (there are more overloaded methods for Send. Make sure to check them out)
Ep.Client.Send(0, writer => writer.Write("Text message"));

// Handle the message on server
Ep.Server.SetHandler(0, message =>
{
    // This is called when server receives a message
    var text = message.Reader.ReadString();
    Debug.Log("Message received: " + text);
});
```

Sending a message which expects a response

``` C#
// ------------------------------------------------------
// 1. Send a message and wait for a response
Ep.Client.Send(1, writer => writer.Write(20), response =>
{
    // 3. Response received
    if (response.Status != ResponseStatus.Success)
    {
        // Something went wrong
        var error = response.ToString();
        Debug.LogError("Error: " + error);
        return;
    }

    Debug.Log("Successfully registered");
});
            
// ------------------------------------------------------
// Register a handler
Ep.Server.SetHandler(1, message =>
{
    // 2. This is called when server receives a message
    var age = message.Reader.ReadInt32();

    if (age < 18)
    {
        // Respond with failed status
        message.Respond(ResponseStatus.Failed, "You're too young");
        return;
    }

    // Respond with successful status
    message.Respond(ResponseStatus.Success);
});
```

### From Server To Client

There can be many players connected to a server, so sending methods to them is not as straightforward. Each player is represented by `EpPeer` instance, which has the necessary `Send` methods to send messages to them.

``` C#
// --------------------------------------------------------
// Listen to event
Ep.Server.ClientJoined += peer =>
{
    // A new client has joined, so we can send it a message
    peer.Send(0, writer => writer
        .Write("Username")  // You can pack as many different values as you need
        .Write(Vector3.up)  // Even vectors
        .Write(10));        // Or numbers
};

// --------------------------------------------------------
// Handle message on the client
Ep.Client.SetHandler(0, message =>
{
    // Message received, let's handle it and read all the data
    var username = message.Reader.ReadString();
    var position = message.Reader.ReadVector3();
    var health = message.Reader.ReadInt32();
});
```