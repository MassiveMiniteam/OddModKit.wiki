## Folder structure
For the **Content**:
* Content
  * LOC
    * This is the whole game
  * Mods
    * TestModA
    * TestModB
## ModBase
ModBase is the entry point of every mod. It needs to be implemented in a blueprint called "ModBase".<br>
You can implement **OnModEnabled** and **OnModDisabled** to react to the mod beeing loaded and unloaded. Like changing CDOs or something else. <br>
**OnModEnabled** will be called as soon as the mod is loaded so already in the main menu and not on savegame load.

**ModSimulationActorClasses** is a list you can set for ModSimulationActors that should be spawned.<br>
When you load a savegame that was saved without your mod, it will spawn those actors (or on a new game respectively).<br>
This is where you should put your mods savegame data for gameplay.

**ModSettingsClass** class you can override to implement custom settings for your mod. The **ModSettingsWidgetClass** will will appear in the Settings/Mods screen to change those settings.<br>
This is for savegame data across savegames.

You can call the **RegisterObjectForOverride** function to serialize objects before modifying them. They will automatically be restored when your mod is disabled.<br>
Similarly you can use **Override Object Paths** to override existing assets in the game with your own. This is useful if you want to change StatContainers for rebalancing or generally change DataAssets. This feature is a bit experimental and might not correctly work for more complex assets.

## ModSettings
## ModSettingsWidget
## ModSimulationActor