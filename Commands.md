Here are all the commands for this plugin, note that all commands except for the /start command requires operator to run

## `/select`
Used to get an arena selector, which is used in conjunction with the `/create` command to create the arena

## `/create`
This command is used to create the arena for the game. The arena is the area of the map where the game is played.

## `/chestrefill`
Refills all the chest in the arena. This command serves no function outside debugging.

## `/supplydrop`
Drops a supplydrop with loot in a random location in the arena. Serves no function outiside debugging.

## `/setspawn`
Used get a spawnpoint selector, which is used to set spawnpoints for players to get teleported to before the game starts.

## `/start`
Used to start a game.

## `/end`
Used to end a game before a player wins or the time runs out

## `/scanarea`
Used to scan the arena for chests and saving locations. Needs to be run when the position or type of a chest is changed.

## `/border num_blocks center_x center_z`
Used to set the size of the border in a game. num_blocks needs to be replaced with the width of the border from one end of the border to another, center_x and center_z to set the center of the world border.

## `/move-toggle`
Used to enable and disable the cancelling of player movement in the arena, specially useful for servers not fully dedicated to hungergames. 