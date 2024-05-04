# **Welcome to the DeadHead wiki!**
***



DeadHead is a grave plugin for Minecraft Spigot/Paper, designed for the CivBlock Community Server. 

To put it simply, when a player dies, their head drops at the location containing their inventory.

## FEATURES

* When a player dies DeadHeads places a player head at the death location, containing their inventory.
* Heads have the player skin/skull of the player they belong to.
* Heads give off a tiny particle shower until they are claimed.
* Heads save in a database and persist through reboots.
* Players can claim their own head instantly.
* Graverobbers must wait an amount of time settable in the config.yml to claim someone else head.
* Players claiming their own head get a small speed buff. (can be toggled in config).
* Graverobbers claiming a head get a weakness debuff. (can be toggles in the config).
* Graverobbers get a copy of the player head they claimed when the grave is broken.
* PlaceholderAPI Support tracks the number of Heads of other players you have collected, and how many of your own heads you have reclaimed.

Placeholders:

%deadheads_heads% - # of heads of others you have collected.

%deadheads_reborn% - # of times you have been reborn collecting your own head.