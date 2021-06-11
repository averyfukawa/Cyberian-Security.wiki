## Setting up
The concept artist created drawings of certain sides of objects if the shape is hard to decipher from just one piece of concept art.
These views can be imported in the 3D art software (for example Blender) to enable modeling right in front of it and allow for greater accuracy. This is very helpful with things like rounded edges.
## Geometry
This style of modeling uses a lot of beveling (ctrl + B and then the mouse wheel for more edges) and 

## UVing
## Textures
## Optimization
It is good practice to optimize the assets as much as possible to enable the game to run at the highest FPS without displaying unnecessary geometry.

Merge Vertices where the face is flat because them being there doesn't change the shape at all (example below). When merging vertices n-gons might occur, this can be solved using the knife tool (K, in Blender) and that will preserve good edge flow and will prevent weird shading, distortion, problems when extruding, etc. 
Also, It is wise to delete faces at the bottom (and back of the model if it is resting against a wall) because they won't be seen anyway and would just be drawn for no reason.
