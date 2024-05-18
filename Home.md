# **Welcome to the DeadHead wiki!**
***



DeadHead is a grave plugin for Minecraft Spigot/Paper, designed for the CivBlock Community Server. 

To put it simply, when a player dies, their head drops at the location containing their inventory.

## FEATURES

* When a player dies DeadHeads drops their player head as an item on the ground, and applies a timer for however many minutes you set in the config.yml
* Heads have the player skin/skull of the player they belong to.
* Heads give off a tiny particle shower, and glow until claimed.
* Heads save in a database and persist through reboots.
* Players can claim their own head instantly.
* Graverobbers must wait an amount of time settable in the config.yml to claim someone else head.
* Players claiming their own head get a small speed buff.
* Graverobbers claiming a head get a weakness debuff.
* PlaceholderAPI Support tracks the number of Heads of other players you have collected, and how many of your own heads you have reclaimed.
* Heads cannot be broken by Water, Lava or explosions.
* If somehow a grave is lost or missing, /givegrave <playername> will restore the items to the player and remove all graves for the given playername.

Placeholders:

%deadheads_heads% - # of heads of others you have collected.

%deadheads_reborn% - # of times you have been reborn collecting your own head.