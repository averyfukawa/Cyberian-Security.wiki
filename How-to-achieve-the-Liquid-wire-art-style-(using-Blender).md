## Setting up
The concept artist created drawings of certain sides of objects if the shape is hard to decipher from just one piece of concept art.
These views can be imported in the 3D art software (for example Blender) to enable modeling right in front of it and allow for greater accuracy. This is very helpful with things like rounded edges.
## Geometry
Of course, it depends on what needs to be modeled but in general many of the assets in our project have beveling (ctrl + B and then the mouse wheel for more edges), take a look at optimization below to stay within the polycount but still have juicy round edges. 
People have different approaches to 3D modeling, for this project I liked to keep things separate until the end and worked on one part at a time. For example, if a desk has drawers then I use a separate cube, shape it, duplicate it (our desk had 1 drawer and a door below it), and adjust the shaped cube accordingly. In the end, merge what needs to stay together. This gives more control over the topology than extruding everything, prevent mishaps like non-manifold geometry and lets you easily delete the back faces

## UVing and Textures for the gradient workflow
First: Go to the UV editor and choose your texture atlas as the UV image using the folder icon ![](https://gyazo.com/4d7a79ad46cf96ba4ec29171e715b388). It should be visible underneath the UV shells now, add the same texture to the material that is applied to the 3D model, this should allow you to view the texture in the material preview. Then, very important, always unfold. If that is skipped there might be some distortion that could have been fixed easily. Decide in which direction you want the gradient to go and select the faces in edit mode, orient them correctly and scale them on the x-axis and y-axis so it turns into a stripe. Then you can adjust the length of the shell on the Y-axis so it displays the desired gradient look. Turn off the overlays (the icon with two overlapping spheres) in edit move to see the true color. 






![](https://im6.ezgif.com/tmp/ezgif-6-22d7ea6b89e1.gif)





This method makes texture changes very easy because the UV shells can be moved around and you can just change the texture stripe in photoshop if suddenly the color doesn't fit the scene anymore. 


![](https://im6.ezgif.com/tmp/ezgif-6-1228271f1f02.gif)




The texture atlas is a collection of 5 pixels thick and 250 pixels long stripes with a gradient of 3 colors fading into each other. 



![](https://i.imgur.com/iPmv820.png)




Due to this workflow, the UVs are distorted and wouldn’t create correct shadows but Unity has the option to create lightmap UVs which fixes that problem.

## Optimization
It is good practice to optimize the assets as much as possible to enable the game to run at the highest FPS without displaying unnecessary geometry.

Merge Vertices where the face is flat because them being there doesn't change the shape at all. 





![](https://im6.ezgif.com/tmp/ezgif-6-d59c114c5438.gif)





When merging vertices n-gons might occur, this can be solved using the knife tool (K, in Blender) and that will preserve good edge flow and will prevent weird shading, distortion, problems when extruding, etc. 
Also, It is wise to delete faces at the bottom (and back of the model if it is resting against a wall) because they won't be seen anyway and would just be drawn for no reason.
Before you export your asset use ctrl+A to apply the scale and other transforms.

## Workflow for assets that are not using the gradient atlas
example: Aquarium

seaweed: sculpted using the concept art as shape reference, baked down on a plane

rocks: Originally HP baked onto LP rocks, which didn't look good, in the end: Sculpted HP baked onto plane and arranged in an X

plane at the bottom: Material created in substance designer applied directly to the plane to see the proportions, exported the textures and applied in engine

corals: Teammate used curves in blender to model it and then baked the info onto a plane