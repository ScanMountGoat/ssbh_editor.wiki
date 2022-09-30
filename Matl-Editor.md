The Matl Editor edits the data stored in .numatb files like model.numatb. The model.numatb contains materials that assign textures and control other visual parameters of a mesh. Additional .numatb files can also be edited like metamon_model.numatb, but these files can usually be left as is.

## Editing
The numatb file is split into multiple material entries. Each entry is identified by its material label, which can be edited by clicking the "Rename" button. The material labels should match up with entries in the model.numdlb in the [Modl Editor](https://github.com/ScanMountGoat/ssbh_editor/wiki/Modl-Editor). The editor is broken down into different sections. For a brief description of what each parameter does, see [material parameters](https://github.com/ScanMountGoat/Smush-Material-Research/blob/master/Material%20Parameters.md).

### Advanced Settings
Checking advanced settings allows for deleting material entries and shows additional material information. The shader section displays additional information about the shader program such as what vertex attributes it expects and whether the shader enables alpha testing. Texture paths can be entered manually rather than selecting one of the loaded nutexb files or known default textures.

### Material Presets
SSBH Editor ships with a number of preset materials. These materials can be applied to the current material by clicking Material > Apply Preset. This overrides all the current material's settings except the material label. Presets can be edited using the material preset editor or by editing the `presets.json` file manually in a text editor. Check the application log on startup for any formatting errors when manually editing the JSON file.

### Copy Materials by Changing Shaders
The shader label determines what parameters and attributes are used to render a mesh. When assigning the shader from one material to another, simply copy the shader label from the source material and paste it on the shader label of the target material. This will likely result in the current material parameters not matching up with the new shader. Click the buttons that pop up to add any missing parameters and remove parameters that aren't used by the shader. SSBH Editor will try to fill in reasonable defaults that won't drastically change the model's appearance for the new parameters. Added textures will typically need to be assigned after changing the shader.  
![image](https://user-images.githubusercontent.com/23301691/193370133-744a07ed-406f-4229-8438-7a84933fea41.png)  

### Shader Errors
Materials and meshes need to match up with the assigned shader's requirements to avoid issues in game. If a required input is missing, the game won't be able to render the mesh. If the shader label in the material doesn't correspond to a supported shader in game, SSBH Editor will render the material with the in game red checkerboard. Copy the shader label from an existing material in game and ensure that the render pass is correct.  
![image](https://user-images.githubusercontent.com/23301691/193370255-d108e124-f719-44e3-8c97-5be44e14ee38.png)

Another common error is if the mesh is missing some vertex attributes required by the shader. Missing vertex attributes result in a yellow checkerboard error in SSBH Editor and in game. This error can be fixed by using a different shader or adding the required attributes to the model.numshb in the [Mesh Editor](https://github.com/ScanMountGoat/ssbh_editor/wiki/Mesh-Editor).  
![image](https://user-images.githubusercontent.com/23301691/193370211-24b8b616-788c-4936-b5fe-518664e248ec.png)
