The guide explains configuring the main `config.json` file for SkiesClear
> ```json
> {
>   "debug": false,
>   "clears": {}
> }
> ```
# Config Options
### Debug
Toggles the debugging status to make finding mistakes easier. Actual errors with the mod will still be displayed even if false. This is not recommended to leave enabled as it may display a lot of information. Can also be toggled using the command `/skiesclear debug`.
>```json
> "debug": false
>```
### Clears
A map of "clear" instances that will run based on the specified options. You can create as many instances as you want, though less is usually better!
>```json
> "clears": {}
>```


# Clears
A map of clear instance is an independently running timer that has many options for deciding what to clear and what not to clear. Each instance needs a uniquely identified name that can be used in various commands and for debugging purposes.
>```json
> "clears": {
>   "example": {
>     "enabled": true,
>     "interval": 60,
>     "dimensions": [],
>     "clear_persistent": false,
>     "clear_named": false,
>     "messages": {},
>     "sounds": {},
>     "clearables": {}
>   }
> }
>```
### Enabled
The enabled setting will toggle if this clear instance should be running on the specified interval. This can be used to have manually ran clear instances via command instead of automated ones.
>```json
> "enabled": true
>```
### Interval
The amount of seconds between activation of the instance. This must be a number greater than 0 or the instance will not run.
>```json
> "interval": 60
>```
### Dimensions
A list of dimensions that this instance will only run in. Defining no dimensions will enable it to work in all dimensions.
>```json
> "dimensions": [
>   "minecraft:overworld"
> ]
>```
### Clear Persistent
Toggles whether persistent marked entities should be cleared when a entity marked as such is cleared. True will mean persistent entities can be cleared.
>```json
> "clear_persistent": false
>```
### Clear Named
Toggles whether named entities should be cleared when a entity that is named is cleared. True will mean named entities can be cleared. Named entities are also marked as persistent by Minecraft.
>```json
> "clear_persistent": false
>```
### Messages
Define the messages sent by a clear instance. There are three options are available for defining messages: the clear message, the warning message(s), and the info message.
>```json
> "messages": {
>   "clear": [
>     "",
>     "<dark_red><b>!!</b> <green>Successfully cleared <white>%clear_amount%</white> entities! Clearing again in <white>%clear_time%</white>",
>     ""
>   ],
>   "warnings":  {
>     "10": [
>       "",
>       "<dark_red><b>!!</b> <red>An entity clear is incoming in <white>%time_remaining%</white>! Most entities will be removed.",
>       ""
>     ],
>     "5": [
>       "",
>       "<dark_red><b>!!</b> <red>An entity clear is incoming in <white>%time_remaining%</white>! Most entities will be removed.",
>       ""
>     ]
>   },
>   "info": [
>     "<red>The Example Clear will be clearing in <white>%time_remaining%</white>!"
>   ]
> }
>```
#### Clear Message
The clear message is the message sent when the clear instance is activated and potentially clears entities. It is a list of strings that will be sent to all players online. Valid placeholders are:
- `%clear_time%` - the amount of time until the next clear
- `%clear_amount%` - amount of total entities cleared
- `%clear_amount_items%` - amount of specifically items cleared
- `%clear_amount_pokemon%` - amount of specifically Pokemon cleared
- `%clear_amount_entities%` - amount of entities (not including items or Pokemon) cleared
#### Warning Message(s)
The warning messages are messages sent when the clear instance reaches a defined amount of time before the clear. It is a map of seconds until clear to list of string messages that will be sent to all players online. Any amount of time between 1 and the `interval` can be entered. Valid placeholders are:
- `%time_remaining%` - the amount of time remaining until the next clear
#### Info Message
The info messages are messages sent when the checking the current status of a clear via the `/clear info <clear_id>` command. It is a list of string messages that will be sent to the activating player. Valid placeholders are:
- `%time_remaining%` - the amount of time remaining until the next clear
### Sounds
Define the sounds sent by a clear instance. There are two options are available for defining messages: the clear sound and the warning sound(s).
>```json
> "sounds": {
>   "clear": {
>     "sound": "minecraft:block.amethyst_block.break",
>     "volume": 0.2,
>     "pitch": 0.5
>   },
>   "warnings": {
>     "10": {
>       "sound": "minecraft:block.note_block.cow_bell",
>       "volume": 0.2,
>       "pitch": 0.5
>     },
>     "5": {
>       "sound": "minecraft:block.note_block.cow_bell",
>       "volume": 0.2,
>       "pitch": 0.5
>     }
>   }
> }
>```
#### Clear Sound
The clear sound is the sound sent when the clear instance is activated and potentially clears entities. You can define the Identifier used for the sound, the volume, and the pitch.
>```json
> "clear": {
>   "sound": "minecraft:block.amethyst_block.break",
>   "volume": 0.2,
>   "pitch": 0.5
> }
>```
#### Warning Sound(s)
The warning sounds are sounds sent when the clear instance reaches a defined amount of time before the clear. It is a map of seconds until clear to a sound that will be sent to all players online. Any amount of time between 1 and the `interval` can be entered (typically this should line up with warning messages). You can define the Identifier used for the sound, the volume, and the pitch.
>```json
> "warnings": {
>   "10": {
>     "sound": "minecraft:block.note_block.cow_bell",
>     "volume": 0.2,
>     "pitch": 0.5
>   },
>   "5": {
>     "sound": "minecraft:block.note_block.cow_bell",
>     "volume": 0.2,
>     "pitch": 0.5
>   }
> }
>```
### Clearables
Define the options that the clear instance will use to determine what type of entities it should and should not clear. The options are split into three distinct sections, that being items (dropped items), Cobblemon (pokemon), and entities (anything else that isnt an item or Pokemon). Each section has their blacklists/whitelists tuned specifically for that section.
>```json
> "clearables": {
>   "items": {
>     "enabled": true,
>     "blacklist": [],
>     "whitelist": []
>   },
>   "cobblemon": {
>     "enabled": true,
>     "blacklist": [],
>     "whitelist": []
>   },
>   "entities": {
>     "enabled": false,
>     "blacklist": [],
>     "whitelist": []
>   }
> }
>```
#### Item Clearables
Define the options for what times of items should be cleared.
>```json
> "items": {
>   "enabled": true,
>   "blacklist": [],
>   "whitelist": []
> }
>```
##### Enabled
Defines whether the item clearables section should be enabled. False will mean it will not *specifically* try and clear items. The entities clearables section can still clear items if you do not blacklist the `minecraft:item` entity.
>```json
> "enabled": false
>```
##### Blacklist
The blacklist is a list of item Identifiers that defines which items should not be cleared. Items listed cannot be cleared. If the whitelist has entries, the item must both be whitelisted and not blacklisted to be cleared.
>```json
> "blacklist": [
>   "minecraft:dirt"
> ]
>```
##### Whitelist
The whitelist is a list of item Identifiers that defines which items can be cleared. Items listed will be the only ones possible to be cleared. If the blacklist has entries, the item must both be whitelisted and not blacklisted to be cleared.
>```json
> "whitelist": [
>   "minecraft:stone"
> ]
>```
#### Cobblemon Clearables
Define the options for what times of Pokemon can be cleared. This section requires Cobblemon to be installed in order to work.
>```json
> "cobblemon": {
>   "enabled": true,
>   "blacklist": [],
>   "whitelist": []
> }
>```
##### Enabled
Defines whether the Pokemon clearables section should be enabled. False will mean it will not *specifically* try and clear Pokemon. The entities clearables section can still clear Pokemon if you do not blacklist the `cobblemon:pokemon` entity.
>```json
> "enabled": false
>```
##### Blacklist
The blacklist is a list of strings that defines which Pokemon should not be cleared. Pokemon listed cannot be cleared. If the whitelist has entries, the Pokemon must both be whitelisted and not blacklisted to be cleared. How to specify a species or type of Pokemon for blacklisting/whitelisting is explained in [Specifying Pokemon](#specifying-pokemon).
>```json
> "blacklist": [
>   "cobblemon:pikachu",
>   "#owned",
>   "#battling",
>   "#shiny",
>   "#legendary",
>   "#ultrabeast"
> ]
>```
##### Whitelist
The whitelist is a list of strings that defines which Pokemon can be cleared. Pokemon listed will be the only ones possible to be cleared. If the blacklist has entries, the Pokemon must both be whitelisted and not blacklisted to be cleared. How to specify a species or type of Pokemon for blacklisting/whitelisting is explained in [Specifying Pokemon](#specifying-pokemon).
>```json
> "whitelist": [
>   "#shiny"
> ]
>```
#### Entity Clearables
Define the options for what times of entities should be cleared. This option is ran after the entity is checked whether its an Item or Pokemon, but it's still possible for either of those two to make their ways to this point if specifically disabled.
>```json
> "entities": {
>   "enabled": true,
>   "blacklist": [],
>   "whitelist": []
> }
>```
##### Enabled
Defines whether the entity clearables section should be enabled. False will mean it will not clear any entities that haven't already been cleared.
>```json
> "enabled": false
>```
##### Blacklist
The blacklist is a list of entity Identifiers that defines which entities should not be cleared. Entities listed cannot be cleared, if not already cleared. If the whitelist has entries, the entity must both be whitelisted and not blacklisted to be cleared.
>```json
> "blacklist": [
>   "minecraft:zombie"
> ]
>```
##### Whitelist
The whitelist is a list of entity Identifiers that defines which entities can be cleared. Entities listed will be the only ones possible to be cleared, if not already cleared. If the blacklist has entries, the entity must both be whitelisted and not blacklisted to be cleared.
>```json
> "whitelist": [
>   "minecraft:pig"
> ]
>```


# Specifying Pokemon (cobblemon)
There are two different ways to specify how to configure specifying which species or type of Pokemon can or cannot be cleared. Either through the species Identifier or through pre-defined tags.
## Species
You can specify species Identifiers to configure their clear-ability. This is simply a `modid:id` format. All Cobblemon defined species use the `cobblemon` Mod ID, so ensure you use that or it may be ignored. Examples:
- `cobblemon:pikachu`
- `cobblemon:rayquaza`
## Tags
You can specify tags to cover a wider range of Pokemon. All tags are pre-defined within the mod and must be one of the ones listed below:
- `#owned` - The Pokemon is owned by a player
- `#battling` - The Pokemon is currently in battle
- `#shiny` - The Pokemon is a shiny
- `#legendary` - The Pokemon has the legendary tag (defined in the species file)
- `#ultrabeast` - The Pokemon has the ultrabeast tag (defined in the species file)
- `#busy` - The Pokemon is currently busy (typically battling or catching)
- `#uncatchable` - The Pokemon has the uncatchable tag
- `#aspect=<ASPECT>` - The Pokemon has the defined aspect applied (ex: `#aspect=alolan`)