The HungerGames plugin supports multiple languages to enhance your gameplay experience. The language used by the plugin will be based on your Minecraft client's language setting.
  
## Supported Languages
The HungerGames plugin provides support for multiple languages. The currently directly supported languages are as follows:  
* English (United States) - en_us
* Spanish (Spain) - es_ES
* French (France) - fr_FR
* Hindi (India) - hi_IN
* Chinese (China) - zh_CN
* Arabic (Saudi Arabia) - ar_SA

These languages are supported through the use of language files, which are saved in the lang directory of the plugin's data folder. Each language has a corresponding .yml file, named with the language code (for example, en_us.yml for English). Please note that these files can have wrong translations due to these being done with the use of AI. If you wish to report wrong translations, please go to contributions section at the bottom. If a language file for a specific language does not exist, the plugin defaults to English. However, you have the option to add a language file of your choice. Please be aware that there can be variations within the same language. For instance, 'fr_fr' and 'fr_ca' are not identical. 

## Adding a New Language
If your preferred language is not supported, you can add it by creating a new language file:
1. Locate the plugins/HungerGames/lang directory in your server's files.
2. Create a new file in this directory. The file name should be the locale code for your language (for example, ja_JP.yml for Japanese) followed by .yml. The locale code for minecraft can be found at [Minecraft Wiki](https://minecraft.wiki/w/Language)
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
