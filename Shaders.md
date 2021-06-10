# Scene Shaders
## shdr_Toon_Unlit, shdr_Toon_Unlit_Trans, shdr_PBRToon, shdr_PBRToon_Trans & Toon Shader Helpers
The shader influences the albedo/colour channel primarily, it begins at the shadow - a world space normal vector and the current light's direction gets multiplied in a dot product, which then gets remapped to 0 to 0.99. This data then gets combined with a shading gradient texture - preferably with shades from black to white - to give more customization to the way the shadows dissipate. 

A fresnel is applied for backlighting, so when you look on the darkest side of an object with this shader you get a rimlight outline. Lastly, there's the gloss - this is kind of like a shine spot usually from the direction you're looking at it. All of these effects get the similar dot product & remapping treatment.

**shdr_Toon_Unlist, shdr_Toon_Unlit_Trans:** Only makes use of the subgraph parameters, transparent one has the added standard transparency vector1 slider.

**shdr_PBRToon, shdr_PBRToon_Trans:**

The main difference for shdr_PBRToon_Trans is that it contains a standard vector1 transparency slider and the render type is transparent.

**Parameters:**

* Albedo Map: Albedo map texture node
* Colour: Standard RGB colour node
* Normal Map: Standard normal map texture node
* Normal Strength: Standard normal strength vector1 slider
* Tiling: UV tiling vector1
* Offset: UV offset vector1
* Metallic: Standard metallic vector1 slider
* Smoothness: Standard smoothness vector1 slider
* Transparency (Used by shdr_PBRToon_Trans): Standard transparency vector1 slider

## shdr_subgraph_toonShader

Where all the magic for the Toon shaders we use for our scene's models happens. It gets further aided by the [AwesomeToonHelper](https://github.com/averyfukawa/Cyberian-Security/wiki/Shaders/) script to dynamically take in light information.

The parameters are all reused by the shaders to properly adjust it.

* Shading Gradient: Gradient texture the shadow will use to diffuse the light across the surface. 
* Fresnel Size: Fresnel effect applied to the edges when looking directly at the shaded areas, standard vector1 slider to determine its size
* Fresnel Angle: Angle of coverage the fresnel has
* Fresnel Intensity: HDR colour node, intensity slider adjusts the intensity of the fresnel
* Gloss Size: Gloss shine size on the objects
* Gloss Intensity: HDR Colour node, intensity slider adjusts the intensity of the gloss shine
* Light 1-6 Colour: Adjust the colour of the lights that hit the object
* Light 1-6 Direction: Vector3 direction node that adjusts the direction of the light which will affect the shading angle, done automatically by the AwesomeToonHelper script.
  * Without the Awesome ToonHelper script you can adjust the directions manually


## shdr_PBRwithHeight, shdr_PBRwithHeight_Trans & shdr_subgraph_HeightMap

Height maps are no longer supported by Unity's newer versions due to MASK maps, so the subgraph supplements the base 2 shaders which are standard PBR shaders with the basic parameters added. The individual shaders don't do anything special besides being PBR shaders with the subgraph added to them.

The height map subgraph takes the view direction to modify the albedo displacement and simulate the height map. Based on the standard unity height map code and some time [scouring through forums](https://forum.unity.com/threads/surface-shader-height-map.461272/) for approaches to it

**Parameters shdr_subgraph_Heightmap:**

* Height Map: Heightmap greyscale texture
* Scale: Standard vector1 slider to modify the tiling
* Height: Standard vector1 slider to adjust how much the heightmap covers itself
* UV: The UV of the albedo

## shdr_rainyWindow & Rainy Window Helpers

Takes a render texture of particle effects that simulate rain streaks and splashes over a flat surface.

**Parameters:**

* Colour: Standard RGB colour node that determines the window colour
* Rain render texture: Render texture that contains the visuals of the rain particle effect (See: [Managers -> Rain Effect](https://github.com/averyfukawa/Cyberian-Security/wiki/Scene-Documentation))
* Normal Strength: Strength of water droplets & streaks
* Metallic: Standard vector1 metallic slider
* Smoothness: Standard vector1 smoothness slider
* Tiling: UV Tiling for the rain particles
* Offset: UV offset for the rain particles
* Transparency: Standard vector1 transparency slider

## shdr_TeaTime

A twirl with Gradient Noise or Voronoi noise added to it to create the illusion of a warm beverage with creamer added. The boolean allows between Voronoi (true) or Gradient (false) option for how the twirl gets displayed. 

**Parameters:**

* Texture: Standard albedo texture
* Colour: RGBA HDR colour node that affects the liquid colour
* Normal Strength: How pronounced the creamer is - primarily used so the smoothness affects it more
* Smoothness: Standard vector1 smoothness slider
* Tiling: UV tiling vector1
* Offset: UV offset vector1
* Cream Colour: RGBA colour node that affects the colour of the swirl
* Tea Creaminess: How visible the creamer is: The higher the number the less visible it is
* Twirl Speed: How fast the twirl goes
* Twirl Scale: How many loops the twirl does
* Twirl Strength: How much the noise affects the twirl

**Keywords:**

* Gradient or Voronoi: Boolean that determines whether the Twirl gets affected by Voronoi or gradient noise

# Fish tank shaders
## shdr_BUBBLES & Bubbles Helpers
Best used on a plane. Makes use of the world position to project the cubemap colors along the edges of the bubble texture.

**Parameters:**

* Bubble shape Texture: Standard Albedo Texture
* Reflection Cubemap: Cubemap with 5 colours to make a distinct difference among the edges & view direction
* Cubemap Quality: How the cubemap colours blend into each other, the higher the more it blends

**Helpers:**

Contains the bubbles texture being used for the particle effect and the Cubemap

## shdr_fishiesWater & Fishies Water Helpers
This shader simulates the wave of waters with the usage of gradient noises and rendered noise normals for the water waves. The normal maps scroll in opposite directions to simulate different kinds of water flows.

Likewise, if you were to look from above the water to objects or surfaces beneath it, the scene depth texture is used to darken areas of the water as per the colour parameter.
Best used on a plane with a lot of vertex data.

**Parameters:**

* Deep Water Colour: RGBA node for the colour of the water for deeper areas
* Shallow Water Colour: RGBA node for the colour of the water for shallow areas
* Primary Normal Map: Normal map for the scrolling water
* Secondary Normal Map: Normal map for the scrolling water
* Normal Strength: vector1 to determine how defined the aforementioned normals should be from the water and how it affects reflections
* Tiling: Tiling of the normals for how big/small the water should appear
* Offset Primary Normal: Offset first normal map, as long as both offsets are one positive value/one negative value they will scroll against each other
* Offset Secondary Normal: Offset first normal map, as long as both offsets are one positive value/one negative value they will scroll against each other
* Smoothness: vector1 smoothness to determine the "wet" look of the water
* Depth: How soon should the deep water colour begin
* Depth Strength: How big of a radius should Deep Water Colour have and its priority over the shallow water colour
* Displacement: How strong should the vertex displacement be

**Helpers:**

Contains the Projector for URP package, Caustics video animation, caustics render texture, and projector material. Furthermore contains the primary and secondary normal maps.

## shdr_fishWiggles
[Credit for the idea from the original cginc shader](https://gist.github.com/josephbk117/26b39677ccee67e40c9b4f129f45c27f)

The shader moves the fish vertices along all 3 axes to simulate fish swimming. 
The Y axis only needs to move up and down, the X axis needs to move the fish left and right but also across the Z axis. So the Z axis feeds its results to the X axis so the body of the fish can shake. 

Head Limit parameter determines whether the tail should wiggle more or less. Head Limit can also be attached to a script to further enhance it so the head limit value changes over a sine of time.

**Parameters:**

* Albedo: Standard Albedo texture input of the fish
* Colour: RGB node to adjust the colour further if needed
* Normal Map: Standard normal texture input
* Normal Strength: Standard normal strength vector1 slider
* Smoothness: vector1 slider for the smoothness
* Speed x: How fast the fish wiggles along the x axis
* Frequency x: How often the fish moves along the x axis
* Amplitude x: How wide the wiggle is along the x axis
* Speed y: How fast the fish moves up and down the y axis
* Frequency y: How often the fish moves up and down the y axis
* Amplitude y: How wide the fish movement up and down the y axis
* Speed z: How fast the head or tail wiggles across the z axis
* Frequency z: How frequent the head or tail wiggles across the z axis
* Amplitude z: How wide the head or tail moves across the z axis
* Head Limit: Higher value allows for the head to move, lower allows for the tail to move. Adjust to your model's desires or script it so it moves back and forth

## shdr_wavySeaweed
Makes the seaweed sway to and fro in the water. Uses world position and gradient noise to move the UVs of the object. The bottom of the texture is then clamped so the base doesn't get affected by the wind properties and the object remains in place.

**Parameters:**

* Albedo: Standard albedo texture
* Normal: Standard normal texture
* Smoothness Map: Smoothness texture
* Smoothness: Standard vector1 smoothness slider
* Wind Speed: How fast the speed of the wind is
* Wind Density: How much of the UV the wind affects and how "strong" its affect is on the movement
* Wind Strength: Strength of the wind density applied