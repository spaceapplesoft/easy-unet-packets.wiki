## Example Game

![](https://i.imgur.com/GpHhFCk.png)

EasyPackets usage example is located at `SpaceApple/EasyPackets.Example`

In this example, you will see how standard UNet functionality is used together with **EP**

#### How to run it

1. Open the scene `EasyPackets.Example`
2. Run it
3. Hit LAN Host(H)
4. Click "Spawn" button
5. (To connect more clients, make a build, run it and click "LAN Client(C)")

#### Explanation of what I've tried to demonstrate

I've added this example in case you didn't know how to use this asset in your own games.

When a player is spawned, he can collect coins. If he dies - he will not lose his coins, because they are saved on peer state (state of the connection). 

Player can use this coins in the shop, to buy "Cubes". This is done by sending requests from client to server, to buy a specific cube.

These cubes are saved as `SyncVar`'s, so they are lost when player dies.

**If you want more specific examples - feel free to send me an e-mail ;)**
