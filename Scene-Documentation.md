This project uses a single scene for all gameplay purposes including the main menu.
Other scenes serve as testing grounds or a relics of previous itterations, kept to serve as copy paste reference in some rare cases.
The scene that is used is called "Better Home".

Objects within this scene are grouped to make for easier selection and to allow people who only irregularly use the scene to not get overwhelmed by changes that are irrelevant to their task.
These groups are:
Lights and PostProcessing (which holds light probes and light sources, as well as post processing elements)
Player (which is just the player object, separated for easy access)
SceneObjects (which is all of the visual scene elements in 3D)
Managers (which is for the script only components, as well as the various canvases and cameras)
Tutorial (which is only for the tutorial elements)

Lights and PostProcessing:
**[Avery please fill this out]**
- Directional light **[explain what this is lighting and how it is supposed to be used]**
- Room point light **[explain what this is lighting and how it is supposed to be used]**
- Lamp Spotlight (a lightsource belonging to the actual diegetic lamp object)
- Probes **[explain what this isdoing and how it is supposed to be used]**
- Post Processing **[explain what this is doing and how it is supposed to be used]**
- Object specific light (some objects in our scene were not getting enough lighting from the other sources, so we added layer masked light sources just for them)


Player:
- Player (the root player object holds a simple character controller, as well as the movement script, used to control the players movement ability, as well as the player data script, which holds some basic information and is used in the loading of the game)
- MainCamera (this is the games main camera. it gets moved for certain occasions, and holds a few scripts coneccted to its functionality)
- OriginalCameraPos (this is essentially an empty transform, the camera component on it is for debugging reasons only, which is used to allow the main camera to return to its original position for example when moving away from the computer)
- ItemTargetPos (this is a transform that follows the center of the camera POV, it is used for the item inspection where it is used as a reference point for their target position)

SceneObjects:
- most of the objects here are purely visual or only inspectable
- the printer found at Printer and Cabinets > Printer (this object is responsible for both the visual display of moving printed pages out of the model, and the actual construction of those pages. For more detail see the scrip of the same name)
- the menu cabinet (this object is used for the start menu. for more detail on that see the script called FolderMenu)
- the Monitor found at Desk > monitor (this is used for the main game interactions, it holds the position of the camera for when in play mode, as well as the locations for the sticky notes from the help folder to appear at. For more detail on the functionality of it see the script called VirtualScreenSpaceCanvaser and the object called VirtualScreenCanvas which is a child of the Managers)
- the Typewriter (this object is used for the saving of the game. For more details on the functionality of this see the script called SaveManager)
- the WallClock (this purely cosmetic object matches the players local system time with the hands of the clock)
- the HelpFolder (this object is used for the additional help guidance in the game, for information about its functionality see the script section called HelpFolder)

Managers:
- OverlayUICanvas (this canvas holds the various elements that get displayed in the game as pure overlay UI. some exceptions are made for interactible objects that bring their own UI.)
- TranslationEditor (this holds the script for the translation system)
- ToonShaderRefresher (this is a mostly by now unnecessary script holder which was used to update all objects with the toon shader in the scene to get a new instance assigned. this can save a lot of manual labour when implementing multiple models before their textures are in)
- VirtualScreenCanvas (this is what holds all of the UI which appears on the monitor in game view, it is subdivided into a VirtualRoot, a TrueRoot and OverlayTextures. For more information on its functionality see the script called VirtualScreenCanvaser)
- VCCamera (this is the camera that generates the render texture which fakes the computer screen while not interacting with it)
- Audio **[Avery fill this in pls]**
- Rain Effect **[Avery fill this in pls]**
- MissionSystem (this object holds the mission system scripts and is used to allow the various missions within the game to appear)
- Filing Cabinet (this is the object position at which new case folders are instantiated)