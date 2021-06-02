To implement a new Discrepancy Email Case, follow these steps:
- create a named folder in the Prefabs>Websites>DiscrepancyCases directory (this is optional but helpful for organization)
- create the initial email as well as the websites and attached emails that are required to solve the case, using the Prefabs>Websites>BasicEmailTabVariant and Prefabs>Websites>Tab as baselines for this process.
- once a website is finished, save it as a prefab(variant) with the naming convention "Website [caseIndex].[branchIndex][branchIndex][branchIndex...]". In this context the caseIndex refers to the team internal index, the player will never see this value (for them cases are numbered by appearance), the branch indices then are the order these websites can be reached through play. For example the initial email of a case is always [caseIndex].1 while its attachments are [caseIndex].11, [caseIndex].12, [caseIndex].13 etc in order of appearance, and the links from those attachments are correspondingly [caseIndex].121 etc.

**Note: these names have code usage, so be correct in your naming, you can consult the existing cases for further clarification.**
- ensure all of the websites are actually reachable through the usage of the WebLinkText scripts. The link in the text and the index in the LinkedTabsByLinkID array have to correspond correctly.


**Bjarne, pls explain here how you mark discrepancies now that it supports multiple languages**

- lastly create a variant of the Prefabs>Websites>EmailListing prefab, fill in the case name and difficulty, and assign the first website of the case as the first element of the TabObjectsByState array. Name it "Listing [caseIndex]", and add it to the mission selection

**Julien, pls explain here how to add things to that nowadays**