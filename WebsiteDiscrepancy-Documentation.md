# Website discrepancy documentation
Website discrepancy is a minigame that hasn't been fully implemented yet. The idea behind it is to have object on a website, with multiple pages, that seem suspicious. It also has a secondary mode where you make contact with the owner of the website to ask them some questions.

 ***
## All website discrepancy scripts

* Page
* Selectable
* Website
***
## Description of scripts

### Page
This script exist to be used as a Object for a list of Pages. And it has a single boolean to check if it is active and an Id to properly work with the list. This script is added onto any parent object of a page.
### Selectable
This script is added onto any selectable objects on a page then you can turn it into a discrepancy by selecting the object and clicking on the isScam variable.
### Website
This script handles the entire website even the flipping to the next page.  This script has a List of page objects which it can cycle through by pressing the turn page button. This script also handles the switch to conversation mode.