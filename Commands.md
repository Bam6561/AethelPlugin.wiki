<a name="top"></a>

<p align="center"><a href="https://github.com/Bam6561/AethelPlugin/wiki/"> Home </a></p>

<!-- TABLE OF CONTENTS -->
<details open>
  <summary><b> Table of Contents </b></summary>
  <ol>
    <li><a href="#commands"> Commands </a></li>
    <li><a href="#contributing"> Contributing </a></li>
  </ol>
</details>

<!-- COMMANDS -->
## Commands
| Command | Aliases | Description | Parameters |
|:--------|:--------|:------------|:-----------|
| [/aethelitem](https://youtu.be/imTdhO09LGE) | /aitem, /ai | Saves and retrieves persistent items. | "": opens main menu - "reload", "r": reloads the item registry |
| /aethelentitytag | /etag, /aet | Modifies item's plugin property tags. | "get", "g": gets all plugin tags - "set", "s": sets a plugin tag - "remove", "r": removes a plugin tag |
| [/aethelitemtag](https://youtu.be/ixwROyI6ygo) | /itag, /ait | Modifies item's plugin property tags. | "get", "g": gets all plugin tags - "set", "s": sets a plugin tag - "remove", "r": removes a plugin tag |
| [/buff](https://youtu.be/ixwROyI6ygo) | /b | Modifies an entity's buffs. | "get", "g": gets entity's buffs - "set", "s": adds a buff to the entity - "remove", "r": removes all buffs from the entity |
| [/character](https://youtu.be/-wAtkqABjUM) | /char, /c | Views a player's RPG data. | "": opens character sheet belonging to the user - "playerName": opens character sheet belonging to the player |
| [/developermode](https://youtu.be/ixwROyI6ygo) | /dev, /dm | Toggles developer mode. | "": toggles mode on/off |
| [/forge](https://youtu.be/ADSinJHZ0NY) | /f | Create and modify Forge recipes. | "": craft recipes - "edit", "e": modify recipes - "reload", "r": reloads recipe registry |
| [/itemeditor](https://youtu.be/awlFoeD5ckg) | /iedit, /ie | Modifies item properties. | "": opens main menu |
| /location | /loc, /l | Saves, tracks, and compares locations. | "": opens main menu - "reload", "r": reloads saved locations - “get”, “g”: gets saved locations - “save”, “s”: saves a new location - “remove”, “rm”: removes a saved location - “track”, “t”: tracks a location - “compare”, “c”: compares two locations |
| [/ping](https://youtu.be/ixwROyI6ygo) | /p | Responds with player's ping. | "": Returns server latency. |
| [/playerstat](https://youtu.be/a3WfskhT3sE) | /stat, /ps | Views a player's statistics. | "": opens main menu - "playerName" : opens a stat menu belonging to the player - "past", "p": view past shared stats |
| [/showitem](https://youtu.be/a3WfskhT3sE) | /show, /si | Shows an item to global chat. | "": broadcast item in main hand - "past", "p": view past shown items |
| [/status](https://youtu.be/ixwROyI6ygo) | /s | Modifies an entity's statuses. | "get", "g": gets entity's statuses - "set", "s": adds a buff to the entity - "remove", "r": removes a status or all statuses from the entity |
| /whatsthisfeature | /wtf | Gets a key word's description. | "": gets key word categories - "keyWord": gets key word's description |

<!-- CONTRIBUTING -->
## Contributing
1. Create the command class.
> - It must implement CommandExecutor.
> - It must override the onCommand method.

2. Register the command in the [Plugin](https://github.com/Bam6561/AethelPlugin/blob/main/src/main/java/me/dannynguyen/aethel/Plugin.java).

3. Add the command to [plugin.yml](https://github.com/Bam6561/AethelPlugin/blob/main/src/plugin.yml).

4. Document the details.
> * Add the new entry to this wiki page.

<p align="right"><a href="#top"> Back to Top </a></p>

<p align="center"><a href="https://github.com/Bam6561/AethelPlugin/wiki/"> Home </a></p>