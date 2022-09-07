Some FBX part models when imported into Unity don't show all vertices (example below):

![image](https://user-images.githubusercontent.com/71594095/132473967-a8853e36-8077-4620-8361-2c6969e3a6d8.png)

The following should be done in order to rectify this:

* Generate (i) FBX files for part using Blender.
* Change the mode from Object Mode to Edit Mode or press TAB
* Calculate the Normals to face **inside** by pressing CTRL + SHIFT + N:
* Export generated FBX file with "i" appended to filename to Azure File Share - https://lodgeaccount.file.core.windows.net/lodgeant-fs/static-data/files-fbx:
* Sync FBX files between Azure and Unity Viewer
* Update the Read/Write flag on all updated FBX models in the Unity Viewer


***


### Generate (i) FBX files for part using Blender.
* Import "p_" .DAT file from Azure File Share https://lodgeaccount.file.core.windows.net/lodgeant-fs/static-data/files-dat into Blender:

![image](https://user-images.githubusercontent.com/71594095/132645188-fe68c415-6907-43dd-b4c6-1b35a45dd8a3.png)

* Change the mode from Object Mode to Edit Mode or press TAB:

![image](https://user-images.githubusercontent.com/71594095/132474222-ca2e625f-f34c-4142-8700-126a953876d6.png)

* Calculate the Normals to face **inside** by pressing CTRL + SHIFT + N:

![image](https://user-images.githubusercontent.com/71594095/132486842-99867066-2586-423e-a46f-fdc1d7f47413.png)

* Export generated FBX file with "i" appended to filename to Azure File Share - https://lodgeaccount.file.core.windows.net/lodgeant-fs/static-data/files-fbx: 

![image](https://user-images.githubusercontent.com/71594095/132487043-c49a3305-b8c3-42e8-a4eb-551982f91745.png)

***

### Sync FBX files between Azure and Unity Viewer
Click on the "Sync FBX Files button:

![image](https://user-images.githubusercontent.com/71594095/132357228-74d3200c-7c43-48d3-9646-df2290975d58.png)

***

### Update the Read/Write flag on all updated FBX models in the Unity Viewer
* Navigate to the FBX files in the Assets > Resources > Lego Part Models directory and set the Read/Write flag to "true" in the Inspector:

![image](https://user-images.githubusercontent.com/71594095/132490816-5835d66b-1462-4441-910e-f112f919b1da.png)

