## Bit of Information Prior to Setup

Before I go into how I managed to setup a 24/7 minecraft server, there's a few things to note here.

1: I'll be running what's known as _MineOS_ on my NAS server I managed to set up recently (that of which is using TrueNAS for me to remote connect to it).

2: Growing up, Minecraft has been a big part of my childhood. I would pretty much spend my free time playing the game on a 2010 Macbook Pro, on the floor and using a trackpad while winning popular gamemodes such as Hunger Games and TNT Run. I was always interested in actually setting up my own server however because all of my friends knew more about it than I did and since I was the only person that they knew that could build somewhat decent looking spawns/maps, I was always stuck to the builder role. I never really disliked building in Minecraft however I always wanted to give setting up a server a try and although it's been about 10 years since I've first started, I finally have a chance to actually set up my own (and running) Minecraft server. This should be pretty interesting.

## TrueNAS MC Setup

As mention previously, this is going to be hosted via TrueNAS so if you want to do this while on there, you'll have to refer back to my other wiki covering how to set up a headless NAS server. 

On the main page at the left side of the screen, click **Plugins**. Select the Pool you want to store your MC data on. Once done open up _Browse a Collection_ and select **Community**. Because MineOS is a community plugin, you can only access it via doing that. Click Install

## Port Forward IP Address

Source: [How to: Port forward your Minecraft server (ANY VERSION) | Working by TroubleChute](https://www.youtube.com/watch?v=X75GbRaGzu8&t=291s)

In order to have people that (isn't connected to your router) connect anywhere around the world you'll need to Port Forward your IP address. To do so, 