The HungerGames plugin supports multiple languages to enhance your gameplay experience. The language used by the plugin will be based on your Minecraft client's language setting.
  
## Supported Languages
The HungerGames plugin provides support for multiple languages. The currently supported languages are as follows:  
English (United States) - en_us
Spanish (Spain) - es_ES
French (France) - fr_FR
Hindi (India) - hi_IN
Chinese (China) - zh_CN
Arabic (Saudi Arabia) - ar_SA

These languages are supported through the use of language files, which are saved in the lang directory of the plugin's data folder. Each language has a corresponding .yml file, named with the language code (for example, en_us.yml for English). If a language file for a specific language does not exist, the plugin defaults to English. However, you have the option to add a language file of your choice. Please be aware that there can be variations within the same language. For instance, 'fr_fr' and 'fr_ca' are not identical.

## Adding a New Language
If your preferred language is not supported, you can add it by creating a new language file:
1. Locate the plugins/HungerGames/lang directory in your server's files.
2. Create a new file in this directory. The file name should be the locale code for your language (for example, ja_JP.yml for Japanese) followed by .yml. The locale code for minecraft can be found at [Minecraft Wiki](https://minecraft.wiki/w/Language)
3. Open the new file in a text editor.
4. Add the message keys and their translations to the file. Each line should be in the format key: "Translation". For example:

```yaml
game-start: "Le jeu a commencé!"
grace-start: "La période de grâce a commencé! Le PvP est désactivé."
grace-end: "La période de grâce est terminée! Le PvP est activé."
```
5. Save and close the file.
