![image](https://user-images.githubusercontent.com/71594095/132717893-cfd10dab-4ec9-46d8-b84a-cba0a4e34f95.png)

***

### 1. Add new BASIC part to Base Part Collection
Add new BASIC part in Part Summary screen:

![image](https://user-images.githubusercontent.com/71594095/132760958-d8beec7a-63d0-46c8-a9c6-814bb247e965.png)

**Note**: The above action will create a new entry in the BasePartCollection.xml. This entry will be updated with the correct model positions when the Static Data Refresh is actioned in the Unity Viewer.

***

### 2. Generate FBX file for part using Blender.
* **2a**. Import "p_####" .DAT file from **files-dat** location in Azure File Share (https://lodgeaccount.file.core.windows.net/lodgeant-fs/static-data/files-dat) into Blender. Ensure all Import Options are selected correctly:

![image](https://user-images.githubusercontent.com/71594095/233805251-346dbd7f-ee24-4a4d-923c-cd5d34ea5fb9.png)

* **2b**. Export generated FBX file to files-fbx location in Azure File Share (https://lodgeaccount.file.core.windows.net/lodgeant-fs/static-data/files-fbx). Ensure all Export Options are selected correctly: 

![image](https://user-images.githubusercontent.com/71594095/233843587-c776fd9b-c558-469e-9fba-0ea4d594814f.png)

***

### 4a. Sync FBX files between Azure FileShare and Unity Viewer using "Sync FBX Files function"
* **4a1**. Click on the "Sync FBX Files button:
![image](https://user-images.githubusercontent.com/71594095/233843758-123a16ee-afa5-45ef-9f7d-16e93ef98852.png)

* **4a2**. Ensure that sync has completed successfully:

![image](https://user-images.githubusercontent.com/71594095/233843842-9c18e4d2-0f22-413d-98bb-65288ed3d585.png)
![image](https://user-images.githubusercontent.com/71594095/233843891-b49cd6ec-5921-4969-a1d8-97c2c20ddf19.png)

***




### 4b. Move all "p_" files to archive folder on Azure FileShare.




### 4. Update Base Part Collection model position and rotation values in Unity Viewer
**Note**: This action happens automatically when the static data is updated in the Unity Viewer.