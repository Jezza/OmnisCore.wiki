## Welcome to the OmnisCore wiki!

This is a core library that contains a ton of useful code, stemming from networking code, a pipe network (designed for ingame use of networking tubes/pipes), block and item frameworks.
Utility classes.

Features
---

Just a quick run-through of all the important features. (Until I couldn't be bothered anymore...)  

###Networking API (Piping and tubes)  
---
This is probably the crown jewel of the whole system. It handles everything from the messaging system, to adding and removing nodes from the network.  
This also includes merging networks and splitting networks.  

Find out more: [Tutorial for the OmnisCore NetworkAPI](https://github.com/Jezzadabomb338/OmnisCore/wiki/Tutorial:-Networking-API-(Pipes-Tubes))

###Networking API (Client and Server)  
---
This is completely pointless, and I'm probably going to change how it currently executes.  
As it stands now, it's just a wrapper for the SimpleNetworkWrapper.  
The main reason why I don't think it's finished is because the instance of a message that receives the contents of the message isn't the same instance that gets called during the actual processing of it. That's on my TODO list.