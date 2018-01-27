# Easy Unet Packets

## What is this?

Easy Packets (**EP**) is an Unity asset which makes it more convenient to send and handle messages in your Unet HLAPI applications. Unet RPC's make everything ugly and complex, and standard messages lack a lot of convenient functionality, which is why I made this asset. I've been using it for more than a year, and I can't imagine working with Unet HLAPI without it.

Why would you use it?
 * Can be used as framework/base for building your networked applications
 * Allows **replying** to messages directly (my favorite)
 * Messages can be **created on the fly**
 * On the server, is easy to see who sent a message (which peer) and modify it's state
 * Uses same transportation method as Unet HLAPI messages
 * It makes your code **beautiful** (check out the examples)
 * It's small, robust and performant

## How it works?

Under the hood, EP registers a custom binary message handler on client and server, and all of the EP packets are sent as standard Unet HLAPI messages.

## Usage

Add the using statement

``` C#
using SpaceApple.EasyPackets;
```

Because both client and server code is written within the same application, for convenience, API is divided into two parts:

* `Ep.Client` - should be used *on the client*. For example, if you want to send a message from client to server, use `Ep.Client.Send()`, which would translate to something like "Easy Packets Client Sends a message to..."
* `Ep.Server` - used *on the server*.

