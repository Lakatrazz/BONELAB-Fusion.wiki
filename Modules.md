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
[assembly: MelonInfo(typeof(ModuleMod), "Module Example", "1.0.0", "Lakatrazz")]
```

This will make sure your mod loads fine without Fusion. Note that if you invoke Fusion code in your mod while Fusion isn't installed it will still error.