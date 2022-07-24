The Mesh Editor edits the data stored in .numshb files like model.numshb. The model.numshb contains the model's vertices and faces as well as vertex skin weights and some rendering settings.

## Editing
The mesh editor edits additional metadata attached to mesh objects. Editing the vertex geometry should be done in a modeling application like Blender. Click the "Bone Influences" button to view the number of vertices assigned to each bone for a mesh.

### Advanced Settings
Enabling advanced settings allows for deleting meshes and editing rendering related data such as sort bias and depth settings. Changing the sort bias to a positive or negative value can sometimes resolve sorting issues with transparent meshes. Disabling depth testing or depth writes is only needed for some models with multiple layers like Game & Watch or the fairy bottle item. The sub index differentiates mesh objects with the same name and should only be edited if multiple meshes with the same name share a sub index.