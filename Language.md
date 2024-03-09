The HungerGames plugin supports multiple languages to enhance your gameplay experience. The language used by the plugin will be based on your Minecraft client's language setting.
  
## Supported Languages
The HungerGames plugin provides direct support for the following languages, meaning they work out-of-the-box without the need for additional language files:  
* English (United States) - en_us
* Spanish (Spain) - es_ES
* French (France) - fr_FR
* Hindi (India) - hi_IN
* Chinese (China) - zh_CN
* Arabic (Saudi Arabia) - ar_SA

These languages are supported through the use of language files, which are saved in the lang directory of the plugin's data folder. Each language has a corresponding .yml file, named with the language code (for example, en_us.yml for English). Please note that these files may contain inaccuracies in translations as they were generated using AI. If you wish to report any inaccuracies in translations, please refer to the [contributions](https://github.com/Ayman-Isam/Hunger-Games/wiki/Language/#contributions) section at the bottom of this document. If a language file for a specific language does not exist, the plugin defaults to English. However, you have the option to add a language file of your choice. Please be aware that there can be variations within the same language. For instance, 'fr_fr' and 'fr_ca' are not identical. 

## Adding a New Language
If your preferred language is not supported, you can add it by creating a new language file:
1. Locate the plugins/HungerGames/lang directory in your server's files.
2. Create a new file in this directory. The file name should be the locale code for your language (for example, ja_JP.yml for Japanese) followed by .yml. The locale code for Minecraft can be found at [Minecraft Wiki](https://minecraft.wiki/w/Language). If your language is not in the wiki list, it means that Minecraft doesn't support the language
3. Open the new file in a code/text editor that supports yaml, for example [VSCode](https://code.visualstudio.com/).
4. Add the message keys and their translations to the file. Each line should be in the format key: "Translation". For example:

```yaml
game-start: "Le jeu a commencé!"
grace-start: "La période de grâce a commencé! Le PvP est désactivé."
grace-end: "La période de grâce est terminée! Le PvP est activé."
```
For the full list of keys, view the en_US sample file at the end of the page. 

5. Save and close the file.

## Updating an Existing Language

If you want to update the translations for an existing language, follow these steps:  
1. Locate the appropriate language file in the plugins/HungerGames/lang directory.
2. Open the new file in a code/text editor that supports yaml, for example [VSCode](https://code.visualstudio.com/).
3. Update the translations as needed. Each line should be in the format - key: "Translation".
4. Save and close the file. Your changes will take effect the next time the server is started.

## Language Errors
If you encounter a "Message not found" error while using the HungerGames plugin, it means that a specific message key could not be found in the language file that the plugin is currently using. This could be due to a missing or incorrect key in the language file.  Here's what you can do to resolve this issue:  
1. Check the console or logs for the missing key: The error message in the console or logs will specify the key that could not be found. For example, it might say "Message not found for key: game-start". In this case, "game-start" is the missing key.  
2. Locate the language file: The language files are located in the plugins/HungerGames/lang directory in your server's files. The file for each language is named with the language code (for example, en_us.yml for English).  
3. Open the language file: Open the language file that your server is using in a text editor. If you're not sure which file your server is using, it's likely using the default language file, which is en_us.yml.  
4. Check for the missing key: Each line in the language file should be in the format key: "Translation". Check if the missing key is in the file. If it's not, that's likely the cause of the error.  
5. Add or correct the missing key: If the key is missing, you can add it to the file. If the key is there but the format is incorrect, you can correct it. Each line should be in the format key: "Translation". For example, if the missing key is "game-start", you might add a line like this:
```yaml
game-start: "The game has started!"
```
6. Save and close the file: After making your changes, save and close the file. The next time the server is started, it will use the updated language file.

If you're still having trouble after following these steps, consider seeking help through [GitHub Issues](https://github.com/Ayman-Isam/Hunger-Games/issues) or our [Discord Server](https://discord.com/invite/qcRfPHnZtp).

## Contributions

We welcome language contributions section to the HungerGames plugin. There are two main ways you can contribute:

### Translating the Plugin

If you're fluent in a language that the plugin doesn't yet support, we'd appreciate your help in translating it. Here's how you can do this:

1. Fork the HungerGames repository on GitHub.
2. Create a new language file in the `lang` directory. The file name should be the locale code for your language (for example, `ja_JP.yml` for Japanese) followed by `.yml`.
3. Translate the messages in the file. Each line should be in the format `key: "Translation"`.
4. Once you've finished translating, commit your changes and create a pull request.

### Suggesting Updates to Current Language Files

If you've noticed an error or room for improvement in one of our current language files, we'd appreciate your help in updating it. Here's how you can do this:

1. Fork the HungerGames repository on GitHub.
2. Locate the language file you want to update in the `lang` directory.
3. Make your changes to the file. Each line should be in the format `key: "Translation"`.
4. Once you've finished making changes, commit your changes and create a pull request.

### Discord Server

If you're not comfortable with using GitHub, you can also suggest translations or updates to language files through our Discord server. Please send your suggestions in a format that's easy for us to understand and implement.

We appreciate all contributions, and we're excited to see how you can help improve the HungerGames plugin!

## Sample file - en_US

```yaml
time-remaining: "Time remaining"
no-permission: "You do not have permission to run this command."
no-server: "This command can only be executed by players."

arena:
  save-error: "Could not save arena.yml to "
  stick-left: "Left-click to select position 1."
  stick-right: "Right-click to select position 2."
  given-stick: "You have been given an Arena Selector."
  region-created: "Region created and saved to arena.yml!"
  invalid-values: "Invalid position values detected!"
  no-values: "You must set both positions first using the Arena Selector."

border:
  usage: "Usage: border <size> <center-x> <center-z>."
  invalid-arguments: "Invalid values detected. Please enter valid numbers!"
  wrong-world: "World not found. Please set the level-name in server.properties to 'world', level-name=world."
  args-1: "<size>"
  args-2: "<center-x>"
  args-3: "<center-z>"

chestrefill:
  no-arena: "Create an arena first to run this command!"
  created-items: "Created a new items.yml file!"
  failed-items: "Could not create items.yml file!"
  failed-locations: "Could not save chest locations to file!"
  chest-refilled: "Chests have been refilled!"

endgame:
  not-started: "The game has not started yet!"
  ended: "The game has ended."

scanarena:
  region-undef: "The area region is not defined in the config."
  saved-locations: "Chest locations have been saved."
  failed-locations: "Could not save chest locations to file!"

setspawn:
  stick-name: "Spawn Point Selector."
  given-stick: "You have been given a Spawn Point Selector."
  spawn-reset: "Spawn Points have been reset."

startgame:
  min-players: "There must be at least %d players to start the game!"
  set-spawn-arena: "Set up the arena and spawn points first!"
  set-spawn: "Set up spawn points first!"
  set-arena: "Set up the arena first!"
  started: "The game has already started!"
  starting: "The game is currently starting."
  20-s: "The game will start in 20 seconds!"
  15-s: "15 seconds left!"
  10-s: "10 seconds left!"
  5-s: "5 seconds left!"
  4-s: "4 seconds left!"
  3-s: "3 seconds left!"
  2-s: "2 seconds left!"
  1-s: "1 second left!"

supplydrop:
  no-arena: "Create an arena first to run this command!"
  created-items: "Created a new items.yml file!"
  failed-items: "Could not create items.yml file!"
  append-1: "Spawned "
  append-2: " supply drops at "

game:
  game-start: "The game has started!"
  grace-start: "The grace period has started! PvP is disabled."
  grace-end: "The grace period has ended! PvP is enabled."
  score-name: "Game Info"
  score-time: "Time Left:"
  score-alive: "Players Alive:"
  score-border: "Border Size:"
  game-end: "The game has ended!"
  winner-text: " is the winner!"
  time-up: "The time is up! No one won the game!"

setarena:
  first-pos-1: "First position set at X="
  first-pos-2: ", Y="
  first-pos-3: ", Z="
  second-pos-1: "Second position set at X="
  second-pos-2: ", Y="
  second-pos-3: ", Z="

setspawnhandler:
  failed-save: "Could not save config to the specified location."
  duplicate: "You can't choose the same block for two spawn points!"
  position-set: "Position "
  max-spawn: "You have reached the maximum number of spawn points!"
  game-started: "Game has already started."
  joined-message-1: " has joined ["
  joined-message-2: "/"
  joined-message-3: "]"
  spawn-filled: "All spawn points are currently occupied!"

borderhandler:
  start-shrink: "The world border has started to shrink."
```

