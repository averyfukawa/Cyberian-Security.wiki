# Functionality
The saving system is a script that saves the current state of the game. It also functions as the loading system
## Saving
The playerSaveData class store the following information:

- opened browser tab
- case status
- mission system state
- placed case folders
- printed pages
- sticky notes

The script is assigned to the typewriter gameobject.

### loading
It also features the loading script. When used this script will load the game back to the saved state.

# Binary saving  
The save file is a binary file containing all the information that is being saved.  
It is located at Application.persistentDataPath + "player.save"  
We've decided to use binary saving because it has a relatively small file size.

# Dictionaries
The saving system uses custom made Dictionaries because normal dictionaries aren't serialisable and thus can't be saved.

## Artifical dictionaries  

### CaseData  
this saves the status and  id of the case. this lets us retrieve the status of the case.

### Emaillistingdictionary  
This custom made dictionary keeps track of all the case prefabs   

### EmailListingPosition  
This class keeps track of te position of the email in the emailbox. This is used to set the email at the right place when its being loaded.  

### PrintStatusSave  
his keeps track of the page if it has been saved or not. In order to avoid that pages are able to be dubble printe 



