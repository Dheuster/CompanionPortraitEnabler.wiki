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
6. <a href="#BodyJsonFormat">Body.json Format</a><br>
7. <a href="#RuleJsonFormat">Rule.json Format</a><br>
8. <a href="#RuleProperties">Rule Properties</a><br>
<a id="Overview"/>
<hr>
<h3>I. > > > > Overview</h3>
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
<h3>II. > > > > Installation</h3>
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
<h3>III. > > > > Details : Portraits</h3>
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
<h3>III. > > > > Details : Bodies</h3>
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
<h3>III. > > > > Details : Rules</h3>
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
<h3>IV. > > > > Advanced Installation</h3>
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
<h3>V. > > > > Settings</h3>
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

<a id="BodyJsonFormat"/>
<hr>
<h3>VI. > > > > Body.json files</h3>
<hr>

I think people learn best from examples, so lets start with a fully populated Body.json file:

`
In Progress (give me a few more hours...)
` 

<a id="RuleJsonFormat"/>
<hr>
<h3>VII. > > > > Rule.json files</h3>
<hr>
I think people learn best from examples, so lets start with a fully populated Body.json file:

`
In Progress (give me a few more hours...)
` 

<a id="RuleProperties"/>
<hr>
<h3>VIII. > > > > Rule Properties</h3>
<hr>
Here is a general listing of the available properties. For a full detail of what each is and its value possibilities, see the appendix

`
In Progress (give me a few more hours...)
` 


