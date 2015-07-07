This page allows the administrator to manage vocabularies of the Comète system.

![Administration Vocabulary Management](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminVocabularyManagement.png)

It is divided in two parts.  The left side contains a list of the known vocabularies.  At the bottom of the list can be found control buttons that can be used to ```Add```, ```Modify```, or ```Delete``` vocabularies.  The left side displays the detailed information of the selected vocabulary, including the following attributes:

* ID: User-friendly string identifying the vocabulary. It must not contain whitespace or special characters.
* URI: Another relatively less user-friendly identifier of the vocabulary.  This identifier is often used in the 9.2.1-Source element of the LOM record.
* Source Location: Where can be found the vocabulary data.  2 possibilities: either locally in the ```${comete.home}/conf/vocabularies/${ID}``` folder or externally by following the URL.
* Concept URI prefix:
* Concept URI suffix: 
* Linking predicate: RDF predicate used in the triples defining the relationship between the resource and its associated vocabulary concept.  By default, the predicate is http://purl.org/dc/terms/subject.  It might be useful to specify a different predicate to express a greater semantic value to the RDF triple. 
* Navigable: Indicates whether the vocabulary can be used by the [Thematic Navigation](../wiki/Thematic-Navigation) search.
* Aliases: List of alternative values for the 9.2.1-Source LOM element that are used to recognize the vocabulary when digesting the imported metadata records.

Most of these attributes are read-only.  

The Navigable checkbox though is editable.  When the checkbox is checked, it will allow the users to browse the resources of the Comète system through the hierarchy of terms defined by the vocabulary using the [Thematic Navigation](../wiki/Thematic-Navigation) search.  When the checkbox is not checked, this type of navigation will not be possible.

The list of Aliases can also be modified using the ```Add``` or ```Delete``` buttons.  An alias is useful when importing metadata records that do not use the official URI in the 9.2.1-Source LOM element.  For example, if the metadata records in provenance of an external repository rather use a string like "Dewey" instead of the ```http://dewey.info/scheme/ddc/``` URI, the administrator should add a "Dewey" alias in order for the system to associate the values of the 9.2.2-Taxon LOM element to the proper DeweyInfo vocabulary.  Otherwise, the system will not be able to recognize the classification metadata and will not be able to take advantage of it.

When the administrator either add a new vocabulary or modify an existing one, he is shown this edition dialog:

![Administration Vocabulary Modification Dialog](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminVocabularyManagementModifDialog.png)

