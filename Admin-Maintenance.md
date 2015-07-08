This page allows the administrator to perform various maintenance tasks and set general settings.

It is divided in three sections:

* Reinitialization
* Backup
* Notifications

![Administration Maintenance](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminMaintenance.png)

In the Reinitialization section, the ```Reset Metamodel``` button launches an asynchronous task that will redigest all the metadata records contained in Comète.  This might be required in some rare situations.

For example, if the configuration settings of the Record Validation page have changed, the metamodel must be reinitialized so that the existing metadata records are updated accordingly.

Another example would be when a new version of the Comète code is deployed.  Most likely that the code related to the metamodel has changed and that a reinitialization would be useful to take into account the latest changes and functionalities.

It's also possible to reinitialize the metamodel for a specific record by specifying its metadata record URI and clicking the ```Reset Learning Object``` button.  This function is mostly used by the developers.

The Backup section contains only one ```Start Backup``` button.  As its name implies, it launches an asynchronous task that will copy and archive all the data of the system into the folder specified by the ```${comete.backup.home}``` property of the [main config file](../wiki/core.properties).  This can take several minutes depending on the amount of data to backup.

Of course, in case of needs, the administrator may wish to use the latest backup file to [restore the data of the system](../wiki/Restaure-Data-From-Backup).

The Notifications section contains a text field where the administrator can enter his email address and boxes that can be checked if he wishes to be notified for some events.