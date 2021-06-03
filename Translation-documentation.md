# Translation documentation

 ***
## All Translation scripts
* ArtificialDictionaryStoring
* ArtificialDictionaryWarning
* LanguageScript
* TranslationObject
* TranslationScript
***
## Description of scripts

### ArtificialDictionaryStoring
Used to store the prefab and the list of names of all the TextMeshPro objects in their childs.
### ArtificialDictionaryWarning
Used to store the actual data of the GameObject that has a translation script, the objectName so that searching through the list becomes a little easier and a boolean to disable or enable warning for that specific gameObject.
### LanguageScript
This is the Manager script of the translation system, in the scene this is used to edit which languages you are on, as well as adding translation script to every TMP gameObject and turning off warnings for when you haven't filled the translation in yet.
### TranslationObject
This is also a artificial dictionary in that it saves the enum for which language the translation is as well as the translation as a string.
### TranslationScript
This is the script that will be attached to every TMP object through the languageScript, it will check the current active language and check it's list of translation to fill the tmp with the correct translation.