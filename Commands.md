This server uses an administrative mod called `aowl`, and it supports:
 - Running commands from console with the console command "aowl" and your arguments.
 - Multiple prefixes: `!`, `.`, `/`<br>
 - Error messages if the commands fail

with the downside of not having a GUI.

### List of useful commands:

#### **Overall:**
* `!name <text>`
  * Set a custom name (`<color=R,G,B>name , ^1-^9name , <c=hexhex>name`).
* `!title <text>` 
  * Set a title under your name.
* `!kill`
  * Kills you!
* `!dropcoins <amount>` 
  * Drop coins in front of you.
* `!bring <text>` 
  * Bring friends to you.
* `!respawn, !revive`
  * Spawns you at the place you died last.
* `!togglegoto <mode>` 
  * Disallows players (except friends) to teleport to you. If mode is `all` then it will disallow everyone to teleport to you. (except admins that are unrestricted)
* `!togglebring` 
  * Disallows friends (except admins) to bring you.
* `!goto <ply>`
  * Teleports you to a player, entity, or location. Some entities/places you cannot teleport to due to certain restrictions.
* `!bring <ply>`
  * Brings the player to your eye position if you are their friend.

**Troubleshooting:**
* `!cmd pac_restart` 
  * Restarts PAC3.
* `!fixpac`
  * Fixes PAC3 not being loaded or shown.
* `!fullupdate` 
  * Fixes invisible weapons and other mysterious bugs.

**Console commands:**
* `pac_enable <1 or 0>` 
  * Enable/Disable PAC3.
* `autojump <1 or 0>` 
  * Enable/Disable autojumping.
* `webbrowser_enabled <1 or 0>` 
  * Enable/Disable in-game web browser.
* `tts_enabled <1 or 0>` 
  * Enable/Disable Text-To-Speech.
* `physgun_buildmode <1 or 0>` 
  * Enable/Disable the physgun building mode.

**Other**<br>
* `!votekick player, reason` 
  * [Votekicking.](https://github.com/Metastruct/help/wiki/Votekicking)
* `!tod <time>`
  * Changes the time of day (+1000 hours playtime required).
* `!knife`
  * Enters the queue for a knifing duel game.
* `!achievements, !tasks`
  * Shows you your locked/unlocked achievements.
* `!retry` 
  * Reconnects to the server.
* `!exit <reason>`
  * Allows you to disconnect with a fancy/generic message.

and many more!