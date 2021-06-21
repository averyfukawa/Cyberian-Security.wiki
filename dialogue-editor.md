# note  
This editor is copied and build upon from https://github.com/Seneral/Node_Editor_Framework/tree/Examples/Dialogue-System

# Functionality
The dialog editor is a node based editor used to create and edit dialogs that can be used in the game.


# nodes
A node has the following attributes:
- Icon image
- Character name
- Dialog text
- Choice 
- Audio 

## dialog start node
The dialog start node is a node that indicates the start of a dialog.  
This has to be the first node in a conversation.

## Dialog node  
A simple dialog node. This one can be connected to other nodes to make a sequence of nodes.  

## Dialog with options node  
This dialog node has multiple paths a conversation can go. By inputting different answer you can connect different nodes to that answer and thus create multiple reactions.

## multi path node
This dialog node is a rng generator to decide which route a conversation will go.  

## connecting nodes
To connect a node simply click on the in or output point of a node and drag it to the node you which it to connect to.


## removing nodes
You can remove a node simply by richt clicking it. Then select delete and the node will be deleted.

## duplicating nodes  
Nodes can be duplicated by right clicking on them and selected the duplicate option. This will create a copy of the node right next to it.

# Managing saves
The dialogs are saved at Assets/prefabs/conversations

# loading dialogues
In the top left in the editor you can load a saved dialog file.

# groups
By right clicking on the grid you can add a group. This group is a field. You can manually change the size of it. In this field you can drag nodes into and they will become a part of this group.
This tool is easy to use for setting up mulitple storylines in a single file.


