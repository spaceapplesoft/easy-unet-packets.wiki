## Setup

All you need to do before using EP is to setup the **NetworkManager**.

This can be done in 2-3 steps

### Step 1. Call API methods from overriden **NetworkManager** methods

You can see how it's done in `SpaceApple/EasyPackets/Scripts/EpNetworkManager.cs` file

### Step 2. Add additional channel

In most cases, we don't care if our messages are sequenced - we only want them to be reliable, and this improves the performance.

By default, NetworkManager comes with 2 channels `Reliable Sequenced` and `Unreliable`, so we'll need to add a new one, **Reliable** (please note newly created channel ID):

![](https://i.imgur.com/VPegFun.png)

### Step 3. Enter the channel ID (if it's not #2)

Open `SpaceApple/EasyPackets/Scripts/Ep.cs` and set the channel to be used:

``` C#
/// <summary>
/// Change this value, if you want messages to be sent to another channel
/// </summary>
public const int DefaultChannel = 2;
```

