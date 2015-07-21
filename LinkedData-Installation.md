A Linked Data portal is available and can be installed on top of a Comète repository. The Linked Data portal is implemented by an instance of a [Pubby](http://wifo5-03.informatik.uni-mannheim.de/pubby/) web application.  To generate this webapp:

    cd ext/pubby
    ant clean war

Copy the resulting ROOT.war file into your Tomcat's webapps folder and start Tomcat if needed.  

The Linked Data portal will be accessible from [http://localhost:8080/page](http://localhost:8080/page).

If it doesn't work, it might help to delete the `$TOMCAT_HOME/webapps/ROOT.war` file and restart Tomcat.

Based on content negotiation mechanism, Pubby serves different formats depending on clients requesting URIs on it :
* RDF format for standalone applications
* HTML description page for browsers

**The case of Internet Explorer**

However Pubby doesn't return HTML, as expected, with Internet Explorer. See ["Special Default Behavior for Internet Explorer"](http://www.w3.org/TR/swbp-vocab-pub/#negotiation) part for more explanations.

If you want to support Internet Explorer, configure Tomcat with that procedure:

1) Edit the `$TOMCAT_HOME/conf/server.xml` file and add the line: 

`<Valve className="org.apache.catalina.valves.rewrite.RewriteValve"/>`

under the `<Host name="localhost"...>` XML tag.
  
2) Create a file named `rewrite.config` inside the `$TOMCAT_HOME/conf/Catalina/localhost` folder.

3) Edit it and paste the following content:
```
RewriteCond %{HTTP_USER_AGENT} ^Mozilla/.*
RewriteRule  /resource/(.+) /page/resource/$1 [R]
```
4) Restart Tomcat
