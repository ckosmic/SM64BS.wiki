## Overview
Building a SM64BS plugin will allow you to spawn a Mario to interact with the game's events however you'd like.  If you've ever made a counter for Counters+ before, the process for writing a plugin for SM64BS is very similar.

## Plugin Metadata
The metadata for your plugin (name, author, etc) will be contained in `manifest.json` using BSIPA's `features` feature.  To mark your mod as a SM64BS plugin, add the following to your `manifest.json` and edit it to your liking:
```
"features": {
  "SM64BS.CustomPlugin": {
    "Name": "Your plugin name",
    "Author": "Your name",
    "Description": "A description (optional)",
    "PluginId": "com.yourname.pluginname",
    "MainClass": "ResourcePath.To.MainClass"
  }
}
```
And of course don't forget to add SM64BS as a dependency under the `dependsOn` block.

## Your Main Class
In order for SM64BS to control the lifetime of your plugin, you must have a class that implements `IPluginEventHandler`, or more generally, one that inherits `SM64BSPlugin` as it contains useful functions and variables.  To create a main class, start with this:
```csharp
internal class MainClass : SM64BSPlugin
{
    public override void PluginInitialize()
    {
        ...
    }

    public override void PluginDispose()
    {
        ...
    }
}
```
As the names imply, `PluginInitialize()` will be called when the game scene starts.  This is where you can spawn your Mario or do anything needed to set up.  `PluginDispose()` will be called when the game scene ends.  This is where you may do anything needed to clean up the scene. \
The `SM64BSPlugin` class also has a variable called `GameScene` of type `SM64BSGame` that contains helper functions and variables specific to the game scene.  Most importantly, this contains the `SpawnMario` function which is what you should use when spawning Mario to comply with the global "max Marios" setting.  It also contains various transforms like the camera and saber transforms. \
You should note that a SM64BS plugin is just a normal Beat Saber mod, so you can of course do stuff outside the main class, in fact it's encouraged for organization and just using it for lifetime control and game scene interaction.

## Events
SM64BS includes [some interfaces](https://github.com/ckosmic/SM64BS/tree/master/SM64BS/Plugins/Interfaces) in which you can implement in your main class to interact with various game events.  For example, to change the size of Mario when your energy bar reaches zero, you can implement the `IEnergyEventHandler` interface and use the `EnergyDidReach0` function to change the size:
```csharp
internal class MainClass : SM64BSPlugin, IEnergyEventHandler
{
    ...

    public void EnergyDidReach0()
    {
        SM64Context.SetScaleFactor(0.5f);
    }
}
```

## Conclusion
After you're satisfied with your plugin, build it, run the game, and choose your plugin from the mod menu to see it in action in a map. \
If you would like to see an example plugin, check out [CustomPlatformsMario](https://github.com/ckosmic/CustomPlatformsMario) which uses the CustomPlatforms mod to spawn a controllable Mario and add collision to the platform.