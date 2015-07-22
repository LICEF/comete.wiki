There are many ways to search for resources in Comète:

* [Simple Search](../wiki/Simple-Search): This is the default and the easiest way to perform a query.
* [Advanced Search](../wiki/Advanced-Search): This type of search is used to perform complex queries involving multiple criterias on specific elements of metadata.
* [Thematic Navigation](../wiki/Thematic-Navigation): This method allows a user to browse resources according to a hierarchical or  linear classification of terms.
* [Collections](../wiki/Collections): Used to issue predetermined advanced queries that are defined by the administrator.

### Implementation

To support all these different search methods, when a metadata record is imported into the system, it is parsed then its metadata are exracted and digested.  During the digestion phase, several operations are performed:

* Indexation: Textual elements of metadata are split in terms and processed in function of their language.  If the text is an English string, stop words like "of", "in", "the", "a", etc. are ignored.  Terms found in the metadata are stored as lemmas in the index in order to support [lemmatisation](https://en.wikipedia.org/wiki/Lemmatisation) and [stemming](https://en.wikipedia.org/wiki/Stemming).  This means that various word inflections will be considered when performing simple searches.
* Validation: If enabled, the metadata record will be validated against specific application profiles.  The result of this validation can be used as a search criteria.
* The link to which the metadata record points might be verified (if enabled) to determine whether it still points to a valid location or if it's a dead link.  The result of this validation can be used as a search criteria.
* If the metadata record refers to some concepts of classifications that are known to the system, these references will be stored and the user will be able to use these as search criterias.
* Dates of import is also stored as it can also be a search criteria.
* All references to identities are also stored individually and are separated as persons or organizations. A user will be able to use identities as search criterias.
* And so on...

### Displaying results

After a search query is performed, regardless of the search method, the result is always shown in the same manner.  It consists of a list of resources, organized by pages.  Above the list, the total of found resources is shown. The details of the each resource is available on the right side when the user clicks on it.

![SimpleSearch](https://github.com/LICEF/comete/blob/master/documentation/screenshots/SearchSimple.png)

If desired, the result set can also be obtained in Atom or RSS format by clicking the corresponding buttons.  This can be useful in the case where a user would like to monitor resources corresponding to a specific search criterias.  The user could then copy the location of the Atom/RSS page to its syndication tool and he would be notified when new resources are available.

Also, two special navigation buttons are provided just before the total of found resources to either go back to the previous query (the left arrow) or go forward to the next query (the right arrow).  Of course, these buttons are enabled only when it makes sense.  For example, if you have made no queries yet, both buttons will be disabled. 

Finally, [additional functionalities](../wiki/Admin-Deleting-Records-and-Managing-Flags) are available for the administrator.