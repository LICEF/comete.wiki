### Requirements

Install required products as explain in their documentation.

##### Development environment
* [Git version control system](http://git-scm.com/)
* ​[JDK 1.7](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [​Apache Maven](http://maven.apache.org/)

##### Runtime Environment
* ​[Tomcat 7.0](http://tomcat.apache.org/download-70.cgi)

Set the following Environement Variables (and Java Options) related to the previous installation: 

```
JAVA_HOME
CATALINA_HOME (should be the same value as TOMCAT_HOME)
CATALINA_OPTS with value : -Xmx1024m -XX:PermSize=64m -XX:MaxPermSize=256m -Dfile.encoding=UTF-8 -Dorg.apache.tomcat.util.buf.UDecoder.ALLOW_ENCODED_SLASH=true
```
Don't forget to adjust the PATH variable accordingly. 

### Source Code Download

Clone the following git repository: 
```
git clone https://github.com/LICEF/comete.git
```
A 'comete' folder will be created with all project sources at your current location. This 'comete' directory will be referenced as %COMETE_SRC% from now on.

### Project Building

1. Generate the main config file
  
    Duplicate the file `%COMETE_SRC%/src/main/resources/conf/sample-core.properties` file and rename it `core.properties`. Adjust values with your settings.

    Please note that whitespace characters in directories can cause execution problems. Until this issue is fixed, restrain from using locations with whitespace characters. This also concerns location properties using $user.home that usually translates to `C:\Documents and Settings\username`. Instead of using $user.home, it's important to use a fixed location like `C:\comete`. 

2. Compilation the whole project with the following Maven command: 
```
mvn install
```

### Deployment

At this point, COMETE is ready to be deployed.

1. Drop the generated `%COMETE_SRC%/target/comete.war` file into Tomcat's webapp folder. 

2. FEDORA webapp deployment
   
   COMETE requires Fedora 4 to store some of its resources. 
 * Download the [web archive](https://oss.sonatype.org/service/local/repositories/releases/content/org/fcrepo/fcrepo-webapp/4.0.0-beta-03/fcrepo-webapp-4.0.0-beta-03.war), rename it `fedora.war` and drop again into Tomcat's webapp folder. 
 * Add the following Java option `-Dfcrepo.home=[comete.home]/fedora` where comete.home is the value you provided inside `core.properties`.

### Testing

* Start the Tomcat server. 
* Try the User Interface at : `http://localhost:8080/comete`
 
### Sparql Endpoint
You can also dive into COMETE data with the following Snorql Web access:
`http://206.167.88.43:8080/comete/snorql/`

