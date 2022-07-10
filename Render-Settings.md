The Render Settings menu controls various aspects of the application's viewport rendering.

## Debug Shading
The debug shading section controls what textures or attributes are displayed in the viewport. The Debug Modes are split into multiple sections. Modes in the shading section are calculated during rendering like albedo color or bitangents. The other sections render values from textures or vertex attributes without any modifications. Note that missing textures default to white, and missing vertex attributes default to black in the viewport. Some debug modes have additional settings such as isolating a specific set of color channels.

## Render Passes
The render passes section controls which contributions are rendered such as diffuse or specular. This is helpful for figuring out what gives a model its color. If a model has excessive bloom, uncheck "Enable Bloom" to verify that bloom is actually contributing to the brightness. With "Enable Bloom" checked, uncheck one render pass at a time until the bloom reduces to an acceptable level. This is usually caused by the diffuse or specular passes.

This section gives a non-exhaustive list of what textures and parameters contribute to each render pass.
- Enable Diffuse - stage lighting and textures like Texture0 (Col) or Texture10 (Diffuse)
- Enable Specular - specular highlights, stage cube map and textures like the Prm alpha and Nor alpha
- Enable Emission - emission textures and associated material parameters
- Enable Rim Lighting
- Enable Bloom

## Lighting

## Materials
The "Enable Vertex Color" option controls whether color set attributes are applied like colorSet1 or colorSet5. Unchecking color channels for the Nor and Prm maps will replace the texture color channels with a default value. This essentially disables that channel and can be helpful for figuring out which textures are causing unwanted shading artifacts.

## Skeleton
Checking "Draw Bones" will show the bones and joints for each of the nusktb files in the viewport. Bones will move based on animations currently playing. Most bones will render in a gray color. Purple bones are bones that have helper bone constraints applied from the nuhlpb file. Checking "Draw Bone Names" will render the name next to each bone.