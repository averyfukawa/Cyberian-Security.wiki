# Artist Naming Conventions

## Directory Structure

### Art specific

_All art assets will go inside the top-level `\Assets` folder with the following structure:_

`Assets\ExampleAssets` this is the example asset folder that came with the LWRP build, don't touch this except for reference

`Assets\Materials` this is where non mesh specific materials and shaders will go.

`Assets\Sprites` for all sprites

`Assets\Models` this is where all meshes and their respective materials will go using subfolders for every individual asset or asset group. Every subfolder also contains the materials and animations specific to the asset


### Non Art Specific

`\Scenes` is for all scene files

`\Scripts` contains all script files

`\Settings` is for project or scene specific settings like rendering pipelines or quality setting assets

## Filetypes

### Prefixes
_These go at the start of every file._

`mesh_` for skeletal and static meshes

`tex_` for all textures, sprites and images

`mat_` for all materials

`anim_` for all animations

`animctrl_` for all animation controllers

`snd_` for all sound and audio files

`shdr_` for all (custom) shaders

`prefab_` for all prefab assets

### Texture Suffixes

_These are the suffixes used to identify each type of texture map and go at the end of every texture's name. These are the standard suffixes in Substance Painter's Unity 5 preset already_

`_AlbedoTransparency` Is the main color map that also includes the texture's alpha channel

`_MetallicSmoothness` The metalness and smoothness map for the material

`_Normal` The (OpenGL) normal map

### General Naming Conventions

We don't have any fixed naming conventions for your asset but generally I tend to use the following structure:

**`[prefix_]`** `[descriptor]` `[sub-Descriptor_]` `[variation_]` `[number]` **`[_suffix]`**

Not every asset has a sub descriptor or a variation or even a count so this is just a rough guideline, use your own but just make sure that it's short, descriptive and consistent.
Some file names following above's guideline could be:

`mesh_warehouseWindow_glass01`

`mesh_` is the prefix, `warehouse` is the descriptor `Window` is the sub-descriptor, `_glass` is the variant or third descriptor and `01`is the count. In this case there was a mesh called `mesh_warehouse` which needed custom window meshes. Those were created and called `mesh_warehouseWindow`, the glass was put into a separate mesh so I could turn off its cast shadows in-engine so the glass of the windows in the warehouse was called `mesh_warehouseWindow_glass`