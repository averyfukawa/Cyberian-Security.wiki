# Functionality
This editor is a node based editor. Each node is a different case. Through this system you can link them together and they form a storyline. 


## nodes

![single node](https://64.media.tumblr.com/b50d0b43dcffddb4c260fbb10c9b5c54/70acccc61627ebc4-3d/s540x810/4d94aad47de4204f592280f6ea6bdcf41237ed30.png)  
single node in the editor

### adding nodes
Adding nodes is simple. Just right click on an empty space and you will get a context menu. Once you hover over add cases you'll get a dropdown menu of available cases that you can add.
Available cases are ones that have not been added to the editor as a node.

Example: Case 1 has been added as a note and thus won't be shown in the dropdown menu while case 2 which hasn't been added yet is available to be added as a node.

### removing nodes  
Removing nodes can be done by selecting a node with the left mouse button. Once it has been selected it will be highlighted. Once highlighted simply right click on the node and you will get the option to remove the node.  

Once a node has been deleted it will be removed from the editor. All adjacent storyline links will be removed and the node's setting will be adjusted accordingly. 


## storyline links
Storyline links are lines that connect the nodes. Connected nodes are part of a story line. 

![linked nodes through storyline links](https://64.media.tumblr.com/eed6b9acb2b09d2d685ad8121c293e49/f125dfe7bdbe4646-5e/s540x810/e01147a5d1a115f2cfd86b330335066245e0382d.png)  
connected cases through storyline links

### adding storyline links
To add a storyline simply click on an outpoint ( The port on the right side of the node) of a node  and simply drag and click on the inpoint ( the port on the left side) of another note. When clicked it will draw a line between the two nodes. This indicates that a storyline has been created.

### Removing storyline links
To remove a storyline simply click on the white checkbox in the middle of a storyline link.  
Story line links will also be removed when a node gets deleted

### Story start
Storyline start is an indication that the node is the start of a storyline. This function can be activated by right clicking on a selected node and checking story start.  
Once checked it will be marked as a start of a storyline.  
Being marked as a story start removes the abiltiy to connect storyline links to the inpoint of that node. This removes the ability to loop a storyline. 
**Never loop a storyline the system is not designed to work with that. Looping a storyline will cause it to never appear in the game and thus creating a situation in which the player is never able to finish the game**


## fool proof implementations  
In order to prevent errors that can happen while working inside the editor. The following has been added:  
- Unable to connect multiple nodes to one. This means only one node can be connected to another one at a time.

