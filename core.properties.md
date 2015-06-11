This is the main configuration file of COMETE.  It contains the following parameters:

### project.name
This should be the name of your repository (or organization).  This value will be displayed at the top of the Linked Data pages.

### project.homepage
This should be the URL of your COMETE instance (or your organization).  When someone click on the project name, it will be redirected to the specified location.  See ```project.name``` above.

### comete.home
This is the folder where all the COMETE's data will be stored.  

For example, on Linux, an appropriate value would be ```/var/lib/comete```.  

Make sure that the user under which Tomcat is running can access this location properly:

```
sudo mkdir /var/lib/comete
sudo chown tomcat8.tomcat8 /var/lib/comete
sudo chmod 775 /var/lib/comete
```

### comete.repositoryName
### comete.uri.prefix
### comete.url
### comete.hostUrl
### comete.admin.email

This is the email address of the COMETE's administrator.  It is shown in the following locations:

* Identification page of the COMETE's OAI-PMH endpoint.
* RSS and Atom syndication feeds output.

### comete.version

This is the version number of COMETE.  This value should not be changed.

### comete.backup.home

This is the folder where the backups of COMETE's data will be written via the backup administration tool.

For example, on Linux, an appropriate value would be ```/var/lib/comete-backups```.  

Make sure that the user under which Tomcat is running can access this location properly:

```
sudo mkdir /var/lib/comete-backups
sudo chown tomcat8.tomcat8 /var/lib/comete-backups
sudo chmod 775 /var/lib/comete-backups
```

### sparql.endpoint

This is the URL of the SPARQL endpoint of COMETE.  This value should not be changed.

### smtp.host

This is the hostname of IP address of your SMTP server.  This is used whenever COMETE needs to notify a user by email.  For now, it's used only by then Broken Link Manager.