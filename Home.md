<hr>
<h1 align="center">Pathfinder : Wrath of the Righteous<br>Companion Portrait Enabler Wiki</h1>


<h3 align="center">QUICK SUMMARY</h3>

Mod allows easy portrait customization of any NPC or Party Member while also providing advanced features for companions such as custom avatars (body models) and user defined rules for deciding when portraits/avatars should display.


<hr>
Table of Contents
<hr>
1. <a href="#Overview">Overview</a><br>
2. <a href="#Installation">Installation</a><br>
3. <a href="#Details">Details</a><br>
4. <a href="#AdvancedInstallation">Advanced Installation</a><br>
5. <a href="#Settings">Settings</a><br>
6. <a href="#Usage">Usage</a><br>
7. <a href="#BodyJsonFormat">Body.json Format</a><br>
8. <a href="#RuleJsonFormat">Rule.json Format</a><br>
9. <a href="#RuleProperties">Rule Properties</a><br>
10. <a href="#Uninstall">Uninstall</a><br>
<a id="Overview"/>
<hr>
<h3>I. Overview</h3>
<hr>

<b>A. Portraits:</b>

  This mod allows you to easily customize the portraits of various characters 
  in WOTR with advanced features provided specifically for companions.

<b>B. Bodies:</b>

  Mod supports body and appearance changes for companions by placing/including
  a human-readable body.json file in the folder containing the portrait of the
  companion. The body will be loaded/applied along with the portrait. A boon
  for Portrait Pak authors who don't want to be limited by the typical in-game
  model associated with the companion. 

<b>C. Rules:</b>

  In addition to portraits and bodies, mod supports rules that allow users to 
  define multiple portraits and bodies for each companion and a rule will 
  determine when the portrait/body is used. This can potentially allow some 
  interesting behaviors like:

* Portrait/Appearance can change based on companion class selection choices as they level up. 
* Portrait/Appearance can change based on companion items/armor worn. See changes to both portrait and body occure as they add and remove items.
* Portrait/Appearance can change based on quest state.
* Portrait/Appearance can change for specific dialogs.
* Portrait/Appearance can change when combat begins/ends. Maybe your companions drop the visor, put on a helmet or put on a hood in combat, but you like to see their face outside combat
* Portrait/Appearance can change mid-combat based on health. Watch the face display a bloody lip, broken nose, blood splatters or maybe just have a red tint set in as the health drops. 
* Portrait/Appearance can change based on the presence of numerous facts/tags associated with the Companions.
* Many, many... more. 

<a id="Installation"/>
<hr>
<h3>II. Installation</h3>
<hr>

Typically one would install this just before or at the same time as an NPC Portrait Pak. 

1. Download the latest build from <a href="https://www.nexusmods.com/pathfinderwrathoftherighteous/mods/507">Nexus Mods</a>

2. Start -> Windows System -> File Explorer

3. In the Location Bar, enter:

    `%APPDATA%\..\LocalLow\Owlcat Games\`

4. Hit enter to resolve and go to the directory. 

5. Copy/Paste CompanionPortraitEnabler_v1.7z into the folder above.

    Within the folder "Owlcat Games" you should now see two items: The folder "Pathfinder Wrath Of The Righteous" and the file you just copied in/saved:
    `...\Pathfinder Wrath Of The Righteous`<br>
    `...\CompanionPortraitEnabler_v1.7z`

6. Right click the file and select "7-Zip" -> Extract Here

    - If this is the first mod you have ever installed, you shouldn't see any overwrite prompts. 
    - If you have installed mods in the past, there may be contention with "OwlcatModificationManagerSettings.json". If you are prompted to overwrite that file, select "No" and manually update it (See Advanced Installation below). If you are prompted to overwrite any files other than "OwlcatModificationManagerSettings.json" consider cancelling and following the Advanced Installation instructions. 
    - The Advanced Install directions are more detailed and geared towards helping users avoid breaking other mods. If this is the only WOTR mod you have installed, then you can just hit "Yes to all" and be on your way as there is no danger of breaking another mod.

7. Your done. Now go and download a companion pak so you can actually see it in action. I recommend starting with the CPE showcase mod: 

    <a href="https://www.nexusmods.com/pathfinderwrathoftherighteous/mods/508">Attractive Companions for CPE</a>

More information regarding how to setup your own portraits for companions or define your own bodies, rules and make your own paks is detailed below or in other areas of this wiki.

<a id="Details"/>
<hr>
<h3>III. Details : Portraits</h3>
<hr>

By default, the mod monitors portrait requests made by the game engine. When one is detected, it checks the folder:

`{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\`

The mod looks inside "πpcPortraits" for a folder that matches the name of the requested portrait. When found (with validated contents), the mod returns the local override portrait instead of the games default portrait.

<i>Notes:</i>

    {WOTR_CONFIG_FOLDER} normally translates to the following path: 
                                                                          
        %APPDATA%\..\LocalLow\Owlcat Games\Pathfinder Wrath Of The Righteous\

Portrait interception allows users to override the portraits of most in-game characters with simple folder naming conventions and file drops similar to the way users can add portrait options for the player.

Example:

When you meet Seelah, the game will request "Seelah_Portrait". The mod intercepts the request and checks for a folder named:

`{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Seelah_Portrait\`

If found, it will verify the 3 files below:

   ...\Portraits\πpcPortraits\Seelah_Portrait\Fulllength.png
   ...\Portraits\πpcPortraits\Seelah_Portrait\Medium.png
   ...\Portraits\πpcPortraits\Seelah_Portrait\Small.png

If all files are valid, they will be loaded and returned in place of the games normal image for Seelah. 

<i>Notes:

    The game engine expects PNG format with the following dimensions

        Fullength.png -> 692 pixels wide x 1024 pixels tall
        Medium.png    -> 330 pixels wide x 432  pixels tall
        Small.png     -> 185 pixels wide x 242  pixels tall
</i>

<hr>
<h3>III. Details : Bodies</h3>
<hr>

Following the same process as above, if a portrait folder contains a body.json, the contents are parsed and an attempt is made to apply the appearance to the associated NPC.

`...\Portraits\πpcPortraits\Seelah_Portrait\body.json`

This system always works with companions, however, non-companion characters are typically baked into the game in such a way that their appearance can not be altered. You can attempt to put a body.json in the folders of non-companion NPCs and the mod will attempt to apply it, but it doesn't typically work.

This mod treats portrait and body overrides independently. You can have a body.json in a Portrait folder without any portraits and it will still get applied.

<b>Q:</b> <i>How do I obtain/create/update a body.json file?</i>

When you save, load or transition between areas, CPE saves off snapshots of game resources to the directory:

`{WOTR_CONFIG_FOLDER}\Portraits\πpcSnapshots`

This includes the current body.json for each party member as well as files detailing in game items, objects and party stats. Use these as a reference to create and build your own bodies.

A more comprehensive listing of body file format and properties can be below. 

<hr>
<h3>III. Details : Rules</h3>
<hr>

If a portrait request is made and the associated NPC is a member of the party (either traveling with you or not), after processing the portrait folder, the mod will search for sub-folders containing rules. 

<b>A. Portrait Rules:</b>

Mod will search for subfolders that begin with the prefix "portrait". If found, it will confirm the existence of 3 images and a rule.json. For example, Seelah_Portrait may look like this:

    ...\πpcPortraits\Seelah_Portrait\FullLength.png
    ...\πpcPortraits\Seelah_Portrait\Medium.png
    ...\πpcPortraits\Seelah_Portrait\Small.png
    
    ...\πpcPortraits\Seelah_Portrait/portrait_01\FullLength.png
    ...\πpcPortraits\Seelah_Portrait/portrait_01\Medium.png
    ...\πpcPortraits\Seelah_Portrait\portrait_01\Small.png
    ...\πpcPortraits\Seelah_Portrait\portrait_01\rule.json
    
    ...\πpcPortraits\Seelah_Portrait\portrait_02\FullLength.png
    ...\πpcPortraits\Seelah_Portrait\portrait_02\Medium.png
    ...\πpcPortraits\Seelah_Portrait\portrait_02\Small.png
    ...\πpcPortraits\Seelah_Portrait\portrait_02\rule.json

When game events fire, the sub-folders are evaluated in alphanumeric order. First sub-folder with a rule that evaluates to true wins. So above, portrait_01 would be evaluated first. If the rule evaluates to true, that portrait would be displayed. If it evaluated to false, portrait_02 would be evaluated. If all rules fail, the mod falls back to the parent directory and uses the portrait defined there. 

Because of the fallback behavior, in order for portrait rules to work, there MUST be 3 valid images in the original portrait folder. In the example above, "Seelah_Portrait" is the original portrait folder. So if it was missing one of those 3 PNG Image files, the rule sub-folders would be ignored.

<i>Notes:

    All rules, portraits and body definitions are stored in memory after
    they are initially read from disk. This is to help performance and
    prevent excessive hard-drive usage during game-play. 
</i>


<b>B. Bodies Rules:</b>

Mod will search for sub-folders that begin with the prefix "body". If found, it will confirm the existence of a body.json and a  rule.json. For example, Seelah_Portrait may look like this:

    ...\πpcPortraits\Seelah_Portrait\body.json
    
    ...\πpcPortraits\Seelah_Portrait\body_01\body.json
    ...\πpcPortraits\Seelah_Portrait\body_01\rule.json
    
    ...\πpcPortraits\Seelah_Portrait\body_02\body.json
    ...\πpcPortraits\Seelah_Portrait\body_02\rule.json

When game events fire, the sub-folders are evaluated in alphanumeric order. First sub-folder with a rule that evaluates to true wins. So above, body_01 would be evaluated first. If the rule evaluates to true, that body would be displayed. If it evaluated to false, the next body directory would be evaluated. If all rules fail, the mod falls back to the parent folder and uses the body defined there. 

Because of the fallback behavior, in order for body rules to work, there MUST be a valid body.json in the parent folder or all body* sub-directories will be ignored. 

<i>Notes:
        
    Portraits and Bodies use the same "{NPCNAME}_Portrait" parent folder,
    but they function independently. This decision was made to maximize
    flexibility.
</i>

<b>Q:</b> <i>How do I obtain/create/update a rule.json file?</i>

When you save, load or transition between areas, CPE saves off snapshots of game resources to the directory:

`{WOTR_CONFIG_FOLDER}\Portraits\πpcSnapshots\`

The party_info.txt file in particular includes party state. Next to most stats and items is a small condition snippet of what you would use to add a condition based on that stat/item. Use these as a reference to create and build your own rules.

A more comprehensive listing of recognized rule properties and rule file format can be found on the wiki. 

<a id="AdvancedInstallation"/>
<hr>
<h3>IV. Advanced Installation</h3>
<hr>

Here we walk you through an alternative way to install the mod that sidesteps some of the issues that users have with things like folder creation or conflicts with other mods.

1. Download the latest build from <a href="https://www.nexusmods.com/pathfinderwrathoftherighteous/mods/507">Nexus Mods</a>

2. Start -> Windows System -> File Explorer

3. In the Location Bar, enter:
   
    `%APPDATA%\..\LocalLow\Owlcat Games\Pathfinder Wrath Of The Righteous`

4. If all is well, you should see folders\files that look similar to:

    `+-Saved Games                                                             `<br>
    `+-Screenshots                                                             `<br>
    `+-Unity                                                                   `<br>
    `combatLog.txt                                                             `<br>
    `GameLog.txt                                                               `<br>
    `GameLogFull.txt                                                           `<br>
    `general_settings.json                                                     `<br>
    `Player.log                                                                `<br>

    <i>Notes:<br>
        `You may also see a "Portraits" directory if you have installed custom portraits in the past.`<br>
        `You may also see a "Modifications" directory if you have installed mods in the past.`<br>
        `You may also see "OwlcatModificationManagerSettings.json" if you have installed mods before.`<br>
    </i>

5. <i>OPTIONAL</i>: If you do NOT see OwlcatModificationManagerSettings.json file, create it:

  - Right click "general_settings.json" and select "Copy"
  - Right click the background and select "Paste"
  - Rename the copied file to "OwlcatModificationManagerSettings"
  - Double click "OwlcatModificationManagerSettings" to edit
  - Within Notepad (or whatever editor you have configured)
    - Select all (CTRL+A works in most windows apps)
    - Delete (Hit the delete key)
    - Paste the following:

    `{                                                                         `<br>
    `    "EnabledModifications": ["CompanionPortraitEnabler"]                    `<br>
    `}                                                                         `<br>

6. <i>OPTIONAL</i>: If you DO SEE OwlcatModificationManagerSettings.json file, edit it:

  - Double click the file "OwlcatModificationManagerSettings" to edit
  - Add "CompanionPortraitEnabler" to the list of enabled modifications. It should look something like:

    `{                                                                         `<br>
    `    "EnabledModifications": ["<MOD1>","<MOD2>","CompanionPortraitEnabler"]`<br>
    `}                                                                         `<br>

7. If you do NOT see a Modifications Folder you will need to create it:
  - Right click the background and selecting "New -> Folder".
  - Name the New Folder "Modifications"

8. If you do NOT see a Portraits Folder, you should create it:
  - Right click the background and selecting "New -> Folder".
  - Name the New Folder "Portraits"

9. Confirm: In the Location Bar, enter:

    `%APPDATA%\..\LocalLow\Owlcat Games\Pathfinder Wrath Of The Righteous`

    You should see something like this:

    `+-Modifications                                                           `<br>
    `+-Portraits                                                               `<br>
    `+-Saved Games                                                             `<br>
    `+-Screenshots                                                             `<br>
    `+-Unity                                                                   `<br>
    `combatLog.txt                                                             `<br>
    `GameLog.txt                                                               `<br>
    `GameLogFull.txt                                                           `<br>
    `general_settings.json                                                     `<br>
    `OwlcatModificationManagerSettings.json                                    `<br>
    `Player.log                                                                `<br>

10. Using 7-Zip open the file CompanionPortraitEnabler_v?.7z wherever you saved it. 

11. Drag and drop the folder "CompanionPortraitEnabler" to the Modifications folder you created above. Under the modifications directory you should now see something like:

    `+-Modifications                                                           `<br>
    `|  +-CompanionPortraitEnabler                                             `<br>
    `+-Portraits                                                               `<br>
    `+-Saved Games                                                             `<br>
    `+-Screenshots                                                             `<br>
    `+-Unity                                                                   `<br>
    `combatLog.txt                                                             `<br>
    `GameLog.txt                                                               `<br>
    `GameLogFull.txt                                                           `<br>
    `general_settings.json                                                     `<br>
    `OwlcatModificationManagerSettings.json                                    `<br>
    `Player.log                                                                `<br>

12. Done. When you start the game up, the mod will notice the missing directories and settings file and auto-create them. 


<a id="Settings"/>
<hr>
<h3>V. Settings</h3>
<hr>

<b>A. Location</b>

1. Start -> Windows System -> File Explorer
2. In the Location Bar, enter:
   
    `%APPDATA%\..\LocalLow\Owlcat Games\Pathfinder Wrath Of The Righteous\Modifications`

3. Within you will see the settings file for CompanionPortraitEnabler:

    `CompanionPortraitEnabler_Settings.json`

    Open this file up with your favorite text editor. (Double click may work)

    <i>Notes:<br>
    `If you used the Advanced Install Direction, it will not appear until after`<br>
    `you have started the game post-install.                                   `<br>

A typical Settings file looks like this:

    {
      "general": {
        "Name": "Companion Portrait Enabler",
        "Website": "https://www.nexusmods.com/pathfinderwrathoftherighteous/mods/507",
        "Comments": "source: https://github.com/Dheuster/CompanionPortraitEnabler/"
      },
      "portraitSettings": {
        "PortraitHome": "πpcPortraits",
        "AllowPortraits": "True",
        "AllowPortraitRules": "True",
        "CreateMissingFolders": "False"
      },
      "bodySettings": {
        "AllowBodies": "True",
        "AvoidNudity": "True",
        "AutoScale": "True",
        "AllowBodyRules": "True"
      },
      "snapshotSettings": {
        "SnapshotHome": "πpcSnapshots",
        "AllowPartyInfo": "True",
        "AllowDialogueInfo": "True",
        "AllowEquipmentInfo": "True",
        "AllowBodySnapshots": "True"
      },
      "logging": {
        "LogTrace": "False",
        "LogDebug": "False"
      },
      "permissions": {
        "AllowShortcutCreation": "False"
      },
      "UninstallMode": "False",
      "Disabled": "False"
    }


<b>B. Values</b>

CompanionPortraitEnabler Supports the following settings:

1. <b>PortraitHome:</b>

    This value tells the mod where to look for portraits, bodies and rule file overrides. The mod always appends "{WOTR_CONFIG_FOLDER}\Portraits\" to the value. If the value contains 2 or more periods in a row, it is considered invalid and the default will be used.  

    default: "πpcPortraits"

2. <b>AllowPortraits:</b>

    Mostly for debugging, if set to false it tells the mod to ignore portraits and portrait rules and only process bodies and body rules. 

    default: "True"

3. <b>AllowPortraitRules:</b>

    Mostly for debugging, if set to false it tells the mod to skip the processing of the rules directories. So even if you have the "full" version of a portrait pak, when this is false, it will treat the pak as if it has no portrait rules. 

    default: "True"

4. <b>CreateMissingFolders:</b>

    When the game engine request a portrait, the mod looks for a folder named after the portrait. Normally the mod does not create directories, but if this is set to true, the mod will create a directory for every requested resource that it couldn't find under the portrait home. This can be used to discover what portraits can be overridden.

    default: "False"

5. <b>AllowBodies:</b>

    Mostly for debugging, if set to false, it tells the mod to ignore body.json files, and by extension any rules that may have been associated with them. 

    default: "True"

6. <b>AvoidNudity:</b>

    If this value is set to false and you install a portrait pak that does not include undergarments in the "minimal" outfits, then you will see nude avatars when you remove the armor of your companions. When true, the mod confirms undergarments in the minimal outfit and adds them if they are missing (ensuring the biggest surprise you will see is seeing someone's bathing suit). 

    default: "True"

7. <b>AutoScale:</b>

    Mods that make use of the "desiredScale" body property can run into bugs with spells like Enlarge/Reduce person as these spells always change the size based on the companions ORIGINAL size. So if Ember is scaled down to 50%, reduce person will actually make her appear larger. To get around this, pak authors can set this value to False in their pak override symbolizing that they will manage the size of scaled NPCs using rules instead of relying on the game engine. 

    default: "True"

8. <b>AllowBodyRules:</b>

    Mostly for debugging, if set to false it tells the mod to skip the processing of the body rule directories. So even if you have the "full" version of a portrait pak, when this is false, it will treat the pak as though it has no bodies. 

    default: "True"


9. <b>SnapshotHome:</b>

    A directory under the Portraits folder where CPE will store resource, body and rule information when you load, save or change areas. What actually gets saved is determined by individual snapshot settings (see below).  

    default: "πpcSnapshots"

10. <b>AllowPartyInfo:</b>

    When you load/save or change areas, do you want CPE to save the party_info.txt file to your SnapshotHome. Users with slower hard-drives may wish to disable this option to minimize in game loading delays.

    default: "True"

11. <b>AllowDialogueInfo:</b>

    As you play the game, any time you have a conversation with someone, CPE stores the conversion information to a dialog_info.txt file within your SnapshotHome. Unlike other files which are re-written, the dialog_info.txt is appended to. It doesn't grow fast, but it does steadily grow. If you wish to not record dialog info (because you don't plan on creating rules for example), then you can disable this option by setting it to false.
    
    default: "True"

12. <b>AllowEquipmentInfo:</b>

    CPE caches the recently requested/loaded equipment ids and writes them out to an equipment_info.txt file within your SnapshotHome when you load/save or change areas. The cache only grows, but resets when you quit the game. So the longer you play in a single sessions, the more items you will see. 

    Items in this generated list are useful for understanding what sort of options you have for decorating Companion appearances. You will see things like heads, hair, tails, wings, etc... Many of which can be added to your companions if you desire. 

    default: "True"

13. <b>AllowBodySnapshots:</b>

    When you load/save or change areas, CPE generates the file: 

    `{party_member_name}_body.json                                             `<br>
    
    For each party memeber and includes all the items/models which make up their current appearance. You can literally copy/past this into a companions portrait directory, rename it to body.json and it will work. You can also play around with removing things or swapping things between files.

    default: "True"

14. <b>LogDebug:</b>

    Causes CPE to print out debug information to the games GameLogFull.txt typically located at: 

    `%APPDATA%\..\LocalLow\Owlcat Games\Pathfinder Wrath Of The Righteous\GameLogFull.txt`

    You do NOT need to enable this to see ERRORS. ERRORS will always log to the file above. Debug logs include useful feedback to a developer that the mod is working without being excessive. Most users will not want or need to turn this on. 

    default: "False"

15. <b>LogTrace:</b>

    Causes CPE to print out a LOT of information to the games GameLogFull.txt typically located at: 

    `%APPDATA%\..\LocalLow\Owlcat Games\Pathfinder Wrath Of The Righteous\GameLogFull.txt`

    This is used for development and debugging and causes a massive amount of fileIO during game play, slowing things down. So most users will want to leave this turned off. 

    default: "False"

16. <b>AllowShortcutCreation:</b>

    When true, the mod will attempt to make some ease-of-use shortcuts when the game starts up. Mainly:

    `Documents\Owlcat Games  -> Links To -> %APPDATA%/../LocalLow/Owlcat Games/                  `<br>
    `                                                                                            `<br>
    `<WOTR_CONFIG_FOLDER>\NPCPortraits -> Links to -> <WOTR_CONFIG_FOLDER>\Portraits\πpcPortraits`<br>
    `                                                                                            `<br>
    `<WOTR.Game.Install.Dir>\Config -> Links to -> <WOTR_CONFIG_FOLDER>                          `<br>

    default: "False"

17. <b>Disabled:</b>

    When true, the mod will still be loaded by WOTR, but after initialization, it will promptly un-register for all events and shut down. 

    default: "False"

18. <b>UninstallMode:</b>

    When true, the mod will still run with the game, however it only stays memory resident so that it can update any games you load/re-save. In this mode the mod will relink companion portraits from external files back to their original game resources. Ideally if one was uninstalling CPE, they would set this to true and load+save any games they wished to salvage the portraits on before removing the mod.

    default: "False"

<b>C. Overrides</b>

CompanionPortraitEnabler supports the idea of a second config file which can act as an override file. On startup, CPE tries to load both of these files:

    {WOTR_CONFIG_FOLDER}\Modifications\CompanionPortraitEnabler_Settings.json
    {WOTR_CONFIG_FOLDER}\Modifications\CompanionPortraitEnabler_Overrides.json

The first file (CompanionPortraitEnabler_Settings.json) is controlled by users. For example, a user would edit that file if they wanted to change avoidNudity settings or turn on UninstallMode. It provides baseline values for how CPE works. 

The second file (CompanionPortraitEnabler_Overrides.json) is provided/controlled by pak authors. This is what makes CPE portrait paks so easy to install. The pak can include its config information so that when you "Extract Here", the config is updated for you so you don't have to do anything else...

Overrides take priority over Settings, but they are also normally minimal, only including path info for where the pak's images can/will be found. 

<a id="Usage"/>
<hr>
<h3>VI. Usage</h3>
<hr>

There are several ways to use this mod. 

<b>A. Downloading and Installing Portrait Packs</b>
    
The most common use is to support other NPC Portrait Packs downloaded from the internet. Portraits take up a lot of space on your computer when extracted. So this mod was built around the assumption that most users will only want 1 portrait pack extracted at any given time. (Leaving the others in an archived state).

If a portrait pack is designed for CPE, then it will be super simple to install: Drop the archive in the "Owlcat Games" folder, right click the file and select "Extract Here".  
 
However not all portrait paks are made for CPE. In that case, you may have to setup the directory structure and place the portraits yourself. See the next section for details. 

<b>B. Pick and Choose your own Portraits:</b>

If you are using portraits that were not designed for CPE or if you are putting together your own portrait pak, there is a certain layout that CPE requires.

1. Companion Folders

    The mod expects all portraits to reside in a directory under the {WOTR_CONFIG_DIRECTORY}\Portraits. The mod is configured to use the sub-directory "πpcPortraits" by default. So if you haven't installed an NPC Portrait Pak, the mod will be looking for portraits under:

    `{WOTR_CONFIG_DIRECTORY}\Portraits\πpcPortraits\    `

    When setting up your own custom portraits, it is recommended to use the local default directory. One way to ensure an NPC Portrait Pak isn't interfering is to delete the following file if it exists: (or rename it)

    `{WOTR_CONFIG_DIRECTORY}\Modifications\CompanionPortraitEnabler_Overrides.json`

    This will cause the mod will go back to default behavior.  
    
    Here is a list of some well known NPC/Companions that the mod typically ends up intercepting:

    `NPCS:                                                                       `<br>
    `                                                                            `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Anevia_Portrait\                `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\GalfreyYoung_Portrait\          `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\MinaghoFemaleDemon_Portrait\    `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Staunton_Portrait\              `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\HulrunHumanInquisitor_Portrait\ `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Irabeth_Portrait\               `<br>
    `                                                                            `<br>
    `COMPANIONS:                                                                 `<br>
    `                                                                            `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Arueshalae_Portrait\            `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\ArueshalaeEvil_Portrait\        `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Camellia_Portrait\              `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Daeran_Portrait\                `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Ember_Portrait\                 `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Greybor_Portrait\               `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Lann_Portrait\                  `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\NenioFox_Portrait\              `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\NenioHuman_Portrait\            `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Regill_Portrait\                `<br>
    `{WOTR_CONFIG_FOLDER/\Portraits\πpcPortraits\Seelah_Portrait\                `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Sosiel_Portrait\                `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Wenduag_Portrait\               `<br>
    `{WOTR_CONFIG_FOLDER}\Portraits\πpcPortraits\Woljif_Portrait\                `<br>

    As I find time to actually play and complete the game, I will update this list 

2. Packs (Paks)

    An NPC Portrait Pack designed for CPE is likely to have npc portrait directories already exposed. Attractive Companions for CPE, the mods showcase pak, includes most (non-secret) companion options and a few NPCs that you meet early in the game. However that Pack is far from comprehensive.

    One thing that separates a pak you install from the work you are doing locally on your own computer is the Config setting "PortraitHome". This is the property that controls the root directory that CPE uses when searching for portraits. Most portrait paks will overwrite the value with a locally installed "CompanionPortraitEnabler_Overrides.json" file that clobbers whatever you had before. 

3. Discovery: 

    Companion Portrait Enabler has a number of settings (outlined in the previous section) that cause the mod to output snapshot data to a special directory for review by the user. This is the primary way of obtaining information for use within body.json and rule.json files. You can also set "CreateMissingFolders" to "True". This will cause the mod to create folders for any requested portraits that don't exist. Note that the folders will be created in the current "PortraitHome" root directory. So if you have an override installed, they may not go where you expect. Alternatively, you could turn on Debug logging and look through the GameLogFull.txt to see the name of requested portrait directories.   

<b>C. Creating your own Portrait Pak</b>

If you put together your own cool portrait collection under "πpcPortraits" and wish to share with others, you can do so. (Though make sure you get permission from image authors or at a minimum give credit). 

1. Create a throw-away temporary directory on your desktop by right clicking the background and selecting "New -> Folder". Name it whatever you want.
2. Open the temporary folder you created on your desktop by double clicking on it.
3. Right click the background and select "New Folder". Name the new folder "Pathfinder Wrath Of The Righteous"
4. Open the new "Pathfinder Wrath Of The Righteous" temportary folder. 
5. Right click the background and select "New Folder", name the inner folder "Portraits". 
6. Right click the background (again) and select "New Folder", name the inner folder "Modifications".
7. Open the inner "Modification" folder, right click the background and select -> "New" -> "Text Document"
8. Name the Text Document "CompanionPortraitEnabler_Overrides.json"
9. Open the CompanionPortraitEnabler_Overrides.json file and paste the following:

    `{                                                                      `<br>
    `                                                                       `<br>
    `  "general": {                                                         `<br>
    `    "Name": "NAME_OF_YOUR_PAK",                                        `<br>
    `    "Website": "http://change.me.com/...",                             `<br>
    `    "Comments": "EXPLANATION OF PAK"                                   `<br>
    `  },                                                                   `<br>
    `  "portraitSettings": {                                                `<br>
    `    "PortraitHome": "NAME_OF_YOUR_PAK",                                `<br>
    `    "CreateMissingFolders": "False"                                    `<br>
    `  }                                                                    `<br>
    `}                                                                      `<br>

10. Start -> Windows System -> File Explorer
11. Click the URL\Location bar at the top, and paste:
        
    `%APPDATA%\..\LocalLow\Owlcat Games\Pathfinder Wrath Of The Righteous\Portraits`

12. Scroll to the bottom and right click the folder "πpcPortraits" and select "Copy"

13. Return to the temporary folder. Drill down into the "Portraits" sub-directory, right click the background and select "Paste"

14. Right click the "πpcPortraits" Folder and rename it to the folder name you used for PortraitHome in the overrides file. For example: "NAME_OF_YOUR_PAK". 

15. <i>Optional</i> Open up the renamed folder and remove anything you do not want to include in your pack like empty folders, work files, etc... 

16. Within your tmp directory, right click the base folder "Pathfinder Wrath Of The Righteous" ->  7-Zip -> Add to "Pathfinder Wrath Of The Righteous.7z". 

17. Rename Pathfinder Wrath Of The Righteous.7z to "NAME_OF_YOUR_PAK.7z". 

18. Test by installing on your own machine:

    * Click the URL\Location bar at the top, and paste:
        
        %APPDATA%\..\LocalLow\Owlcat Games\

    * Paste a copy of your pak.7z to the directory, right click and select "Extract Here". 

19) Start up the game and confirm you see your portraits. 

20) Upload it somewhere to share. If you upload to nexusmods make sure to mark CPE as a dependency. That way your pack will show up when people look at the Requirements section of CPE and see all mods that require/use it. 

<a id="BodyJsonFormat"/>
<hr>
<h3>VII. Body.json files</h3>
<hr>

I think people learn best from examples, so lets start with a fully populated Body.json file:


    {
      "gender": "Female",
      "raceName": "ElfRace",
      "size": "Small",
      "additionalScale": "0.09", 
      "desiredScale": "0.84",
      "equipItemsOnRecruit" : ["86270feb44b823a4ab4d6a1ac9f2d70b"],
      "standardAppearance": [
        {"name": "EE_Head02Ember_F_EL",       "assetId":"86f27fd89aeef2641b4202b34df99c86", "primaryColor": 0, "secondaryColor": 0 },
        {"name": "EE_Brows02Ember_F_EL",      "assetId":"e1889a03b6d90c04eacd2ce26d18eb0d", "primaryColor": 9, "secondaryColor": 0 },
        {"name": "EE_Hair01LongEmber_F_EL",   "assetId":"304b84351ffbde24190e56724178df5b", "primaryColor": 9, "secondaryColor": 0 },
        {"name": "EE_Body01_F_EL",            "assetId":"86acde9747d561649919dd1117cd858c", "primaryColor": 0, "secondaryColor": 0 },
        {"name": "EE_UnderwearNormal_F_Any",  "assetId":"14f8645017b27e441adc9a15b2b6e874", "primaryColor": 0, "secondaryColor": 0 },
        {"name": "EE_Scars01Ember_U_EL",      "assetId":"a5ce3d53774ed6844a64f25820d82b3b", "primaryColor": 0, "secondaryColor": 0 },
        {"name": "EE_EmberOutfit_F_Any",      "assetId":"cc13360245c272c4f96a1c830ca30e38", "primaryColor": -1,"secondaryColor": -1},
        {"name": "EE_WitchAccessories_F_Any", "assetId":"92142bab58db84343b9d5b4707e4abbd", "primaryColor": -1,"secondaryColor": -1}
      ],
      "minimalAppearance" : [
        {"name": "EE_Head02Ember_F_EL",       "assetId":"86f27fd89aeef2641b4202b34df99c86", "primaryColor": 0, "secondaryColor": 0 },
        {"name": "EE_Brows02Ember_F_EL",      "assetId":"e1889a03b6d90c04eacd2ce26d18eb0d", "primaryColor": 9, "secondaryColor": 0 },
        {"name": "EE_Hair01LongEmber_F_EL",   "assetId":"304b84351ffbde24190e56724178df5b", "primaryColor": 9, "secondaryColor": 0 },
        {"name": "EE_Body01_F_EL",            "assetId":"86acde9747d561649919dd1117cd858c", "primaryColor": 0, "secondaryColor": 0 },
        {"name": "EE_UnderwearNormal_F_Any",  "assetId":"14f8645017b27e441adc9a15b2b6e874", "primaryColor": 0, "secondaryColor": 0 },
        {"name": "EE_Scars01Ember_U_EL",      "assetId":"a5ce3d53774ed6844a64f25820d82b3b", "primaryColor": 0, "secondaryColor": 0 }
      ],
      "defaultAppearance": [
        {"name": "EE_Head02Ember_F_EL",       "assetId":"86f27fd89aeef2641b4202b34df99c86", "primaryColor": 0, "secondaryColor": 0 },
        {"name": "EE_Brows02Ember_F_EL",      "assetId":"e1889a03b6d90c04eacd2ce26d18eb0d", "primaryColor": 9, "secondaryColor": 0 },
        {"name": "EE_Hair01LongEmber_F_EL",   "assetId":"304b84351ffbde24190e56724178df5b", "primaryColor": 9, "secondaryColor": 0 },
        {"name": "EE_Body01_F_EL",            "assetId":"86acde9747d561649919dd1117cd858c", "primaryColor": 0, "secondaryColor": 0 },
        {"name": "EE_UnderwearNormal_F_Any",  "assetId":"14f8645017b27e441adc9a15b2b6e874", "primaryColor": 0, "secondaryColor": 0 },
        {"name": "EE_Scars01Ember_U_EL",      "assetId":"a5ce3d53774ed6844a64f25820d82b3b", "primaryColor": 0, "secondaryColor": 0 },
        {"name": "EE_EmberOutfit_F_Any",      "assetId":"cc13360245c272c4f96a1c830ca30e38", "primaryColor": -1,"secondaryColor": -1},
        {"name": "EE_WitchAccessories_F_Any", "assetId":"92142bab58db84343b9d5b4707e4abbd", "primaryColor": -1,"secondaryColor": -1}
      ],
    }

When the game starts up and the mod is processing these files, it doesn't have handles to the NPCs these appearances will be applied to. For that reason, some of the fields are INFORMATIONAL and provide hints to the mod about the target NPC. Other fields are control fields and affect what the appearance will look like. 

<b>A. Informational Fields:</b>

1. <b>gender:</b>

    What is the gender of the original target NPC? At the moment the mod does not actually make use of this information, but I include it as I suspect I will need it in the future if I support visibleRace control values. This field does not control the gender of the NPC.

2. <b>raceName:</b>

    What is the name of the npc's original race? This is needed for size/scale calculations It also plays into some business logic if the original race has the natural ability to transform into 2 forms. (IE: Kitsune). This does not force a race onto the NPC, but is used to help the mod function properly. 

    I may consider adding a control field called visibleRace in the future which would allow users to use a different race for appearance, even if the NPC was still officially considered their original race. But that isn't in version 1.0. 

<b>B. Control Fields:</b>

1. <b>size:</b>

    The following size values are valid:

    `Fine                                                                      `<br>
    `Diminutive                                                                `<br>
    `Tiny                                                                      `<br>
    `Small                                                                     `<br>
    `Medium                                                                    `<br>
    `Large                                                                     `<br>
    `Huge                                                                      `<br>
    `Gargantuan                                                                `<br>
    `Colossal                                                                  `<br>

    So what does size mean?  Every NPC has a race and that race has a size category.  If a spell (or mod) changes an NPC's size, the game scales the NPC up by 100/66 or down by by 66/100 for each size category away from the races original/default size the NPC has become. 

    Most races have a default size of Medium. But Half-Orcs start off as Large, Gnomes start off as small and Halflings start off as Tiny. So the impact of the size value depends on the target NPC's race. Setting a human to small will scale them down 66/100, but setting an orc to small 
will scale them down 44/100 and setting a Gnome to small wont change them at all.

2. <b>additionalScale:</b>

    This is an additive amount that can be used to enlarge an NPC. The game engine always adds 1.0 to it. So "0.09" is the same as scaling an NPC by "1.09". Unlike size, this doesn't depend on the NPC's original race. In that regard it is a bit more generic and requires less knowledge to use. However, there is no way using this value alone to shrink an NPC. It can only be used to enlarge an NPC. So if the goal is to decrease an NPC's original size, you have to use some combination of Size and additionalScale to reach a desired value. 

3. <b>desiredScale:</b>

    This is an ease-of-use setting that effectively takes a desired scale, considers the race and sets the Size and Additional Scale values for you to hit the indicated value. It tries to keep additionalScale as small as possible as large values can cause mounting animation issues if the NPC attempts to ride animals. Most users should use this and avoid size and additionalScale.

    This is ALSO the only way to apply independent x,y,z scales to the NPC. If a single float is given, desiredScale assumes you want a uniform scale, But if 3 floats are give, the floats are applied independently to the x, y, z axis respectively. (x = width, y = hieght and z = depth. So if you want to make a dwarf look skinny and taller, you can apply a non-uniform scale with a value like "0.82,1.12,0.82".

4. <b>equipItemsOnRecruit:</b>

    When you first recruit an NPC, if they have no armor/robes, then the flag "Show Default Equipment" is automatically turned on for that NPC. You can avoid this by defining equipItemsOnRecruit.

    When a newly recruited NPC has no armor/shirt (And only when that is true), this list of items is added to the NPC and equipped when you recruit them. 

    Example:

    `"equipItemsOnRecruit" : [                                                 `<br>
    `  "598540b85673d984a8d45effcadda93f",                                       `<br>
    `  "dfcc9dc3411234d4a902960a7e00d669"                                        `<br>
    `]                                                                         `<br>
    
    The first item above is the ID for the PADDED ARMOR and the second is the ID for the CLOAK OF DISGUISE. The items must be valid for the NPC's class or the equip will fail. You can discover item IDs by looking at the Party_Info.json file that is generated in the Portrtaits/npcSnapshots folder. 

    <u>Common items to use:</u>

    `ARMOR COMPATIBLE                                                          `<br>
    `============                                                              `<br>
    `[0AC][HARAMAKI +2     ] (86270feb44b823a4ab4d6a1ac9f2d70b)                `<br>
    `                                                                          `<br>
    `LIGHT ARMOR:                                                              `<br>
    `============                                                              `<br>
    `[1AC][PADDED ARMOR    ] (598540b85673d984a8d45effcadda93f)                `<br>
    `[2AC][PADDED ARMOR +1 ] (c18cd5b70b611104393f06301e237060)                `<br>
    `[2AC][LEATHER ARMOR   ] (9f76e9a3353e914479c5ddb4b4a82fb4)                `<br>
    `[3AC][LEATHER ARMOR +1] (18c627302593ab142bb8219525e1aed1)                `<br>
    `[3AC][STUD-LEATHER    ] (afbe88d27a0eb544583e00fa78ffb2c7)                `<br>
    `[4AC][STUD-LEATHER +1 ] (af51a42724e27474c89d9d61392e09f4)                `<br>
    `[4AC][CHAINSHIRT      ] (c65f6fc979d5556489b20e478189cbdd)                `<br>
    `[5AC][CHAINSHIRT +1   ] (91bf657f26eb80f4ba05b0b8440b1e8c)                `<br>
    `                                                                          `<br>
    `MEDIUM ARMOR:                                                             `<br>
    `=============                                                             `<br>
    `[4AC][HIDE ARMOR      ] (385be51e5706a55418384f70d8341371)                `<br>
    `[5AC][HIDE ARMOR +1   ] (45e86ae29df5f4b48a66da15fde62217)                `<br>
    `[5AC][SCALEMAIL       ] (d7963e1fcf260c148877afd3252dbc91)                `<br>
    `[6AC][SCALEMAIL +1    ] (c147f25768aa5094e8494013aea3786b)                `<br>
    `[6AC][BREASTPLATE     ] (9809987cc12d94545a64ff20e6fdb216)                `<br>
    `[7AC][BREASTPLATE +1  ] (5041415db3e6c394a8b2173c39fd4ec4)                `<br>
    `[6AC][CHAINMAIL       ] (02e9f83be5d1c5d4e927b5c44ed34840)                `<br>
    `[7AC][CHAINMAIL +1    ] (dd3834fe3f48182438b59fd99675fd6c)                `<br>
    `                                                                          `<br>
    `HEAVY ARMOR:                                                              `<br>
    `============                                                              `<br>
    `[7AC][BANDED MAIL     ] (1638fa11f5af1814191cf6c05cdcf2b6)                `<br>
    `[8AC][BANDED MAIL +1  ] (b277c8713472c3a4fb0f1e0ea6d6ed47)                `<br>
    `[8AC][HALF-PLATE      ] (ed6bbd7ecd050c04690fe11d4c3b3f7d)                `<br>
    `[9AC][HALF-PLATE +1   ] (65de3fcad4c01ac40bc8567f67901b5b)                `<br>
    `[9AC][FULL PLATE      ] (559b0b6f194656c428c403a000ceee78)                `<br>
    `[10 ][FULL PLATE +1   ] (ba780a9c1e5b0304892bd2bc0c22fe4d)                `<br>

    <i>Notes:<BR>
    `Typically I stick to HARAMAKI's (basically girdles) as they are one of the`<br>
    `few simple clothing items that can be worn by anyone. Note that it still  `<br>
    `counts as armor and thus may disable some abilities for some classes with `<br>
    `armor restrictions.                                                       `<br>
    </i>

5. <b>standardAppearance:</b>

    Item set for standard appearance. Equipped items will cover up or take the place of items in this appearance set. Each element has the following properties:
    * Name : A hint provided for humans. The mod doesn't actually care what the name is (it is unused). 
    * assetId : The ID of the resource within the game. The mod uses this to lookup the item within the games bundles. 
    * primaryColor : Most EquipmentEntities have 2 textures that can be changed. You see this when you customize the colors of worn clothing for example. Acual meaning and valid value range varies from one equipmentEntity to the next, but in all cases it is a numerical offset. 
    * secondaryColor : See primaryColor. SecondaryColor is simply a secondary/alternate texture associated with the model that has different values, typically involving aspects of the model that do not overlap. For example, a head may have a primary color that affects the eyes and a secondary color that affects the lips. 

6. <b>minimalAppearance:</b>

    Only used/shown when the NPC has no items in the armor/shirt/robe slot. Equipped items will cover up or take the place of items in this appearance set. Each element has additional properties. See standardAppearance above for a list and descriptions.

7. <b>defaultAppearance:</b>

    When a user activates the "Show Default Equipment" flag on an NPC, item slot equipment disappears and the NPC displays the class default appearance from character creation. This set overrides what the NPC looks like when that flag is on.

<b>C. Outfit Selection:</b>

If you only define one of the appearance sets above (standardAppearance,minimalAppearance,defaultAppearance), the other appearance sets will use the same items. If you define 2 apppearance sets and only 1 is missing, standardAppearance will be used unless it is the one missing inwhich case defaultAppearance will be used. 

In other words, you only need to define a standardOutfit and the other two outfits are optional. 

<b>D. Nudity:</b>

If you want a portrait pak that allows nudity, define minimalAppearance without underwear. Note that CPE will add undergarments by default as the "avoidNudity" setting is true by default. So omitting underwear is simply giving users control over what they are comfortable seeing. You can also choose to take that choice away from them by including underwear in your minimalOutfit for all or some of the companions. For example, in Attractive Companions for CPE, I included underwear for Ember as the mod portrays her as a little girl, but I omit underwear/allow nudity for everyone else. 

<b>Q:</b> <i>How do I obtain/create/update a body.json file?</i>

When you save, load or transition between areas, CPE saves off snapshots of game resources to the directory:

`{WOTR_CONFIG_FOLDER}\Portraits\πpcSnapshots`

This includes the current body.json for each party member as well as files detailing in game items, objects and party stats. Use these as a reference to create and build your own bodies.

<a id="RuleJsonFormat"/>
<hr>
<h3>VIII. Rule.json files</h3>
<hr>

<b>A. Example</b>

I think people learn best from examples, so lets start with one. 

Suppose we have 2 portraits for an NPC. One has a helmet with the visor up so we can see the NPC's face. The other has a helmet with the visor down, something you might expect when entering combat. We want the portrait to gain a red-tint as their health drops. We need two portrait and two rules. One for during combat and one for outside combat. So here is a rule.json we might create to show the visor up (during combat) and injured:

    {
      "comment": "NPC has less then 50% health remaining and is in combat",
      "conditions": [
        {"prop":"InCombat",     "cond":"eq",    "value":"1"   },
        {"prop":"HP_Percent",   "cond":"lte",   "value":"50"  }
      ]
    }

A different rule.json for when the health is low AND the npc is no longer in combat:

    {
      "comment": "NPC has less then 50% health remaining and is not in combat",
      "conditions": [
        {"prop":"InCombat",     "cond":"eq",    "value":"0"   },
        {"prop":"HP_Percent",   "cond":"lte",   "value":"50"  }
      ]
    }

<b>B. Structure of a Rule:</b>

    {
       "comment": "Some Comment",
       "conditions": [ {condition},{condition},{condition},... ]
    }

1. <b>rule (parent):</b>

    In json, an Object such as a Rule or a Condition is surrounded by curly brackets. "{" and "}". The rule.json file contains exactly 1 rule which is why it starts with "{" and ends with a (matched) "}". Each rule has 2 sub-elements. An optional comment and a list of conditions. 

2. <b>comment:</b>

    An optional human description to help summarize what the overall rule represents. Very usefull with larger more complex rules that are not easy to deduce at a glance.

3. <b>conditions:</b>

    Parent container for all the conditions. In json, an ordered list of elements is surrounded by square brackets. "[" and "]". Each internal condition is its own object and thus gets it own pair of curly brackets separated by commas. 

<b>C. Structure of a Condition:</b>

Conditions take two forms depending on the property.

When the property is a ranged int VALUE, the form is:

    { "prop" : "PROPERTY_NAME", "cond" : "eq",  "value" : "NUMERIC_VALUE",  "next" : "and" }
    { "prop" : "PROPERTY_NAME", "cond" : "lt",  "value" : "NUMERIC_VALUE",  "next" : "and" }
    { "prop" : "PROPERTY_NAME", "cond" : "gt",  "value" : "NUMERIC_VALUE",  "next" : "and" }
    { "prop" : "PROPERTY_NAME", "cond" : "lte", "value" : "NUMERIC_VALUE",  "next" : "and" }
    { "prop" : "PROPERTY_NAME", "cond" : "gte", "value" : "NUMERIC_VALUE",  "next" : "and" }
    { "prop" : "PROPERTY_NAME", "cond" : "neq", "value" : "NUMERIC_VALUE",  "next" : "and" }

When the property applies to a string or a value that is one of a limited set of values, the form is:

    { "prop" : "PROPERTY_NAME", "cond" : "any",     "value" : "STRING1,STRING2,STRING3",  "next" : "and" }
    { "prop" : "PROPERTY_NAME", "cond" : "all",     "value" : "STRING1,STRING2,STRING3",  "next" : "and" }
    { "prop" : "PROPERTY_NAME", "cond" : "nany",    "value" : "STRING1,STRING2,STRING3",  "next" : "and" }
    { "prop" : "PROPERTY_NAME", "cond" : "nall",    "value" : "STRING1,STRING2,STRING3",  "next" : "and" }

1. <b>prop:</b>

    The name of the property. A basic listing of all recognized properties (and aliases) can be found in the Rule Properties section below. If a property is not in that list, the rule will be rejected as a whole.

2. <b>cond:</b>

    With numeric values, valid values include:

    `eq  - Equal                                                               `<br>
    `lt  - Less Than                                                           `<br>
    `gt  - Greater Than                                                        `<br>
    `lte - Less Than or Equal to                                               `<br>
    `gte - Greater Than or Equal to                                            `<br>
    `neq - Not Equal To                                                        `<br>

    With Strings and Sets, valid values also include:

    `any - At least 1 of the values supplied was not found in the actual set   `<br>
    `all - All values supplied were found in the actual set                    `<br>
    `nany - Not Any : None of the values supplied were found in the actual set `<br>
    `nall - Not All : At least 1 of the values supplied was not found          `<br>

    <i>Notes:<br>
    `Booleans work with the numeric value condition values above, however false`<br>
    `translates to 0 and true translates to 1. So there is limited utility in  `<br>
    `conditions other than "eq" and "neq"                                      `<br> 

3. <b>value:</b>

    * Values are always quoted, even when they are booleans, ints or floats. 
    * Numeric values are generally not validated, however if an invalid value is supplied, then the rule will simply never trigger. See the appendix for valid value ranges.
    * Some string values are validated when they represent values of a well known limited set (like alignment, size, acuity or race). If a string value is supplied for a property with a well known value set and it fails validation, the rule is rejected. See the appendix to identify properties with well known value sets. 
    * If a string value is supplied for a property with a larger, unknown value set (such as Facts, Dialogs, Buffs, Quests, Inventory or any of the Equipped sets), the value is not validated. However if you provide an invalid/mispelled value, then the rule will simply never trigger.
    * In the case of strings and sets, you can provide mulitple values to test against by providing a comma separated list of values. For example, maybe you want to use a specific casual portrait/outfit in a list of areas that are well known safe-zones. 

4. <b>next:</b>

    Next can have 1 of two values:

    `and                                                                       `<br>
    `or                                                                        `<br>

    It determines how the condition interacts with the following condition. It defaults to "and" which is why it typically is omitted as you don't need to include it if you are happy with its default value. Creating a single rule that fires under multiple circumstances using 'or' can be done, but it is also complicated. We will walk through it in the next section, but typically the same outcome can be achieved by simply having multiple rules. 

<b>D. Advanced Conditions using Disjuction Groups</b>

In the previous section, we mentioned the "next" property and how you can link 2 conditions together with an "or". This is a logical "or" and what some refer to as a disjunction. 

To keep the rule engine simple and fast, or-based conditions are grouped together first. So for example, suppose we have:

    A AND B OR C AND D

The rule engine in the mod will group the ors together. Thus this will be evaluated as:

    A AND (B OR C) AND D

So what do you do if you want or need:

    (A AND B) OR (C AND D)

Users can achieve this in one of two ways. 

<u>Method 1: The hard way</u>

The first way is to use the distributive property to convert the condition:

    |------------------|  
    |------------v     v  
    (A AND B) OR (C AND D)
           |------^     ^ 
           |------------| 

The above breaks out into:

    (A OR C) AND (A OR D) AND (B OR C) AND (B OR D)

So instead of 4 conditions with an "or" for the "next" of the second condition, you would have 8 conditions where you alternate "or"/"and" and repeat each condition twice. 

<u>Method 2: The easy way</u>

Recall the rule engine tries a rule and if it fails it moves on to the next alpha-numeric rule file/directory. So defining 2 separate rules where the first is (a and b) and the second is (c and d)... that is basically the same as (a and b) or (c and d). However you end up repeating the content twice.  

With bodies, I tend to just make additional rules as the body.json files are small. So a few duplicates is no big deal. But with portraits, I would consider making the larger, more complicate condition so that the pak needs fewer duplicates of the same portrait. Note that modern day compression progtams like 7-zip will notice if a file is included multuple times and it will be compressed out. So the distro isn't affected that much, but the extracted pak will need more space on the users computer. So do you take up more space on the users hard drive or do you strain the CPU with more complicated rules and conditions. Choices, choices... 

<a id="RuleProperties"/>
<hr>
<h3>IX. Rule Properties</h3>
<hr>
Here is a general listing of the available properties. For a full detail of what each is and its value possibilities, see the appendix<br>
<br>
<b>A. Health Related:</b>

* HP_Base
    * HPBASE
* HP_Max
    * HPMAX
* HP_Mod
    * HPMOD
* HP
    * HITPOINTS
    * HIT_POINTS
* HP_Percent
    * HPPERCENT
    * HITPOINTPERCENT
    * HIT_POINT_PERCENT

<b>B. Attributes</b>

* Str
    * STRENGTH
* Dex
    * DEXTERITY
* Con
    * CONSTITUTION
* Int
    * INTELLIGENCE
* Wis
    * WISDOM
* Chr
    * CHARISMA
* Str_Base
    * STRBASE
    * STRENGTH_BASE
    * STRENGTHBASE
* Dex_Base
    * DEXBASE
    * DEXTERITY_BASE
    * DEXTERITYBASE
* Con_Base
    * CONBASE
    * CONSTITUTION_BASE
    * CONSTITUTIONBASE
* Int_Base
    * INTBASE
    * INTELLIGENCE_BASE
    * INTELLIGENCEBASE
* Wis_Base
    * WISBASE
    * WISDOM_BASE
    * WISDOMBASE
* Chr_Base
    * CHRBASE
    * CHARISMA_BASE
    * CHARISMABASE

<b>C. Saves</b>

* Fort
    * FORTITUDE
* Will
    * WILLPOWER
* Reflex
* Fort_Base
    * FORTBASE
    * FORTITUDE_BASE
    * FORTITUDEBASE
* Will_Base
    * WILLBASE
    * WILLPOWER_BASE
    * WILLPOWERBASE
* Reflex_Base
    * REFLEXBASE

<b>D. Skills</b>

* Mobility
* Athletics
* Perception
* Thievery
* LoreNature
    * LORE_NATURE
* KnowledgeArcana
    * KNOWLEDGE_ARCANA
    * KNOWLEDGE_ARCANE
    * KNOWLEDGEARCANE
* Persuasion
* Stealth
* UseMagicDevice
    * USE_MAGIC_DEVICE
    * USE_DEVICE
    * USEDEVICE
* LoreReligion
    * LORE_RELIGION
* KnowledgeWorld
    * KNOWLEDGE_WORLD
* Mobility_Base
    * MOBILITYBASE
* Athletics_Base
    * ATHLETICSBASE
* Perception_Base
    * PERCEPTIONBASE
* Thievery_Base
    * THIEVERYBASE
* LoreNature_Base
    * LORE_NATURE_BASE
    * LORENATUREBASE
* KnowledgeArcana_Base
    * KNOWLEDGE_ARCANA_BASE
    * KNOWLEDGE_ARCANE_BASE
    * KNOWLEDGEARCANE_BASE
    * KNOWLEDGEARCANABASE
    * KNOWLEDGEARCANEBASE
* Persuasion_Base
    * PERSUASIONBASE
* Stealth_Base
    * STEALTHBASE
* UseMagicDevice_Base
    * USE_MAGIC_DEVICE_BASE
    * USEMAGICDEVICEBASE
* LoreReligion_Base
    * LORE_RELIGION_BASE
    * LORERELIGIONBASE
* KnowledgeWorld_Base
    * KNOWLEDGE_WORLD_BASE
    * KNOWLEDGEWORLDBASE

<b>E. Misc</b>

* AC
    * ARMOR_CLASS
    * ARMORCLASS
* AC_Base
    * ACBASE
    * ARMOR_CLASS_BASE
    * ARMORCLASS_BASE
    * ARMORCLASSBASE
* AC_TOUCH
    * ACTOUCH
    * ARMOR_CLASS_TOUCH
    * ARMORCLASS_TOUCH
    * ARMORCLASSTOUCH
* AC_FLATFOOTED
    * AC_FLAT_FOOTED
    * ACFLATFOOTED
    * ARMOR_CLASS_FLAT_FOOTED
    * ARMOR_CLASS_FLATFOOTED
    * ARMORCLASS_FLATFOOTED
    * ARMORCLASSFLATFOOTED
* Initiative
* Initiative_Base
    * INITIATIVEBASE
* Speed
* Speed_Base
    * SPEEDBASE
* Corruption
* Corruption_Max
    * CORRUPTIONMAX
* Corruption_Percent
    * CORRUPTIONPERCENT
* InCombat
    * IN_COMBAT
    * INCOMBAT
* IsNaked
    * IS_NAKED
    * ISNAKED
* UsingDefaultEquipment
    * USING_DEFAULT_EQUIPMENT
    * USINGDEFAULTEQUIPMENT

<b>F. Level/Class</b>

* XP
    * EXPERIENCE
    * EXPERIENCE_POINTS
    * EXPERIENCEPOINTS
* Level_Base
    * LEVELBASE
* Level

<b>G. Validated Properties (Well known values)</b>

* PrimaryClassCategory
    * PRIMARY_CLASS_CATEGORY
    * PRIMARYCLASS_CATEGORY
    * PRIMARY_CATEGORY
    * PRIMARYCATEGORY
* SecondaryClassCategory
    * SECONDARY_CLASS_CATEGORY
    * SECONDARYCLASS_CATEGORY
    * SECONDARY_CATEGORY
    * SECONDARYCATEGORY
* PrimaryClassArchType
    * PRIMARY_CLASS_ARCH_TYPE
    * PRIMARY_CLASS_ARCHTYPE
    * PRIMARYCLASS_ARCH_TYPE
    * PRIMARYCLASS_ARCHTYPE
    * PRIMARY_ARCH_TYPE
    * PRIMARY_ARCHTYPE
    * PRIMARYARCHTYPE
* SecondaryClassArchType
    * SECONDARY_CLASS_ARCH_TYPE
    * SECONDARY_CLASS_ARCHTYPE
    * SECONDARYCLASS_ARCH_TYPE
    * SECONDARYCLASS_ARCHTYPE
    * SECONDARY_ARCH_TYPE
    * SECONDARY_ARCHTYPE
    * SECONDARYARCHTYPE
* Race
* Civility
* Morality
* Alignment
* Acuity
* Size
* Size_Base
    * SIZEBASE

<b>H. Unvalidated Properties (Unknown/Dynamic values)</b>

* Facts
* Buffs
* SharedStash
    * SHARED_STASH
    * STASH
* Inventory
* EquippedArmor
    * EQUIPTARMOR
    * EQUIPPED_ARMOR
    * EQUIPT_ARMOR
* EquippedWeapons
    * EQUIPTWEAPONS
    * EQUIPPED_WEAPONS
    * EQUIPT_WEAPONS
* EquippedRings
    * EQUIPTRINGS
    * EQUIPPED_RINGS
    * EQUIPT_RINGS
* EquippedNecklaces
    * EQUIPTNECKLACES
    * EQUIPPED_NECKLACES
    * EQUIPT_NECKLACE
* Equipped
    * EQUIPT
* ActiveQuests
    * ACTIVEQUEST
    * ACTIVE_QUEST
    * ACTIVE_QUESTS
* CompletedQuests
    * COMPLETED_QUESTS
* FailedQuests
    * FAILED_QUESTS
* KnownQuests
    * KNOWN_QUESTS
* Dialog
* Area

<a id="Uninstall"/>
<hr>
<h3>X. Uninstall</h3>
<hr>

When you remove CPE, save games made while CPE was installed may still have portraits pointing at external folders. This only happens when Portrait Paks containing rules were installed. To sanitize/salvage a save that is pointing to external portraits, Edit the Settings for CompanionPortraitEnabler and set "UninstallMode" to "True". With that setting in place, load up any games you wish to salvage and resave them. In UninstallMode, CPE will relink portraits back to their original values upon load. 

Once you have salvaged and save games you wish to continue, you can proceed to remove the mod files.

1. Start -> Windows System -> File Explorer

2. Click the URL bar at the top, and paste:
        
    `%APPDATA%/../LocalLow/Owlcat Games/Pathfinder Wrath Of The Righteous/Portraits/Modifications `

3. Remove the directory: CompanionPortraitEnabler

4. Delete the file:      CompanionPortraitEnabler_Settings.json
5. Delete the file:      CompanionPortraitEnabler_Overrides.json (If it exists)

6. (Optional)

     a. Click the URL bar at the top, and paste:
        
        %APPDATA%/../LocalLow/Owlcat Games/Pathfinder Wrath Of The Righteous/Portraits/Portraits

     b. Delete the directory: (typically at the bottom)

        "πpcPortraits"