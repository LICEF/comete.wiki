From this page, the administrator can launch a task that will scan all the resources of the system and look for those that have an invalid location (i.e., where the URL is pointing to a resource that [cannot be found anymore](https://en.wikipedia.org/wiki/HTTP_404)).

![Administration Broken Links Management](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminBrokenLinksManagement.png)

If the ```Set "Broken Link" resource flag``` box is checked, the resources that have dead links will be marked as such and will NOT be immediately publicly available to normal users. An administrator can review ulteriorly the marked resources and bring corrections, if needed, and reupload a fixed version of the metadata records associated to the resources.

The task of looking for the broken links is started asynchronously and can take quite a long time to complete depending on the number of resources contained in the system.  If the administrator wish to be notified when the process is completed, he can do so via the [Maintenance](../wiki/Admin-Maintenance) page.