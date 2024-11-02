Remote Procedure Calls are a standard method to allow you to call functions on other people's games. For Fusion, this lets you synchronize events in your mods, such as the beginning of an animation, a sound effect, and more. The marrow integration has multiple scripts that let you take advantage of this functionality.
# RPC Event
RPC Event is the most basic form of synchronization. Let's take a look at it in the editor:

![RPC Event Script](https://i.imgur.com/BG5gJWy.png)

* Target
     * You can choose between either Server or Clients. When the event is activated, a message will be sent to the target. Only the server can send messages to the Clients, but anyone can send a message to the Server. Once they receive the message, the "On Event Received" UltEventHolder will activate.
* Channel
     * You can choose between the Reliable and Unreliable channels. By default the script is Reliable, which means it is guaranteed to be sent. This is good for important events that need to happen, such as an animation trigger. However, it requires extra bandwidth and performance. For events that are not as important, such as particle effects or sounds, Unreliable is preferable. Unreliable does not guarantee the message will be sent and received.
* Requires Ownership
     * This mainly applies to RPC Events on spawnable or synced objects. If this is checked, the person invoking the RPC Event will need to have "ownership" of the object in order to send a message. Ownership is usually obtained when the user grabs, hits, or interacts with the object. If the user does not have ownership, the event will not send.
          * If enabled on an object that is not a spawnable or synced object, then the server host has ownership.
* On Event Received Holder
     * This is a slot for an UltEventHolder, which contains the main logic for the RPC Event. The UltEvent is called on the target's game when another user invokes the RPC Event. If you do not know much about UltEvents, it is recommended to learn the basics first.

## Using The Event

In order to activate the event, a user needs to call Invoke on the RPC Event from another script. An example is from an UltEventHolder, as shown here:

![Event Invocation](https://i.imgur.com/UmkBul6.png)

Once invoked, a "bool" will be returned. This is a True or False value indicating whether or not the RPC Event sent the message correctly.

Afterwards, the message will be received on the target's game, and the "On Event Received" UltEventHolder will be called. You can fill this event out to dictate what happens on the target's game.

# Future
Currently, RPC Events are the only form of RPCs in the Fusion marrow integration. However, eventually there will be:
* Variable Synchronization
     * Integer
     * Boolean
     * Float
     * String

This will allow you to sync variables on all clients in a server, making multiplayer logic much easier to create.