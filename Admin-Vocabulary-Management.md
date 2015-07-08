This page allows the administrator to manage vocabularies of the Comète system.

![Administration Vocabulary Management](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminVocabularyManagement.png)

It is divided in two parts.  The left side contains a list of the known vocabularies.  At the bottom of the list can be found control buttons that can be used to ```Add```, ```Modify```, or ```Delete``` vocabularies.  The left side displays the detailed information of the selected vocabulary, including the following attributes:

* ID: User-friendly string identifying the vocabulary. It must not contain whitespace or special characters.
* URI: Another relatively less user-friendly identifier of the vocabulary.  This identifier is often used in the 9.2.1-Source element of the LOM record.
* Source Location: Where can be found the vocabulary data: either locally or externally.  See the Modify Vocabulary dialog below for additional information on this attribute.
* Concept URI prefix: The first part of the URI used to represent a concept to which a resource is associated to.   See the Modify Vocabulary dialog below for additional information on this attribute.  
* Concept URI suffix: The last part of the URI used to represent a concept to which a resource is associated to.    See the Modify Vocabulary dialog below for additional information on this attribute.  
* Linking predicate: RDF predicate used in the triples defining the relationship between the resource and its associated vocabulary concept.  By default, the predicate is http://purl.org/dc/terms/subject.  It might be useful to specify a different predicate to express a greater semantic value to the RDF triple. 
* Navigable: Indicates whether the vocabulary can be used by the [Thematic Navigation](../wiki/Thematic-Navigation) search.
* Aliases: List of alternative values for the 9.2.1-Source LOM element that are used to recognize the vocabulary when digesting the imported metadata records.

Most of these attributes are read-only.  

The Navigable checkbox though is editable.  When the checkbox is checked, it will allow the users to browse the resources of the Comète system through the hierarchy of terms defined by the vocabulary using the [Thematic Navigation](../wiki/Thematic-Navigation) search.  When the checkbox is not checked, this type of navigation will not be possible.

The list of Aliases can also be modified using the ```Add``` or ```Delete``` buttons.  An alias is useful when importing metadata records that do not use the official URI in the 9.2.1-Source LOM element.  For example, if the metadata records in provenance of an external repository rather use a string like "Dewey" instead of the ```http://dewey.info/scheme/ddc/``` URI, the administrator should add a "Dewey" alias in order for the system to associate the values of the 9.2.2-Taxon LOM element to the proper DeweyInfo vocabulary.  Otherwise, the system will not be able to recognize the classification metadata and will not be able to take advantage of it.

When the administrator either add a new vocabulary or modify an existing one, he is shown this edition dialog:

![Administration Vocabulary Modification Dialog](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminVocabularyManagementModifDialog.png)

Here is a description of the various attributes of a vocabulary definition:

* ID: User-friendly string identifying the vocabulary. It must not contain whitespace or special characters.  This identifier is used for the name of the directory containing the vocabulary data.  Its location is ```${comete.home}/conf/vocabularies/${ID}```. 
* External voc. (URL): Location of the vocabulary data file on Internet.  The system will import the data and store them locally in Comète (see ID attribute above).
* OR local voc. (file): Location of the vocabulary data file on the local file system.  Only the filename is displayed as the original location is not kept.  Instead, the system will import the data and store them locally in Comète (see ID attribute above). 
* Concept URI prefix: The first part of the URI used to represent a concept to which a resource is associated to.
* Concept URI suffix: The last part of the URI used to represent a concept to which a resource is associated to.
* Linking predicate: RDF predicate used in the triples defining the relationship between the resource and its associated vocabulary concept.  By default, the predicate is http://purl.org/dc/terms/subject.  It might be useful to specify a different predicate to express a greater semantic value to the RDF triple. 

Additional explanations might be helpful to understand how the Concept URI prefix and suffix and linking predicate are used.  Basically, when metadata records are imported into Comète, the classification elements are processed like this:

1. The system tries to recognize the vocabulary looking at its source element.  If the source corresponds to a vocabulary URI or one of its aliases, we have a match.  Otherwise, the classification data is ignored.
1. The concept identifier is retrieved: it's the last taxon ID of the taxon path.
1. A RDF triple corresponding to the association of the resource to the vocabulary concept is built and stored in the system.
 * The source of the triple is the URI of the resource.  
 * The predicate of the triple is the Linking predicate. 
 * The object of the triple is an URI composed of the concatenation of the Concept URI prefix + the concept identifier + the Concept URI suffix (if defined).

### Updating vocabularies

When a new version of a vocabulary is available, the administrator should update it in Comète as well.  Here are the steps to proceed:

1. Select the vocabulary to update.
2. Click the ```Modify``` button.
3. For a locally stored vocabulary, click the ```...``` button and pick the file of the new version of the vocabulary.  For an external vocabulary, update the location if it has changed.  Most likely that it is the same though so there is nothing to do in this case.
4. Click the ```OK``` button.

That's it.  The vocabulary will be updated either with the data of the new file for a local vocabulary or with the latest online version for an external vocabulary.
