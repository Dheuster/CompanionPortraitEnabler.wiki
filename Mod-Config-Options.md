# Mod Config Options

After installing the mod, when you run WOTR, the mod will create a config file for the mod located at:

```
%LocalAppData%/../LocalLow/Owlcat Games/Pathfinder Wrath Of The Righteous/Modifications/NPCCustomPortraitEnabler_Data.json
```

By default, the contents will look like:

```json5
{
    "Documentation":"Subdir property should not have slashes!",
    "Disabled":false,
    "LogDebug":false,
    "CreateIfMissing":false,
    "LastLoadTime":"##/##/#### ##:##:## ?M",
    "SubDirectory":"πpcPortraits"
}
```

It might all exist on one line, but the content should look similar. 

- **Documentation** : Not really an option. Just a note for people who get this mod from a site other than github. It provides a link to this wiki page.  

- **Disabled** : If you set this to true, the mod will not do anything. IE: It wont intercept requests for portraits and return alternative versions. The mod will still technically run and use memory, but wont impact the game play.

- **LogDebug** : When enabled, the mod will log lots of information regarding the in-party companions. This is not only useful for debugging, but also useful for users who wish to create rule files. The companion reports added to the logs include information and field names that can be used in the creation rules. 

- **CreateIfMissing** : If a portrait is requested and there is NOT an override for it in the πpcPortraits directory, should the mod create a place holder directory for the resource. Enable this to discover resource names (Options for portraits the mod can intercept and override).

- **LastLoadTime** : When was the last time the game was started and the mod successfully loaded. Even when the mod is marked as Disabled (See setting above), this timestamp will still get updated if the game doesn't throw an exception attempting to load the mod. This is mostly for developer testing purposes.

- **SubDirectory** : The most important config option. This indicates what directory under Portraits the mod should use to search for npc portrait overrides. This setting exists so that npc portrait pak creators can create unique folder names for their paks and then users can switch between paks by simply tweaking/editing this setting. So for example, suppose you download 3 portrait packs and extract them to your Portraits directory. Something like:

```
    .../Portraits/πpcPortraits/.....
    .../Portraits/anAwesomeNPCPortraitPak/.....
    .../Portraits/anAmazingNPCPortraitPak/.....
    .../Portraits/aQuestionablyMatureNPCPortraitPak/.....
```

If you wish to switch from using "πpcPortraits" to another pack without clobbering the contents of ""πpcPortraits", just update the SubDirectory setting inside NPCCustomPortraitEnabler_Data.json. Point it at the pack you wish to use. In the example, maybe change from "πpcPortraits" to "anAmazingNPCPortraitPak". Next time you start the game, it will be pulling portraits from the other folder.

**Important** : _The mod assumes the SubDirectory option does not contain any slashes (additional sub-directories). If you add slashes, you may break the mod and by extension, the game. So don't put slash (forward or backward) in the name of the subdirectory. In fact, you should stick to non-whitespace characters for best compatibility. (Avoid spaces)._ 