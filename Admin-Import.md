This page allows an administrator to upload into Comète one or more metadata records into the COMETE repository.

![Administration Import](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminImport.png)

You must provide either a metadata record file or a ZIP archive containing metadata records.  The metadata records must be valid LOM XML records and must have the Metametadata identifier (field 3.1) properly initialized.  Otherwise, they will be ignored.

Some actions can be configured to be executed when a metadata record is processed.

If you are not sure of the quality of the metadata records, you can opt to ```Mark resources as "Pending for approval"```.  This way, the uploaded resources will be marked with a special flag and will NOT be immediately publicly available.  The administrator will have the opportunity afterward to review the resources and evaluate them.  Depending on the quality of a resource, he can either unset the flag and make the resource available and visible to all the users or delete the resource.

If you want the system to verify whether the metadata record points to a dead link or not, you can check the ```Mark resources that have broken links```.  The marked resources will NOT be immediately publicly available. An administrator can review ulteriorly the marked metadata records and bring corrections, if needed, and reupload a fixed version of the metadata records.

You can also check the ```Mark resources as "Invalid" when they are not compliant with this profile:``` and select a specific application profile to prevent the system from exposing undesired metadata records.  Again, the administrator can review ulteriorly the marked metadata records and intervene. 

