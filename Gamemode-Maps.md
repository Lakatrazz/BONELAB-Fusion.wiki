Using the Fusion SDK, you are able to add Gamemode integration into your Marrow levels. This includes features such as custom spawn points, music, logos, team names, events, and more.

# Gamemode Markers
In PVP Gamemodes, it is necessary for your level to have multiple spawn points.
Gamemode Markers provide this functionality.

![Markers](https://i.imgur.com/558O9ZJ.png)

### Adding a Gamemode Marker
To add a Gamemode Marker, simply add the component to an empty GameObject. You will then be greeted with the following prompt:

![Marker Warning](https://i.imgur.com/SXiKCTP.png)

If you would like to set a specific team for the marker, click "Add LifeCycleEvents". Then, your marker should look like this:

![Marker Setup](https://i.imgur.com/zSHfZ5r.png)

In order to set the team of the marker, you can use the following buttons:

* Set Team LavaGang
* Set Team Sabrelake

Note that when setting a specific Team, the marker will still function for Gamemodes that don't use Teams, such as regular Deathmatch. This means you do not need to duplicate your markers for Team Deathmatch and Deathmatch, or other Gamemodes that use spawn points.

On the contrary, if you don't set a Team, that marker will function for all Teams. This can be useful for maps that have areas anyone should be able to spawn in.

If making a custom Gamemode with the code SDK, you can copy your own BoneTag into the Team Tag field.

# Gamemode Team Settings
If you want to change the name or logo of a team, you can use Gamemode Team Settings.

### Adding Gamemode Team Settings
Similar to a Gamemode Marker, add the Gamemode Team Settings to an empty GameObject, then click "Add LifeCycleEvents". Once done, the script should look like this:

![Team Setup](https://i.imgur.com/kvOnJi2.png)

Once you click either "Add Team LavaGang" or "Add Team Sabrelake", the "Team Overrides" field should add it like so:

![Team LavaGang](https://i.imgur.com/DJpSEo0.png)

To add overrides, you can change the following fields:

* Override Name
    * This changes the display name of the team.
* Override Logo
    * This changes the head logo of the team.

Once setup, as long as Gamemode Team Settings is in your map, your overrides should apply.

# Gamemode Music Settings
Most Gamemodes have music playing through their duration. If you would like to change the music, you can use Gamemode Music Settings.

### Adding Gamemode Music Settings
Similar to the other settings scripts, add the Gamemode Music Settings to an empty GameObject, then click "Add LifeCycleEvents". Once done, the script should look like this:

![Music Setup](https://i.imgur.com/85LQ251.png)

You may notice that each song override is a string. This is because the overrides reference the Barcode of a MonoDisc.

If you do not know what a MonoDisc is, check out the [MarrowSDK Wiki.](https://github.com/StressLevelZero/MarrowSDK/wiki/MonoDiscs)

To get the Barcode of a MonoDisc, you can select it in the AssetWarehouse. Then, you can copy it from the Barcode field:

![MonoDisc Barcode](https://i.imgur.com/f99FD36.png)

Once copied, you can paste it into your desired song override slot.
After being setup, as long as the Gamemode Music Settings is in your map, your overrides should apply.

# Gamemode Player Settings
You may want to force a specific avatar or health on the players in your map. For this, you can use Gamemode Player Settings.

### Adding Gamemode Player Settings
First, add the Gamemode Player Settings script to an empty GameObject. Next, click "Add LifeCycleEvents". Once done, the script should look like this:

![Player Setup](https://i.imgur.com/inEprHb.png)

To add overrides, you can change the following fields:

* Avatar Override
     * This is an avatar Barcode that every player will be forced into when a Gamemode is running.
* Vitality Override
     * This is the vitality (health) that every player will have when a Gamemode is running.

# Gamemode Crate Spawners
You may want weapons, items, or other props to spawn and despawn upon Gamemode start/stop.
To achieve this functionality, you can use Gamemode Crate Spawners.

![Weapons](https://i.imgur.com/I9X5O4T.png)

### Adding a Gamemode Crate Spawner
In order to add a Gamemode Crate Spawner, simply add the Gamemode Crate Spawner component to an existing Crate Spawner, as shown:

![Gamemode Crate Spawner](https://i.imgur.com/cUFzJZc.png)

Once done, this will automatically handle the Crate Spawner being spawned and despawned upon Gamemode start/stop.
Also, the script should turn the Crate Spawner into Manual Mode, but if it doesn't, make sure that Manual Mode is on.

# Death Triggers
Although the SDK does not provide this functionality, Fusion has a script that allows you to create triggers that kill the player.
This can be useful for areas you do not want players entering or killing the player when they fall out of bounds.

To create a death trigger, just add the Death Trigger script to an object with a trigger collider, like so:

![Death Trigger](https://i.imgur.com/EaHdTW0.png)

Now when the player enters the trigger, the player will die.
This only works while in a server, so it is not a suitable replacement for maps that don't require Fusion.