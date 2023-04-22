* Ensure Publish attributes are populated.

**Publishing Folder**: \\\\lodgeaccount.file.core.windows.net\lodgeant-fs\PUBLISH LOCATION\Generator\
**Installation Folder URL**: https://lodgeaccount.blob.core.windows.net/click-once/Generator/

Note: Make sure that you check the "The application is available online only." checkbox in the "Install Mode and Settings" section.

![image](https://user-images.githubusercontent.com/71594095/233804459-621b34f6-2347-4e73-b9fb-e06c3703e652.png)

* Click on Publish Now in Visual Studio. The Output window should show something like the below:

![image](https://user-images.githubusercontent.com/71594095/131155472-34191c9d-b996-4339-a4de-ade734480ca4.png)

* All files should be generated in the **PUBLISH LOCATION/Generator** directory in the Azure FileShare location:

![image](https://user-images.githubusercontent.com/71594095/131156248-d311e465-dea6-4934-b470-505b7bc2fefa.png)

* In Microsoft Azure Storage Explorer navigate to **Storage Accounts -> lodgeaccount -> Blob Containers -> click-once -> Generator**:

![image](https://user-images.githubusercontent.com/71594095/131156446-bea512e3-fd33-49ea-be2c-53a1147c5dcc.png)

* Upload the **Generator.application** file and **Application Files** folder.
