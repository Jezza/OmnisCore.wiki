## Welcome to the OmnisCore wiki!

This is a core library that contains a ton of useful code, stemming from networking code, a pipe network (designed for ingame use of networking tubes/pipes), block and item frameworks.
Utility classes.

Features
---

Just a quick run-through of all the important features.  

###Networking API (Piping and tubes)  
---
This is probably the crown jewel of the whole system. It handles everything from the messaging system, to adding and removing nodes from the network.  
This also includes merging networks and splitting networks.  
To start using it:  
  `NetworkInstance networkInstance = new NetworkInstance();`  
This will give your main instance.  
This is the instance for which all of your network will revolve around.  
The block that will use `networkInstance` needs to implement `INetworkNode`.

* When a block gets added to the world: `networkInstance.addNetworkNode(this);`  
* When a block gets removed from the world: `networkInstance.removeNetworkNode(this);`  
* And when a block changes internally (Such as ForgeMultipart entering the space), and you wish to update connections: `networkInstance.updateNetworkNode(this);`  

As you can see, you'd probably want to place the instance in a helper class, or even just in your server side proxy.

As you may have seen, `NetworkInstance` does take in `INetworkNodeHandler` as a param for the constructor if you don't wish to use my default implementation.  
Simply implement the interface `INetworkNodeHandler`, and pass it through when you create your instance of `NetworkInstance`.  

The message system is the default communication system, you can override this with your own implementation as discussed above.  
When any `INetworkNode` gets added to a network, by default it should have a `IMessageProcessor` set via the interface INetworkNode.  
That way the `INetworkNode` has an instance it can use to post messages to the system without calling it from your helper class, it cuts down on time.  
Once posted with the default system the messages will go through 3 stages.
* **PreProcessing** - Before any calculations have been done, if any `INetworkNode` has implemented the interface `IMessageNodeOverride` instead of `INetwork` they should be added to a collection so that they get notified when a message is posted to the system. Their response determines if the message should be deleted (Doesn't get propagated through the system and ends there.), intercepted (The message has its `ownerNode` set to that node.), and lastly ignored (Just ignores the message and it continues without interruption).  
* **Processing** - The actual propagation of the message. The default implementation spreads the message in a breadth-first search pattern. Each node gets fired into `isValidNode`. The message is to decide whatever it wants to do.  
* **PostProcessing** - Just the final stage. Calls the final method on the message to see if it has all the information it requires, else the message can send back a response that will repost the message.

###Networking API (Client and Server)  
---
This is completely pointless, and I'm probably going to change how it currently executes.  
As it stands now, it's just a wrapper for the SimpleNetworkWrapper.  
The main reason why I don't think it's finished is because the instance of a message that receives the contents of the message isn't the same instance that gets called during the actual processing of it. That's on my TODO list.