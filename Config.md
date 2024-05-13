## Default Config File with Notes

``` yaml
# Minimum and Maximum stacks of different items for regular chests
min-chest-content: 3
max-chest-content: 6
# Minimum and Maximum stacks of different items for Barrels
min-barrel-content: 4
max-barrel-content: 7
# Minimum and Maximum stacks of different items for Trapped Chests
min-trapped-chest-content: 4
max-trapped-chest-content: 7
# Number of supply-drops dropped simultaneously, 1 by default
num-supply-drops: 1
# Minimum and Maximum stacks of different items for supply drops
min-supply-drop-content: 2
max-supply-drop-content: 6
# Players Per Team
players-per-team: 1
# Length of the game in seconds (default: 900)
game-time: 900
# Length of the grace period (time after which PvP is enabled) in seconds, use 0 for no grace period,(default: 30)
grace-period: 30
# Interval of supplydrops landing inside the map in seconds, use any time higher than game-time for no supplydrops, (default: 30)
supplydrop:
  interval: 30
# Interval of chests being refilled in seconds, use any time higher than game-time for no chestrefills, (default: 600)
chestrefill:
  interval: 180
auto-start:
  enabled: false
  players: 8
# Minimum number of players in a game, default is 2
min-players: 2
# Maximum number of players in a game, default is 24
max-players: 24
# Enable or disable players spectating on death, default is false, set to true to enable
spectating: true
# Enable auto-joining of games, default is false, set to true to enable
auto-join: true
# Border settings
border:
  # Border size in blocks, use size bigger than arena for no border, (default: 100)
  size: 700.0
  # Time in seconds after which border starts shrinking, use any time higher than game-time for no border, (default: 180)
  start-time: 180
  # Time in seconds after which border stops shrinking (default: 780)
  end-time: 780
  # Final border size in blocks, use size bigger than arena for no border, (default: 40)
  final-size: 40
  # X and Z Coordinates of the center of the border, (default: 0, 0)
  center-x: 0
  center-z: 0
# Buffing bedrock players when playing using geyser
bedrock-buff:
  enabled: false
  # Effects applied to bedrock players
  effects:
    - DAMAGE_RESISTANCE
    - SPEED
# Applying temporary buffs for killing players
killer-effects:
  - effect: DAMAGE_RESISTANCE # Effect type according to bukkit enum
    duration: 300 # Duration in ticks, 20 ticks = 1 second
    level: 0 # Effect level, 0 for base level
  - effect: INCREASE_DAMAGE
    duration: 300
    level: 0
  - effect: REGENERATION
    duration: 600
    level: 0
  - effect: ABSORPTION
    duration: 30
    level: 0
# For more information on changing potion effects, see https://github.com/cantankerous-ally/Hunger-Games/wiki/Cheat-Sheets/

```

## Chests and Supplydrops

This section of the config.yml file allows you to customize the loot distribution in the HungerGames plugin.

### Chests
`min-chest-content` and `max-chest-content`: This setting determines the number of items in regular chests when they're refilled. Default values are 3 and 6 respectively.  
`min-barrel-content` and `max-barrel-content`: This setting determines the number of items in barrels when they're refilled. Default values are 4 and 7 respectively.  
`min-trapped-chest-content` and `max-trapped-chest-content`: This setting determines the number of items in trapped chests when they're refilled. Default values are 4 and 7 respectively.
`chestrefill.interval`: This setting determines the interval in seconds at which chests are refilled. If the value is higher than the game time, chests will not be refilled. The default value is 180.  
### Supply Drops
`num-supply-drops`: This setting determines the number of supply drops that are dropped simultaneously. The default value is 1.  
`min-supply-drop-content and max-supply-drop-content`: Define the range of item stacks in supply drops. Default values are 2 and 6 respectively.  
`supplydrop.interval`: This setting determines the interval in seconds after which supplydrops are spawned. If the value is higher than the game time, supplydrops will not be spawned. The default value is 30.  

By adjusting these settings, you can control the loot distribution in your HungerGames matches, making the game more challenging or easier based on your player base's preferences.

## 