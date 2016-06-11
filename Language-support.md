AreaShop has full language support, after starting the plugin you will find a `lang` folder inside the plugin folder, which contains all the language files supplied by default ([currently supported languages](https://github.com/NLthijs48/AreaShop/tree/master/AreaShop/src/main/resources/lang)). These files will be overwritten each reload/restart of the server to keep them up-to-date.

If you need a language that is not yet available by default then you have 2 options:

1. Translate AreaShop to your language of choice on [Transifex](https://www.transifex.com/evolution-coding/areashop/) (translation platform).
  * Will be included in AreaShop with the next update when it is translated for more as 70%.
  * You can easily collaborate with others to get it done easier.
  * The translations need to be neutral, in the style of the original messages.
2. Create your own language file locally.
  * The translations is not available for others (you can however still send me the translated file).
  * You can style (wording and visually) the messages however you want.

## Translating on Transifex
For translating AreaShop to a new language you can use the Transifex platform, first got to the [Transifex project page for AreaShop](https://www.transifex.com/projects/p/areashop/). At this site you need to create an account, and after that you can request to be translator of one of the existing languages or request a language to be added. After you have done this I have to approve you as a translator, when that is done you can start. I prefer requests for the general language, and not the language with the additional suffix for a certain country. This is because I don't think it is necessary to have two almost identical translations if a language is used in more as one country.

#### Translating
The default project page lists the available languages and how far those are done. If you click the name of a translation it will take you to a page listing all files that need translation (currently only `EN.yml` and that will probably stay like that). If you click this file it will open a popup where you can see how many strings/words/remaining strings there are. In this popup you can click the "Translate now" button to start translating. That will take you to the editor for translations. There you can see the original text and current translation at the left side. If you click one of them you can start adding a translation in the box on the right.

In the bar on top you can select the `Untranslated` tab to only see the strings that still need a translation. The site also features a review system that is normally used if more then one user is translating, you currently don't have to do anything with that. If you have translated something you can also leave notes about it if you for example are not sure about the translation.

#### Keeping track of common words
There is also a feature called `Glossary`, this is sort of a dictionary for this plugin. You can add common words like `region` into this to get a consistent translation throughout the plugin (basically just to remember what kind of word you used for certain things).

#### Details
Please leave the color and formatting codes the same as the original and try to keep all replacement tags like `%0%` in the strings. Otherwise translations would be inconsistent or missing information. Before releasing a version I will download the translations, add a header to them with some information (including a mention of the translators) and then I add them to the plugin.

## Translating locally
Copy the source file of your choice (you probably want to start with English), preferably change the name of the file to `<servername>.yml`. If you change it to a language code of a language that is currently not in AreaShop it could become overwritten when that specific language is added to a new version of AreaShop later.

The %0% things are placeholders for values that are added when sending the string to the player. You can rearrange them but it is not recommended to delete them because then players will miss certain parts of information. If you have created your own language file then change the config to use your file, you need to change the `language` setting in config.yml for this. Use the part of the filename before `.yml` in this setting. The plugin will try to use the string from your specified language file first, but will fall back to the default English string if it can't find it (so you can also just create a language file with just the strings you want to change).

## Message format
AreaShop 2.3.0 and higher will use a message format that supports tooltips and executing commands when the player clicks the message. Examples and details about this format can be found [here](https://github.com/NLthijs48/FancyMessageFormat/blob/master/Specifications%20%26%20Guidelines.md), the AreaShop language file can be found [here](https://github.com/NLthijs48/AreaShop/blob/master/AreaShop/src/main/resources/lang/EN.yml), which contains the default messages.