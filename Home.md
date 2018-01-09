# Easy Unet Packets

## What is this?

Easy Packets (**EP**) is an Unity asset which makes it a bit more convenient to send and handle messages in your Unet HLAPI applications. I've been using and enjoying it for more than a year and thought that maybe other people would find it useful too.

Why would you use it?
 * Can be used as framework/base for building your networked applications
 * Allows **replying** to messages directly (my favorite)
 * Messages can be **created on the fly**
 * Allows multiple handlers for the same message
 * Uses same transportation method as Unet HLAPI messages
 * It makes your code **beautiful** (check out the examples)
 * It's small, robust and performant

## How it works?

Under the hood, EP registers a custom binary message handler on client and server, and all of the EP packets are sent as standard Unet HLAPI messages.

## Credits

**Master Server Framework** asset - some of the ideas for this asset were inspired by the MSF

