### [[Home]]

Commands shown in purple can use via chat. They can be typed into any chat channel (party, talk, shout, etc.) and have the same effect in all of them. They are case insensitive.

Commands shown in green must either be sent via tell or targeted with the command targeter or the Feat Player Tool 1.*

#### !afk
* Usage: !afk [message]
* Description: Sets your status to afk and also allows you to set an optional message to inform other players when you might be back.

#### !unafk
* Usage: !unafk
* Description: Removes your afk status.

#### !anon
* Usage: !anon
* Description: Hides your class, experience, area, and party member information from other players using the !playerinfo command.

#### !unanon
* Usage: !unanon
* Description: Removes your anonymous status, allowing other players to see your class, experience, area, and party member information.

#### !d
  * Usage: **!d [sides]** or **!d [dice] [sides]**
  * Example: **!d 100** rolls a 1d100.  **!d 2 100** rolls 2d100.
  * Description: Rolls dice.

#### !delete
  * Description: Deletes the target character. It will ask for confirmation by repetition of the command combined with the target's public cd key, as shown in the !playerinfo command.  Upon deletion a portion of your characters XP will be deposited in your XP Bank.

#### !eleswarm
* Usage: !eleswarm [elemental damage]
* Description: Changes the damage type done by the elemental swarm spell.  Where [elemental damage] is acid, cold, fire, elec, or sonic.

#### !follow
* Usage: 
* Description: Player will follow the targeted character.

#### !help
* Usage: 
* Description: Lists the usable chat commands plus explanations.

#### !ignore
* Usage: 
* Description: You will not receive tells from the player you send this command to.

#### !unignore
* Usage: 
* Description: Removes ignore status.

#### !lfg
* Usage: 
* Description: Announces that you are looking for a group in shout.

#### !list
* Usage: **!list [command]**
  * Commands:
    * **emotes** - Lists the usable chat emotes.
    * **commands** - Lists the usable chat commands.  _NOTE: Most likely this list is out of date._
    * **ignored** - Lists the players you have chosen to ignore.
    * **modes** - List combat modes usable with the !mode command.
* Description: Lists information.

#### !mode
  * Usage: **!mode [mode]**
  * Description: Set a combat mode to automatically activate on attack.  (_See !list modes_)

####
  * Usage: 
  * Description: 

####
  * Usage: 
  * Description: 

####
  * Usage: 
  * Description: 

####
  * Usage: 
  * Description: 

####
  * Usage: 
  * Description: 

####
  * Usage: 
  * Description: 

####
  * Usage: 
  * Description: 

####
  * Usage: 
  * Description: 

####
  * Usage: 
  * Description: 

####
  * Usage: 
  * Description: 

####
  * Usage: 
  * Description: 

* * *
    <td>!mode xpbank</td>
    <td>Syntax: !mode xpbank on or !mode xpbank off
Turns on xpbank mode on or off.  If you have XP in your bank it allows you to double the XP received from monsters.  Half from the monster, half from your bank.</td>
  </tr>
  <tr>
    <td>!opt dragshape</td>
    <td>Syntax: !opt dragshape kin | !opt dragshape drag
Sets your preferred dragon shape polymorph to a dragon or dragonkin depending on your personal preference.</td>
  </tr>
  <tr>
    <td>!opt helm</td>
    <td>Syntax: !opt helm hide | !opt helm show
Allows you to hide or show your helmet while equipped in the helmet slot.</td>
  </tr>
  <tr>
    <td>!partyfix</td>
    <td>Designed to help ease the buggy NWN party bar.  Use this command and you will be removed from your party and readded in 1 second.</td>
  </tr>
  <tr>
    <td>!partyjoin</td>
    <td>You join the party of whoever you target.  If you're already in a party you'll be dropped from it.</td>
  </tr>
  <tr>
    <td>!partyroll</td>
    <td>Does an arranged party loot split roll, if the command giver is the party leader.</td>
  </tr>
  <tr>
    <td>!playerinfo</td>
    <td>Lists the target's Playername, CD Key, Classes, Experience, Experience Needed for Next Level, Area, and Partymembers. If used on yourself it also shows Deity, Subrace, Gold, and Gold + Inventory Value. You may hide all but your Playername and CD Key from other players by using the !anon command.</td>
  </tr>
  <tr>
    <td>!playerlist</td>
    <td>Lists everyone currently on the server and their location.</td>
  </tr>
  <tr>
    <td>!pmshape</td>
    <td>Syntax: !pmshape <number>
Change what shape your PM shifts into with the undead feats.  Where <number> is 1 for spectre, 2 for vampire, 3 for risen lord, or 4 for dracolich.</td>
  </tr>
  <tr>
    <td>!reequip</td>
    <td>Unequips and reequips all items unless they are undroppable. This to help shifters who have died while shifted. If you are in combat you won't be able to reequip your armor.</td>
  </tr>
  <tr>
    <td>!resetdelay</td>
    <td>Votes to delay a reset for 30 minutes.  Only usable when there is 15 minutes or less to reset.  Three players must vote.</td>
  </tr>
  <tr>
    <td>!qb list</td>
    <td>Lists any quickbars you have saved.</td>
  </tr>
  <tr>
* !qb save</td>
* Syntax: !qb save <slot> <name> <bar>
Saves one of your quickbars into the specified slot (which must be a
number from 0 to 9). You must specify 1, 2, or 3 for the bar parameter; 1 is the normal quickbar, 2 is the Shift quickbar, and 3 is the Ctrl quickbar.

* !qb <slot>
* Restores the specified quickbar. At this time, only spell slots can be restored. In
the future, feats and some other abilities will be restorable as well. It is unlikely item slots can be restored due to technical limitations.

* !sb
* Allows Wizards, Clerics, and Druids to save and restore (the current limit is 3 per character, regardless of class) and modify spell books.
"!sb<class:w,c,d> save <name> <slot:1-3>", where w = wizard, c = cleric, d = druid. Saves your spellbook,  Example: "!sbw save Undead 1" entered into the chat bar would save the current wizard spell book under then name "Undead" in spell book slot 1.
"!sb <slot:1-3>" = Loads one of your spell books Example: "!sb 1" would load the spell book saved as "Undead" above.
"!sb list" = Lists your currently saved spell books.
"!sb<class:w,c,d> empty" = Removes all spells from your current spell book.  Example: "!sbw empty" would remove all memorized spells from your current wizard spell book.
"!sb<class:w,c,d> fill" = Fills the remaining slots in your spellbook with the last spell selected at each level. Example: "!sbc fill" would fill your current cleric spell book with the last memorized spell at each level, so if you have 1 Heal spell memorized in 6th level spells and the rest of the slots were empty, "!sbc fill" would fill the rest of the 6th level slots with Heal spells.</td>

#### !setname
* Usage: **!setname [name]**
* Example: To rename item Longsword to Sam's Sword: **!setname Sam's Sword**.
* Allows the speaker to rename one of their items. The command is case-sensitive. 

#### !skillcheck
* Allows players to roll checks against a specific skill and DC. The command format is !skillcheck (skill#) (DC#) . Example: A DC 20 Discipline Check would be spoken as follows: !skillcheck 3 20 . The result will be displayed in floating text above the player. A list of skill numbers can be called up using the !skillslist command.  NOTE: This might not include all modifiers.

* !skillslist
* Sends a list of the skills and matching skill numbers to the players combat log, for easy reference when using the !skillcheck command to do skill checks.

* !summon offense
* Summon will only do offensive actions.
* !summon defense
* Summon will only do defensive actions.
* !summon spells off
* Summon should use NO magic/spells.
* !summon spells on
* Summon will magic/spells according to the default AI.
* !summon clear
* Clears all settings.
* !summon state
* Sends your summons current settings to the combat log.
* !time2reset
* Sends the time until the next reset.
* !wpac
* Changes weapon visual to acid.
* !wpco
* Changes weapon visual to cold.
* !wpel
* Changes weapon visual to electric.
* !wpev
* Changes weapon visual to evil.
* !wpfi
* Changes weapon visual to fire.
* !wpho
* Changes weapon visual to holy.
* !wpso
* Changes weapon visual to sonic.
* !wpnone
* Removes weapon visual.
* !xpbank
* Allows players to use their XP Banks. To see how many experience points are in your bank use "!xpbank". To withdraw XP use "!xpbank withdraw <amount>", e.g. "!xpbank withdraw 1000" would take 1000XP from your bank and give it to your current character. XP Banks are shared among all characters under the same player login. Currently the only way to deposit is by deleting a character.

(* Original Version Taken from NWVault posting, original author: FunkySwerve)