# setUpLanguages
**Returns:** Nothing
## Arguments:
### defaultLanguage
The fallback language that will be selected if the wanted key is not translated to the selected language. 

This is normally the language with which you have developed the app, so it should contain all the translations.
### selectLang
The language to select at first.
### availableLanguagesList
This must be a dictionary with keys representing the language code, and the value must be the language name to show to the user. It's recommended that the display name is the name of the language natively, for example "English" or "Español".

The key must also match the name of the JSON file saved in the set [Language Folder Path](#languageFolderPath).

*Note: If you want to be able to use the [detectLanguage()](https://github.com/ArnyminerZ/JavaScript-Translator/wiki/detectLanguage) function, you must use the ISO language code. You can check the [Mozilla Docs](https://developer.mozilla.org/es/docs/Web/API/NavigatorLanguage/language) for reference.*
### languageFolderPath
The path where all the JSON language files should be. Normally `/lang`.