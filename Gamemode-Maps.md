Using the Fusion SDK, you are able to add Gamemode integration into your Marrow levels. This includes features such as custom spawn points, music, logos, team names, events, and more.

# Gamemode Markers
In PVP Gamemodes, it is necessary for your level to have multiple spawn points.
Gamemode Markers provide this functionality.

![Markers](https://i.imgur.com/558O9ZJ.png)

### Adding a Gamemode Marker
To add a Gamemode Marker, simply add the component to an empty GameObject. You will then be greeted with the following prompt:

![Marker Warning](https://i.imgur.com/SXiKCTP.png)

If you would like to set a specific team for the marker, click "Add LifeCycleEvents". Then, your marker should look like this:

![Marker Setup](https://i.imgur.com/TpYHg8V.png)

The LifeCycleEvent is used by Fusion to inject the team reference, so you can ignore it.
If you have referenced the Fusion Content pallet, you can use the following team BoneTags:

* Lakatrazz.FusionContent.BoneTag.TeamLavaGang
* Lakatrazz.FusionContent.BoneTag.TeamSabrelake

To use the BoneTag, copy the barcode into the Team Tag field.
If making a custom Gamemode with the code SDK, you can use your own BoneTags.

# Gamemode Crate Spawners
You may want weapons, items, or other props to spawn and despawn upon Gamemode start/stop.
To achieve this functionality, you can use Gamemode Crate Spawners.

![Weapons](https://i.imgur.com/I9X5O4T.png)

### Adding a Gamemode Crate Spawner
In order to add a Gamemode Crate Spawner, simply add the Gamemode Crate Spawner component to an existing Crate Spawner, as shown:

![Gamemode Crate Spawner](https://i.imgur.com/cUFzJZc.png)

Once done, this will automatically handle the Crate Spawner being spawned and despawned upon Gamemode start/stop.
Also, the script should turn the Crate Spawner into Manual Mode, but if it doesn't, make sure that Manual Mode is on.