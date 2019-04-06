# Purpose
The purpose of scoreboard extension is to allow mods to add their own custom entries into the scoreboard.

## Get scoreboard extension
`local scoreboard_extension = get_mod("scoreboard_extension")`

## Usage
### Register a custom entry
> id : string (must be unique), text : string, type : string ("highest"/"lowest"/nil), callback : function(player_index)

`local result = scoreboard_extension:register_entry(id, text, type, callback)`

> Returns true if the entry was created

### Example

`mod.get_jumps = function(player_index) end`

`local created = scoreboard_extension:register_entry("jumpmod_times_jumped", "Times Jumped", "highest", mod.get_jumps)`

## Dependency and load order?
There is no need to add this mod as a dependency or care about the load order.
Just make sure that all mods are loaded before you register your entries.

You can use the VMF event [on_all_mods_loaded](https://vmf-docs.verminti.de/#/events?id=on_all_mods_loaded) for that.

That way you can simply state there is support for the mod.
