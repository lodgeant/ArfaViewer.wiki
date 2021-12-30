### Add new COMPOSITE part to Base Part Collection and Composite Part Collection
Add new COMPOSITE part in Part Summary screen:

![image](https://user-images.githubusercontent.com/71594095/132364512-6ac66dab-ad1b-4e98-8954-c11d23f721f9.png)

**Note**: The above action will create a new entry in the BasePartCollection.xml for the parent part and relevant entries in the CompositePartCollection.xml for the sub parts. These entries will be updated with the correct model positions when the Static Data Refresh is actioned in the Unity Viewer.

***

### Generate FBX file(s) for part using Blender.
For all the sub parts:
* Import "p_" .DAT file from Azure File Share https://lodgeaccount.file.core.windows.net/lodgeant-fs/static-data/files-dat into Blender:

![image](https://user-images.githubusercontent.com/71594095/132636309-eb39af75-a5d5-43f7-96b7-7673b5279f31.png)

* Export generated FBX file(s) to Azure File Share - https://lodgeaccount.file.core.windows.net/lodgeant-fs/static-data/files-fbx: 

![image](https://user-images.githubusercontent.com/71594095/132366220-4ab527a8-3836-4218-876e-74928cf5b8d7.png)
![image](https://user-images.githubusercontent.com/71594095/132366631-242d5a10-3b2a-4b74-a91b-9f205c76f3d6.png)

* For the parent part, import the "p_" .DAT file from Azure File Share https://lodgeaccount.file.core.windows.net/lodgeant-fs/static-data/files-dat into Blender:

![image](https://user-images.githubusercontent.com/71594095/132639298-2adaab09-9512-4acd-9fda-f6c39de60852.png)

* Export generated FBX file to Azure File Share - https://lodgeaccount.file.core.windows.net/lodgeant-fs/static-data/files.fbx: 

![image](https://user-images.githubusercontent.com/71594095/132369790-0338aa45-d978-4d0f-a7b1-20ebb7d2e911.png)

***

### Sync FBX files between Azure and Unity Viewer
* Click on the "Sync FBX Files button:

![image](https://user-images.githubusercontent.com/71594095/132370149-1a77cae4-3131-48d4-abdd-f00daae07115.png)

***

### Update Base & Composite Part Collection model position and rotation values in Unity Viewer
**Note1**: This action happens automatically when the static data is updated in the Unity Viewer.

**Note2**: There is currently a known issue where the rotations of sub parts are not applied correctly via Unity. Some parts will need rotations manually adjusted in the CompositePartCollection.xml to be correct.
