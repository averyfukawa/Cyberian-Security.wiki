# Scene Shaders:
shdr_NewToon Shader, shdr_NewToon_Shader_Transparent: Does XYZ

shdr_PBRToon, shdr_PBRToon_Trans: Does XYZ

shdr_subgraph_toonShader: Does XYZ

shdr_PBRwithHeight, shdr_PBRwithHeight_Trans & shdr_subgraph_HeightMap: Does XYZ

shdr_rainyWindow & Rainy Window Helpers: Does XYZ

shdr_TeaTime: Does XYZ

# Fish tank shaders
## shdr_BUBBLES & Bubbles Helpers: 
Best used on a plane. Makes use of the world position to project the cubemap colors along the edges of the bubble texture.

**Parameters:**
* Bubble shape Texture: Standard Albedo Texture
* Reflection Cubemap: Cubemap with 5 colours to make a distinct difference among the edges & view direction
* Cubemap Quality: How the cubemap colours blend into each other, the higher the more it blends

**Helpers:**

Contains the bubbles texture being used for the particle effect and the Cubemap

## shdr_fishiesWater & Fishies Water Helpers:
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

## shdr_fishWiggles:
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

## shdr_wavySeaweed:
Makes the seaweed sway to and fro in the water. Uses world position and gradient noise to move the UVs of the object. The bottom of the texture is then clamped so the base doesn't get affected by the wind properties and the object remains in place.

* Albedo: Standard albedo texture
* Normal: Standard normal texture
* Smoothness Map: Smoothness texture
* Smoothness: Standard vector1 smoothness slider
* Wind Speed: How fast the speed of the wind is
* Wind Density: How much of the UV the wind affects and how "strong" its affect is on the movement
* Wind Strength: Strength of the wind density applied