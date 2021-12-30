# Create Unofficial LDraw .dat files
* Create new Unofficial MiniFig parts for Legs & Torso in **static-data\ldraw\unofficial minifig\parts** directory using function in Generator. 

![image](https://user-images.githubusercontent.com/71594095/134207737-c2e4f63a-5558-4fe2-89e5-0e07b9eb02a4.png)

![image](https://user-images.githubusercontent.com/71594095/134207838-1760e766-5b7e-442d-8228-3e5349d1bdc5.png)

* Update new Legs & Torso .dat files with correct LDrawColourID's for MiniFig.

# Create MiniFig Set in Generator
* Set MiniFig placeholder in relevant Set.

* Load PHA000 Set into Generator. Update Set, SubSet & Model details, delete all Parts in Step 1 then save as new MiniFig ref (e.g. PLN106).

* Add new Unofficial MiniFig Parts to Step 1 of Model - adding new Base & Composite parts as per usual process.

* Upload element images for Legs & Torso from Rebrickable - Torso (973c03h01) and Legs (970c00).

# Create MiniFig SubModel in Unity Viewer
* Refresh new Part positions via Unity Viewer Refresh Static Data function. _**Note**: Arm & Hand rotations don't work correctly and will need to be manually updated in the static-data/CompositePartCollection.xml with the values below:_
![image](https://user-images.githubusercontent.com/71594095/134190763-976937a0-b9cf-4937-ac93-05d865864bcd.png)


* In the Model Builder, build and save SubModel of new MiniFig (e.g. PLN106.S2)

![image](https://user-images.githubusercontent.com/71594095/134192599-22cf7c8e-6302-47d9-81b2-bbb7dd5292c6.png)

# Import MiniFig SubModel part positions in Generator.

* Import MiniFig SubModel part positions to the new Set in Generator then save the Set.

![image](https://user-images.githubusercontent.com/71594095/134199165-16654b65-e23f-4c88-bd78-14d712c147c2.png)
