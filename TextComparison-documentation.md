# Text comparison ducumentation
Text comparison is the minigame where you select a suspicious element form a text/image. This is currently the only minigame implemented into the acutal game, with the other minigames having been created but not being used yet. TextComparison uses TextMeshPro to find on which part you clicked.
 ***
## All text comparison scripts

* AnswerChecker

### Discrepancy generators
* DiscrepancyGenerator (Creates discrepancies based on the text provided)
* ImageDiscrepancyGenerator (Changes an image to be a discrepancy)

### Selectable scripts
* ClickableText (Used on every interactable piece of text in textComparison)
* ImageDiscrepancy (used on every selectable image in textComparison)
* TextCreator (The script where in the unity editor you create discrepancies)

### Artificial dictionaries
* DcDifficultyStringDictionary
* Discrepancy
* DcList
***
## Description of scripts

### AnswerChecker
This script checks the answers that have been selected in all the ClickableText script children and then crossreferences it with the answers that are stored in the ClickableText. 

### DiscrepancyGenerator
This script is responsible for the creation of discrepancy text. It will run through the json file with all of the discrepancies and randomly change any words from the text, that also exist in the json file, with different words.

> DiscrepancyMessage(string message, int difficulty): It will randomly create a discrepancy based on the difficulty provided, it will change the string with the discrepancies from the json file also based on the difficulty.

### ImageDiscrepancyGenerator
This script is responsible for changing images as a discrepancy. For instance, it will change the color shade of the image to make it look different. This is mostly used for logo's. It will have a chance of either changing the gradient, if the logo has a text it will have a chance of chaning the font size or the font.

### ClickableText
This script handles which pieces of the text have been selected and will underline those pieces of text. The information of which pieces have been selected will be used by the answerChecker script

### ImageDiscrepancy
This will be attached to the parent image for the logo. It has 2 boolean's that dictate the entire imageDiscrepancy system. It has a bool if it is currently selected, and a boolean if it is a discrepancy or not. So there is a easy way to check if the image is correct in the answerChecker.

### TextCreator
This is the script that is used in unity editor time to manage the creation of discrepancies. In the editor you will get a field that you need to fill in, once you did that you can select a difficulty. After that you can click on the create discrepancy button and the second field will be filled with the discrepancy text, which you can edit however you like. Once you click on save it will save the text and the answers and it will be ready to be used.
The answers get automatically created by comparing the first textField with the second textField.

> HtmlIfyString(string original, int startCount): This inserts links into the string provided, links make it possible for TextMeshPro to recognize onClick events in text. The index used for the links is the startCount.

### The reason why we made an artificial dictionary was because a regular dictionary isn't serializable

### DcDifficultyStringDictionary
This consists of a string which is the discrepancy word, and an int which is the difficulty of said word.

### Discrepancy
This consist out of a string which is the original word, and a list of DcDifficultyStringDictionary objects. So that every original word has multiple discrepancy versions of it.

### DcList
This consists only of a list of Discrepancy objects. Making it a list of original words with a list of discrepancies.