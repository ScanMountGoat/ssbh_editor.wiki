The Matl Editor edits the data stored in .numatb files like model.numatb. The model.numatb contains materials that assign textures and control other visual parameters of a mesh. Additional .numatb files can also be edited like metamon_model.numatb, but these files can usually be left as is.

## Editing
The numatb file is split into multiple material entries. The left panel selects a material to display its values in the right panel. Delete entries by right clicking the material and clicking "Delete". Add new entries by clicking Material > Add New Material. Reorder entries by dragging and dropping the handles to the new location in the list. 

Each entry is identified by its material label, which can be edited in the right panel. The material labels should match up with entries in the model.numdlb in the [Modl Editor](https://github.com/ScanMountGoat/ssbh_editor/wiki/Modl-Editor). When editing material labels, make sure to save both the numatb and numdlb file. 

The right panel edits the values for the selected material and is broken down into different sections. For a brief description of what each parameter does, see [material parameters](https://github.com/ScanMountGoat/Smush-Material-Research/blob/master/Material%20Parameters.md).

### Advanced Settings
Checking advanced settings allows for manually editing texture paths rather than selecting one of the loaded nutexb files or known default textures.

### Material Presets
SSBH Editor ships with a number of preset materials. These materials can be applied to the current material by clicking Material > Apply Preset. This overrides all the current material's settings except the material label. Presets can be edited using the material preset editor or by editing the `presets.json` file manually in a text editor. Check the application log on startup for any formatting errors when manually editing the JSON file.

### Shader Finder
Open the Shader Finder window by selecting a material in the Matl Editor and clicking Material > Find Shader. By default, the window will show all available precompiled shaders from the game. 

The toggle buttons on the left panel filter the shader list for the desired textures, parameters, attributes, etc. Checking "Yes" will only display shaders that have that value. Checking "No" will only display shaders that do not have that value. Unchecking both toggles will not filter the shaders by that value.

The right panel shows the list of shaders that match the search filters. Hover over the shader complexity color to see the estimated rendering cost relative to other shaders. Hover over a shader label to see what material properties it supports. 

Select a shader and click apply to update the current material with the shader. This works similarly to applying a material preset, so existing values required by the new shader will be preserved. Parameters not required by the shader will be removed. Any missing values will use reasonable defaults.

### Copy Materials by Changing Shaders
The shader label determines what material parameters and mesh attributes are required to render a material. Copy the shader label from the source material to the clipboard and paste it on the shader label of the target material. This will likely result in the current material parameters not matching up with the new shader. Click the buttons that pop up to add any missing parameters and remove parameters that aren't used by the shader. SSBH Editor will try to fill in reasonable defaults that won't drastically change the model's appearance for the new parameters. Added textures will typically need to be assigned after changing the shader.  
![image](https://user-images.githubusercontent.com/23301691/222969651-7836b0fd-548c-49bc-a1ae-1d7b7c1c0e9e.png)

### Shader Errors
Materials and meshes need to match up with the assigned shader's requirements to avoid issues in game. If a required input is missing, the game won't be able to render the mesh. If the shader label in the material doesn't correspond to a supported shader in game, SSBH Editor will render the material with the in game red checkerboard. Copy the shader label from an existing material in game and ensure that the render pass is correct.  
![image](https://user-images.githubusercontent.com/23301691/193370255-d108e124-f719-44e3-8c97-5be44e14ee38.png)

Another common error is if the mesh is missing some vertex attributes required by the shader. Missing vertex attributes result in a yellow checkerboard error in SSBH Editor and in game. This error can be fixed by using a different shader or adding the required attributes to the model.numshb in the [Mesh Editor](https://github.com/ScanMountGoat/ssbh_editor/wiki/Mesh-Editor).  
![image](https://user-images.githubusercontent.com/23301691/193370211-24b8b616-788c-4936-b5fe-518664e248ec.png)

### Custom Vector Parameter Colors
SSBH Editor provides the option to edit all vector parameters as RGBA colors for convenience. Not all vector parameters are actually treated as colors in game like CustomVector47 that functions as PRM texture values. Vector color parameters like CustomVector13 for diffuse color are stored as floating point values in the numatb like (1.0, 1.0, 1.0, 1.0). These float values are read directly by the shaders in game without any gamma correction applied. 

The color picker widget shows the color as either RGB integers or floating point values. The RGB values in the color picker use sRGB gamma like most colors and images on the web. The floating point values in the color picker are linear. If unsure, please refer to the floating point values in the Matl Editor itself as these are the values that will be written to the .numatb file and used in game.