Implementing new Discrepancy Cases involves XX steps:
- duplicating the BasicEmailTab prefab
- setting the text for headline, body and sender
- adding a TextCreator component to any part that is meant to contain discrepancies, and plugging in their assignments
- adding and creating any additional pages using the BasicEmailTab prefab and the WebLinkText script (and using links with the corresponding ID in the text)
- adding necessary descrepancy texts using the TextCreator (using '|' to separate individual selectable parts)
- adding discrepant text (essentially any difference in the segments is ok)
- clicking the save button to generate the answers
- duplicating the EmailListing prefab
- setting the case difficulty, and case name using the EmailListing component
- assign the prefab of the first email of the case to the TabInfo>TabObjectsByState[0]
- ensure the proper naming of all the prefabs (these are string literals !):
"Listing [caseID]"
"Website [caseID].[subPageID]"