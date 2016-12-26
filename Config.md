#Config
FriskStick is a highly configurable plugin. This page breaks down the configuration file (`config/friskstick/friskstick.conf`) to help clarify any questions you may have.

**Note: Some values use variables that will be replaced by the plugin when it needs them. If variables are used, they will be listed and explained along with the value.  

Additional Note: In addition to variables, messages also use Minecraft's [formatting codes](http://minecraft.gamepedia.com/Formatting_codes) to display colors in chat. These codes consist of an ampersand (&) and a single character determining the formatting code to use.

##Plugin Options
**drugs**  
This is a list of drugs recognized by FriskStick. To add more entries, just append a comma to the last entry and add a new entry using this format: `{name : "insertnamehere", id : "insertidhere"}`. The values for each entry are as follows:
* **name** - The name that will be used by the plugin when telling players what was found during a frisk. This can be pretty much anything you want; it doesn't affect the functionality of the plugin at all.
* **id** - The actual id of the drug as recognized by Minecraft (for a complete list of ids, click [here](http://minecraft-ids.grahamedgecombe.com/)). If the item contains [metadata](http://minecraft.gamepedia.com/Data_values), the data value should be separated from the id with a single space (see the last 3 entries in the default config file for examples).

**enable-auto-jailing**  
Set this to `true` if you want to enable the auto-jailing feature. Otherwise, set it to `false`.  

**jail-command**  
This is the command that will be run to jail a player if auto-jailing is enabled. If you modify this value, note that a beginning slash is not required.
* **Variables:**
    * **%player%** - The player being jailed
    * **%jail%** - The jail to send the player to (picked randomly out of the jails listed in **jail-list**)

**jail-list**  
The list of possible jails to which a player can be sent.

**enable-reporting**  
Set this to `true` if you want the reporting system to be active. Otherwise, set it to `false`.

##Beatdown Mode  
**enable-beatdown-mode**  
Set this to `true` if you want beatdown mode to be enabled. Otherwise, set it to `false`.

**frisk-request-player-msg**  
The message to send to a player when someone is attempting to frisk them.
* **Variables**
    * **%cop%** - The name of the player trying to frisk them
    * **%time%** - The amount of time (in seconds) the player has to respond; defined by the value of **grace-period**

**frisk-request-cop-msg**  
The message to send to a player trying to frisk someone.
* **Variables**
    * **%player%** - The name of the player they're trying to frisk
    * **%time%** - The amount of time (in seconds) the player has to respond; defined by the value of **grace-period**

**grace-period**  
The amount of time (in seconds) a player has to either comply to a frisk request or run away.

**beatdown-radius**  
How many blocks a player must go from their position at the start of a frisk request in order to be considered "on the run".

**on-the-run-player-msg**  
The message to send to a player when they run away from a frisk request.  
* **Variables:**
    * **%time%** - The amount of time (in minutes) for which the player will be on the run; defined by the value of **beatdown-time-limit**


**on-the-run-cop-msg**  
The message to send to a player when the person they're trying to frisk runs away.  
* **Variables:**
    * **%player%** - The name of the player who ran away
    * **%time%** - The amount of time (in minutes) for which the player will be on the run; defined by the value of **beatdown-time-limit**


**safe-player-msg**  
The message to send to a player when they are safe again.


**safe-cop-msg**  
The message to send to a player when the person they're chasing is safe again.  
* **Variables:**
    * **%player%** - The name of the player they were chasing

**beatdown-health-loss**  
How much damage (in half-hearts) a player on the run can take before getting caught.


**damage-msg**  
The message to send to a player on the run when they take damage. 
* **Variables:**
    * **%health%** - The amount of hearts the player has left

**beatdown-time-limit**  
The amount of time (in minutes) for which a player will be on the run.