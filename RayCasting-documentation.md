# RayCasting documentation
The rayCasting scripts are there to allow the player to interact with the environment.
 ***
## All RayCasting scripts
* HoverOverObject (Every interactable object needs to have this)
* MiddleOfCamera
* RayCasting 

### RotatingObjects
* InspectingButtons
* RotatableObject
* RotationsSave
***
## Description of scripts

### HoverOverObject
This script is attached to every interactable object. In the unity editor you can set the maxDistance at where it is interactable, so it is adjustable for different objects. This script also activates a TMP field to show a message when you hover over it. It is also used to activate object moving events when the user clicks on the object. By selecting in the unity editor what you want the object to be, there exists a function that moves the camera towards the object, a function to bring the object towards the player and object to revet both of those.
### MiddleOfCamera
This script is used to put what object it is on in the middle of the main camera. This is used for a way point for the putting object in front of the screen. 
### RayCasting
Pretty standard RayCasting script that allows you to easily see the distance, and is global.
### InspectingButtons
Used for the rotating of objects. This pretty much is only for the onClick event for the buttons.
### RotatableObject
This script is an add on for the HoverOverObject script. During editor time you can press: "enter editor mode", then you can start rotating the object around to the rotation you want it to be. Then you press save current rotation and it will save it into a list of all the rotations for this object. now you can just deselect the object and it will revert back to it's original rotation. Now once you are inspecting this object inspection buttons will show up once you press them the object will loop through the list of rotations.
### RotationsSave
The list in RotatableObject exist out of this. It will save the X and Y rotations. Currently not implemented is the voice line when you inspect a specific rotations but the variable exists already.