A Linked Data portal is available and can be installed on top of a Comète repository. The Linked Data portal is implemented by an instance of a [Pubby](http://wifo5-03.informatik.uni-mannheim.de/pubby/) web application.  To generate this webapp:

    cd ext/pubby
    ant clean war

Copy the resulting ROOT.war file into your Tomcat's webapps folder.

The Linked Data portal will be accessible from [http://localhost:8080/page](http://localhost:8080/page).
