SSBH Editor runs validation checks on each model folder any time a file is edited within the application. These checks ensure the data in the different model files within a folder agree with each other. For example, the model.numdlb file should only contain mesh names that exist in the model.numshb to ensure materials are properly assigned. Validation errors will appear as yellow warning icons or red error icons next to a file in the files list. Hover over the icon to see a list of errors. This page describes the potential validation errors in more detail and outlines the tools and techniques required to fix them.

## Adj Errors (model.adjb)
**"Missing entry for mesh {mesh_name} with the RENORMAL material {material_label}."**  
Meshes without adjb entries using a renormal material will have broken normals in game and appear faceted. Open the Adj Editor by clicking the model.adjb and click the button to add the missing entries. Alternatively, remove the "RENORMAL_" prefix from the material in the Matl Editor.

## Anim Errors (.nuanmb)

## Hlpb Errors (model.nuhlpb)

## Matl Errors (model.numatb)
**"Mesh {mesh_name} is missing attributes {attributes} required by assigned material {material_label}."**  
The shader label for a material determines what mesh vertex attributes are required to render properly in game. Missing any required attributes will result in a yellow checkerboard error. Assign a different shader to the material or add the missing attributes in the Mesh Editor by clicking the model.numshb and opening the attributes editor for the meshes with missing attribute warnings. SSBH Editor will provide a button prompt for adding the missing attributes with reasonable default values.

**"Texture {nutexb} for material {material_label} has format {format}, but {param} expects/does not expect an sRGB format."**  
See the Nutexb Errors for details.

**"Texture {nutexb} for material {material_label} has dimensions {actual}, but {param} requires {expected}."**  
Assigning a cube map to a 2D texture like Texture0 or a 2D texture to a cube map like Texture7 will not work. Fix the texture assignment for the effected material in the Matl Editor.

**"Texture {nutexb} assigned to {param} for material {material_label} is missing."**  
A texture file assigned to a material cannot be found in the folder or is not a valid default texture name. Make sure the texture name is spelled correctly in the Matl Editor. Include the nutexb files in the model folder when using SSBH Editor for best results.

**"Mesh {mesh_name} has the RENORMAL material {material_label} but no corresponding entry in the model.adjb."**  
See the Adj Errors for details.

## Mesh Errors (model.numshb)
**"Material {material_label} is a RENORMAL material, but the model.adjb file is missing."**  
A model.adjb file is required for RENORMAL materials to render properly. This can be fixed by removing the "RENORMAL_" prefix from the material label in the Matl Editor. Including a model.adjb file can reduce shading artifacts for models with extreme deformations but isn't beneficial for most models. 

## Modl Errors (model.numdlb)

## Nutexb Errors
**"Texture {nutexb} has format {format}, but {param} expects/does not expect an sRGB format.**  
Certain textures like PRM and NOR maps should use linear formats like BC7Unorm to render properly in game. Textures storing color data like col maps should use sRGB formats like BC7Srgb. Resave the nutexb with the correct format in Switch Toolbox or a nutexb conversion tool. This error can also be caused by assigning the wrong texture like assigning a normal map to Texture0.


## Skel Errors (model.nusktb)