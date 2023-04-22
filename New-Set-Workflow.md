### 1. Instruction Viewer
* 1a - Add all relevant Steps, Parts and SubModels.
* 1b - Check for new Parts added as COMPOSITE instead of BASIC.

### Blender
* 2 - Generate all Part FBX models and export to Azure FileShare.

### Static Data
* 3a - Sync FileShare FBX with Unity FBX using Sync FBX Files function.
* 3b - Move all "p_" files to archive folder. (Could this be automated?)

### Unity Viewer
* 4a - Open Unity Viewer in Editor and re-generate AssetBundle for all FBX models (part-fbx) using Create part.fbx Asset Bundle function.
* 4b - Upload “static-data/asset-bundles/part-fbx” file to “asset-bundles” BLOB location using Upload part.fbx to BLOB function.
* 4c - Update the base positions of Parts using new FBX models using Update BasePart Offsets function on Main Camera.
* 5 - Check if any FBX models need an "i" update.
* 6 - Use Unity Viewer to create Model and SubModels.
* 7 - Sync all the Part position and rotation for the Model and SubModels.
























































































