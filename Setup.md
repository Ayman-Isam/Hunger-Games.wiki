# HungerGames Plugin Setup Guide

This guide will walk you through all the steps required to run the HungerGames plugin and create a game.

For the video tutorial visit [Youtube](https://www.youtube.com/watch?v=NEyW5ocOUv8)

## Downloading Plugin

Download the plugin from [Modrinth](https://modrinth.com/mod/hungergames) or [SpigotMC](https://www.spigotmc.org/resources/hunger-games.111936/) and drag it to the plugins folder of your server. If you don't have experience installing plugins before, watch [this](https://www.youtube.com/watch?v=xHrgbj9nHcE) tutorial.

## Setting up Map

Download a world from anywhere you wish, make your own world or use a plain world. It's recommended to download a Hunger Games specific world. You can find maps almost anywhere but one of the best places to look for maps is [PlanetMC](https://www.planetminecraft.com). A map I would recommend, which I personally use, is [SeaCliff SG](https://www.planetminecraft.com/project/seacliff-sg-a-24-player-hunger-games-survival-games-map-created-by-berserker/) by Berserker Builds. Be sure to also set server settings to your liking such as difficulty. It's recommended to disable mob spawns and set the game mode to adventure since this plugin doesn’t restore the map after a game. Also give yourself operator and creative mode to run the required commands to set up the plugin.

## Setting the Border

Once you have the map set up, you have to set up the world. The border will start shrinking after a certain amount of time so you want the border to be exactly the size or slightly bigger than the world so the whole area is accessible. To that, use the `/hg border num_blocks center_x center_z` command, replace num_blocks with the number of blocks you want your border to be and center_x and center_z with the x and z coordinates of the center of your map. Note that num_blocks represents the total length and width of your border, not the distance from the center to one of the edges. An example of this command would be `/hg border 700 0 10`. Here, 700 is the length of the border, 0 is the x coodinate and 10 is the z coordinate of the center of the border. The border will start to shrink after the game has started, damaging players outside the border. If you wish to disable border shrinking or change the rate of border shrinking, visit the [Config Wiki](https://github.com/cantankerous-ally/Hunger-Games/wiki/Config)

## Creating the Arena

Once you're in the world and have set the world border, the next step would be setting up the arena. The arena selection is responsible for refilling chests and placing Supply Drops. While selecting the arena, you have to make sure that all blocks in the map are in the arena selection. To select the arena, run the command `/hg select`. This will give you an Arena Selector. Now go to one corner of the map and locate the lowest block. Left click that block with the Arena Selector. Then go to the opposite corner and go to the highest block, make sure this is the highest block on the map, if not, place a block there higher than that, an easy way to do that is using the `/hg setblock` command. For the second corner, right click the block. If you're not happy with the block you selected, you can just left click to select the first position and right click for the second. Once you're happy with your selection, you can run `/hg create` and this will create a cubic arena based on the two positions that have been selected. 

## Placing the Chests

If you already downloaded a map online, it might already have chests. You can edit all the chests you want but keep in mind that there are different tiers of chests, with different tiers of loot. There is the regular chest, trapped chest and a barrel. By default, the regular chests have the worst loot and the barrels have the best loot. If you want to change the loot tables for the chests, you can visit the [Items Wiki](https://github.com/cantankerous-ally/Hunger-Games/wiki/Items). Ensure that all the chests in the map are the ones you want. Some maps will have Ender Chests which can't be refilled by the plugin due to them using a different inventory type or Shulker Boxes which are reserved for Supply Drops. In case of that you can manually break and replace them, or use a plugin like Worldedit to replace all the Ender Chests with barrels for example. I personally play with having trapped chests (medium loot) in the middle of the arena and barrels and chests scattered throughout the map. Once you're happy with the different types of chests in your arena, you can run the command `/hg scanarena`. This command will scan the whole arena for chests and save the coordinates to a different file. This command can take up to 30 seconds to execute depending on your server specs, so it's normal for the server to be unresponsive during that time. Please note that if you change the position of chests or replace chests, you need to run the `/hg scanarea` command again.

## Setting the Spawn Points

Once you've set up chests in the map, you can start setting up Spawnpoints. Spawnpoints for this plugin are the locations you want the players to start the game from after joining for the lobby. We'll create the lobby later. In most Hungergames maps, near the center, there are blocks in the center that represent starting points. To set spawn points, run the command `/hg setspawn`. This will give you a spawnselector, to use it just left click the block. This plugin supports up to 24 spawnpoints, and every block you click will be set as one of the spawnpoints. If you misclick or are not happy with the spawnpoints, you can run the command `/hg setspawn` again and this will reset the spawnpoints. While selecting spawnpoints, ensure that the arena is accessible from those spawnpoints.

## Creating the Lobby

Once you're done setting up the Spawn Points, you can set up the lobby. The lobby is the place where the players will spawn before and after games. It's recommended to build the lobby on top of the center of the map so that people can look down on the map, similar to bedwars lobbies. For the lobby you can use anything to build it, glass, wood or barrier blocks, you just have to make sure that people can't escape the lobby. To teleport players from the lobby to one of the spawnpoints, place a sign with the writing '[Join]'(remember to have the brackets). When players right or left click the sign, they'll be teleported to the spawnpoint. If the sign doesn't work, check you have spawn protection disabled since it prevents players from clicking signs.

## Starting the game

Finally, once you have mulitple players in the spawnpoints, you can run the command `/hg start` and this will start a timer of 20 seconds and start the game after this. To learn more about the how the game works, visit gameplay [Gameplay Wiki](https://github.com/cantankerous-ally/Hunger-Games/wiki/Gameplay). To change settings for the game including time, supply drop rate, number of chest items visit the [Config Wiki](https://github.com/cantankerous-ally/Hunger-Games/wiki/Config). Have a fun game!

## Team Mode

This plugin supports a team mode where players are randomly put into teams of players based on the config.yml. To enable it change the key `players-per-team` in the config.yml file to however many players per team you want in the plugin. 

## Map change
The HungerGames plugin supports multiple maps by looking for all the worlds in the server folder and allowing players to switch between them. Here's how it works:  
- World Detection: During the plugin initialization, it scans the server folder for all available worlds. These worlds are then registered as potential maps for the game.  
- Map Registration: Each detected world is registered with its configuration settings, including spawn points, arena boundaries, and other relevant details.  
- Command for Switching Maps: The /hg map <map-name> command is used to switch between maps. The command checks if the specified map exists among the registered worlds.  
- Validation: When a map change is requested, the plugin validates the map name against the registered worlds. If the map exists, the plugin proceeds with the switch; otherwise, it notifies the user that the map was not found.
