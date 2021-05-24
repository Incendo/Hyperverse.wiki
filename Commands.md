# Command Reference

| Command | Permission | Aliases |
|------------|------------|---------|
|`/hyperverse`|`hyperverse.worlds`|`/hv`, `/worlds`, `/world`|
## Misc
**/hvtp**\
Permission: `hyperverse.teleport`\
Aliases: `hyperverse teleport`, `hyperverse tp`\
Description: Teleport between hyperverse worlds\
Syntax: `/hvtp <world>`

**/hvtp**\
Permission: `hyperverse.teleport.other`\
Aliases: `hyperverse teleport`, `hyperverse tp`\
Description: Teleport between hyperverse worlds\
Syntax: `/hvtp <world> <players>`

**/hvtpgroup**\
Permission: `hyperverse.teleportgroup`\
Aliases: `hyperverse teleportgroup`\
Description: Teleport to the last saved location in a specified profile-group\
Syntax: `/hvtp <world> <players>`

**/hvf**\
Permission: `hyperverse.find`\
Aliases: `hvfind`, `hyperverse find`, `hyperverse where`\
Description: See what world a player is in\
Syntax: `/hvf <player>`

**/hvwho**\
Permission: `hyperverse.who`\
Aliases: `hyperverse who`\
Description: Find the current players in a world\
Syntax: `/hvwho [world]`

**/hvreload**\
Permission: `hyperverse.reload`\
Aliases: `hyperverse reload`\
Description: Reload the Hyperverse configuration files

**/hyperverse debugpaste**\
Permission: `hyperverse.debugpaste`\
Description: Create a debug paste. This will upload your configuration files to Athion. Beware!

**/hyperverse multiverse**\
Permission: `hyperverse.plugin.import`\
Description: Import Multiverse configurations

**/hyperverse myworlds**\
Permission: `hyperverse.plugin.import`\
Description: Import MyWorlds configurations

**/hyperverse plugin**\
Permission: ` `\
Description: Show plugin plugin information

## Informational
**/hvl**\
Permission: `hyperverse.list`\
Aliases: `hyperverse list`, `hyperverse l`, `hyperverse worlds`\
Description: List Hyperverse worlds

**/hvi**\
Permission: `hyperverse.info`\
Aliases: `hyperverse info`, `hyperverse i`\
Description: View world info\
Syntax: `/hvi <world>`

## Management
**/hyperverse create**\
Permission: `hyperverse.create`\
Description: Create a new world\
Syntax: `/hyperverse create <world> [generator: plugin name, vanilla][:[args]] [type: overworld, nether, end] [seed] [generate-structures: true, false] [features: normal, flat, amplified, bucket] [settings...]`

**/hvimport**\
Permission: `hyperverse.import`\
Aliases: `hyperverse import`\
Description: Import a world into Hyperverse\
Syntax: `/hvimport <worldName> <generator> [worldType=over_world]`

**/hyperverse unload**\
Permission: `hyperverse.unload`\
Description: Unload a world\
Syntax: `/hyperverse unload <world>`

**/hyperverse load**\
Permission: `hyperverse.load`\
Description: Load a world\
Syntax: `/hyperverse load <world>`

**/hyperverse flag set**\
Permission: `hyperverse.flag.set`\
Description: Set a world flag\
Syntax: `/hyperverse flag set <hyperWorld> <flag> <value>`

**/hyperverse flag remove**\
Permission: `hyperverse.flag.set`\
Description: Remove a world flag\
Syntax: `/hyperverse flag remove <hyperWorld> <flag>`

**/hyperverse flag info**\
Permission: `hyperverse.flag.info`\
Description: Remove a world flag\
Syntax: `/hyperverse flag info <hyperWorld> <flag>`

**/hyperverse gamerule set**\
Permission: `hyperverse.gamerule.set`\
Description: Set a world game rule\
Syntax: `/hyperverse gamerule set <hyperWorld> <gameRule> <value>`

**/hyperverse gamerule remove**\
Permission: `hyperverse.gamerule.set`\
Description: Remove a world game rule\
Syntax: `/hyperverse gamerule remove <hyperWorld> <gameRule>`

**/hyperverse delete**\
Permission: `hyperverse.delete`\
Description: Delete a world\
Syntax: `/hyperverse delete <hyperWorld> [deleteDirectory=false]`

**/hyperverse regenerate**\
Permission: `hyperverse.regenerate`\
Aliases: `hyperverse regen`\
Description: Regenerate a world\
Syntax: `/hyperverse regenerate <world> [randomiseSeed=false]`