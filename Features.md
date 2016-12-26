FriskStick offers a variety of features for frisking players that are sure to liven up any drug RPG server!

#Frisking
Of course, the major feature of FriskStick is the frisking system. To frisk someone, all a player has to do is right click on them while holding a stick. Yes, it's that easy! After the "frisk request" has been made (i.e. the player has right clicked), the player on the receiving end has one of two options. The first is surely the easier of the two; all the player has to do is stand there for a configurable amount of time (see [[Config|config]] for more information). After enough time has passed, the player will be frisked. The other option, however...

###Beatdown Mode
The second of the two options is to run. That's right, just _take off_ from the cop and try to avoid being frisked altogether. Now, of course, if the player does this, it won't be quite that easy; taking this action will activate _beatdown mode_. In beatdown mode, the player won't take damage normally. Instead, the damage that the player would've taken goes to a different health system created by the plugin. This health system _does not regenerate_; no damage taken during beatdown mode can be "taken back" by eating or through potion effects. Every time the player takes damage, he/she will be notified of how much health they have left. If the player lasts a certain amount of time without taking too much damage, great! That player is safe and beatdown mode is deactivated. But if the player's health at any time during beatdown mode falls to zero, either because the cop was able to deal enough damage or because of natural reasons, the original frisk attempt will go through and the player will be frisked.

###Auto-Jailing
The auto-jailing feature complements the frisking mechanism. If this feature is enabled, players who are frisked and have drugs found on them will be automatically jailed.

#Reporting
The other big feature of FriskStick is the reporting system. This command-based system is fairly simple; at any time, a player (with the proper permissions, of course) may report another player for possessing drugs. This report will then be immediately relayed to players who can receive reports. Additionally, depending on their permissions, players can view a list of all reports that have been made and even remove reports that are no longer needed.