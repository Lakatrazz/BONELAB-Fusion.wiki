Code mods can become very complex and are unlikely to perfectly sync in Fusion. As a solution, Fusion provides a Module system that allows you to create your own messages, Gamemodes, and more.

Before getting started, make sure you understand [how to create a MelonLoader mod.](https://melonwiki.xyz/#/modders/quickstart?id=visual-studio-template)

# Developing Modules
### Setting Up The Module
Before you can add a module, make sure to reference `LabFusion.dll` so that your MelonMod has access to all of its classes.

Once that is completed, add a class that inherits from `LabFusion.SDK.Modules.Module`, like so:

```c#
using LabFusion.SDK.Modules;

public class MyModule : Module
{
    public override string Name => "My Module";

    public override string Author => "Author";

    public override Version Version => new(1, 0, 0);

    public override ConsoleColor Color => ConsoleColor.Red;

    protected override void OnModuleRegistered()
    {
    }

    protected override void OnModuleUnregistered()
    {
    }
}
```

To configure how your module appears, you can change the following settings:

* Name
     * The name of the module.
* Author
     * The author of the module (your name!)
* Version
     * The version of the module.
* Color
     * The color that the module will appear as in the console.

There are also two included virtual methods:

* OnModuleRegistered
     * Invoked when the module is registered by your code. Here you should hook any necessary Fusion methods.
* OnModuleUnregistered
     * Invoked when the module has been unregistered. Make sure to undo any changes your module has made here.

Now that you have a module, you can move onto loading it.

### Loading The Module
In your main MelonMod class, you can load the module like so:

```c#
public override void OnInitializeMelon()
{
    if (FindMelon("LabFusion", "Lakatrazz") != null)
    {
        LoadModule();
    }
}

private static void LoadModule()
{
    LabFusion.SDK.Modules.ModuleManager.RegisterModule<MyModule>();
}
```

If Fusion is an optional dependency, it is important that you load the module in a separate method from your FindMelon check.
The FindMelon check above makes sure that Fusion is loaded before attempting to load the module.
If Fusion is missing and you include RegisterModule in the same method as the check, MelonLoader will throw a TypeLoadException.

### Optional Dependency
If your mod only has Fusion as an optional dependency and not required, you can add the following assembly attribute:

```c#
[assembly: MelonOptionalDependencies("LabFusion")]
```

This will make sure your mod loads fine without Fusion. Note that if you invoke Fusion code in your mod while Fusion isn't installed it will still error.

#### IMPORTANT
If you ever include a reference to a method that loads Fusion types (such as a module method or a message) inside of a method called while Fusion isn't installed, even if this method is never invoked the mod will error!

Because of this, you will need to add a second method that gets invoked which then invokes the Fusion method in order to prevent these type load errors.

Alternatively to avoid this confusion, you can use delegates that the module hooks into that replace the single player version of your methods. This is much more recommended and easier to track.

# Module Message Handlers
When you want to sync data, you'll need to send messages across the server. You can do this using the ModuleMessageHandler class.

### Creating a ModuleMessageHandler
To get started, create a new class that inherits from `LabFusion.SDK.Modules.ModuleMessageHandler`. Then, implement the HandleMessage method:

```c#
using LabFusion.SDK.Modules;

public class MyModuleMessage : ModuleMessageHandler
{
    public override void HandleMessage(byte[] bytes, bool isServerHandled = false)
    {
    }
}
```

Next, we're going to register the message handler in our module. Go to your OnModuleRegistered override, and invoke `LabFusion.SDK.Modules.ModuleMessageHandler.RegisterHandler<T>()`:

```c#
protected override void OnModuleRegistered()
{
    ModuleMessageHandler.RegisterHandler<MyModuleMessage>();
}
```

Now that the message handler gets registered, we can start using it!

### Sending a Module Message
When sending a module message, you are going to want to create a FusionWriter to write data to. Then, you'll create a FusionMessage and send it using the `LabFusion.Network.MessageSender` class, like so:

```c#
using var writer = FusionWriter.Create();

writer.Write("My String");

using var message = FusionMessage.ModuleCreate<MyModuleMessage>(writer);

MessageSender.SendToServer(NetworkChannel.Reliable, message);
```

The FusionWriter supports many data types that you can write. This includes the basic bool, int, string, float, but also arrays and other types.

When creating the module message afterwards, you pass in the type of the module message as a generic, and the writer as a parameter. This will move all of the written data from the FusionWriter into the message.

Finally, to send the message, you use the MessageSender class. In the example above, SendToServer is called, which sends the message directly to the current server. Anyone can send to the server (including the host!), but only the server can send to other clients.

### Reading Received Data
Now that the message has been sent, we need to read the sent data and run our own logic. First, move back to your ModuleMessageHandler's HandleMessage override. We're going to want to create a FusionReader to read the passed in byte array:

```c#
public override void HandleMessage(byte[] bytes, bool isServerHandled = false)
{
    using var reader = FusionReader.Create(bytes);

    var value = reader.ReadString();

    MelonLogger.Msg($"Received {value}!");

    if (isServerHandled)
    {
        MessageSender.BroadcastMessageExceptSelf(NetworkChannel.Reliable, FusionMessage.ModuleCreate<MyModuleMessage>(bytes));
    }
}
```

In the example above, since we wrote a string, we also read back a string. Make sure that you do not read more than was written, or else an error will be thrown.

Since the message was only sent to the server, we can check for `isServerHandled`. If this variable is true, the message was received on the server's end (this does not always apply to the host, as the host is treated as a separate client that can receive its own messages). When this is true, we can broadcast the message back to all of our clients so that they receive the message as well using `MessageSender.BroadcastMessageExceptSelf`. To recreate the message, we pass in `FusionMessage.ModuleCreate<T>` using the `bytes` array that was passed into the message.