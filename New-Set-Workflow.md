### 1. ArfaViewer - Set Details Screen
* **1a** - Create set entry in Set Details screen.
* **1b** - Update set entry with Instruction Refs and Upload Instructions from Web.
* **1c** - Upload set entry Theme and Subtheme image(s) from Brickopedia.

![image](https://user-images.githubusercontent.com/71594095/234105429-51e9afe7-8a90-437d-ac8e-7d2c9dadf8ab.png)

***
All the following are repeatable...
### 2. ArfaViewer - Instruction Viewer Screen
* **2a** - Add all relevant Steps, Parts and SubModels.
* **2b** - Check for new Parts added as COMPOSITE instead of BASIC.

### 3. Blender
* **3** - Generate all Part FBX models and export to Azure FileShare (see [here](https://github.com/lodgeant/ArfaViewer/wiki/Generate-FBX-file-for-part-using-Blender)).

### 4. ArfaViewer - Static Data 
* **4a** - Sync FBX files between Azure FileShare and Unity Viewer part diretory using "Sync FBX Files function" (see [here](https://github.com/lodgeant/ArfaViewer/wiki/Syncing-FBX-files-between-Azure-FileShare-and-Unity-Viewer)).
* **4b** - Move all "p_" files to archive folder on Azure FileShare (see [here](https://github.com/lodgeant/ArfaViewer/wiki/Syncing-FBX-files-between-Azure-FileShare-and-Unity-Viewer)). (Could this be automated?)

***

### 5. Unity Viewer - Manage new Parts
* **5a** - Open Unity Viewer in Editor and re-generate AssetBundle for all FBX models (part-fbx) using the "Create part.fbx Asset Bundle" function on the main camera in the Unity Editor.

![image](https://user-images.githubusercontent.com/71594095/233851672-b606d26b-4967-4203-9429-a0931437a4af.png)

* **5b** - Upload “Z:\static-data\asset-bundles\part-fbx” file to “asset-bundles” BLOB location using the "Upload part.fbx to BLOB" function on the main camera in the Unity Editor.

![image](https://user-images.githubusercontent.com/71594095/233852643-171c153c-7f86-44de-834d-405bc99e6ad6.png)

![image](https://user-images.githubusercontent.com/71594095/233851897-d88b26bc-86c0-4937-88a9-cacd38f9fc9e.png)

![image](https://user-images.githubusercontent.com/71594095/233852549-181c0547-ed22-468e-8015-60ca54032a92.png)

* **5c** - Update the base positions of Parts using new FBX models using the "Update BasePart Offsets" function on the main camera in the Unity Editor.

![image](https://user-images.githubusercontent.com/71594095/233852736-f5319a34-0b35-4eb5-b1a9-579550fa7360.png)

* **5d** - Check if any FBX models need an "i" update.

***

### 6. Unity Viewer - Create Set Models
* **6a** - Use Unity Viewer to create Model and SubModels.



### 7. ArfaViewer - Sync part positions 
* *7a** - Sync all the Part position and rotation for the Model and SubModels.

![image](https://user-images.githubusercontent.com/71594095/233853432-92903d3e-1b2d-4652-b7f3-749617e6d04b.png)































































