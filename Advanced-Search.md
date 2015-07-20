This page describes the Advanced Search. It allows a user to issue a multiple criterias query.

![Search Advanced Import](https://github.com/LICEF/comete/blob/master/documentation/screenshots/SearchAdvanced.png)

Here is the list of criterias that can be used:

* Whose title contains ```<String>```
* Whose description contains ```<String>```
* Having keyword ```<String>```
* Where the addition date
 * is from the ```<Date>```
 * is until the ```<Date>```
 * is the ```<Date>```
* From contributor ```<Person>```
* Not from contributor ```<Person>```
* From organization ```<Organization>```
* Not from organization ```<Organization>```
* Related to the category ```<Vocabulary Concept>```
* Not related to the category  ```<Vocabulary Concept>```

Also, for administrators, additional criterias are available:

* From the harvested repository ```<Repository>```
* Not from the harvested repository ```<Repository>```
* Having flag ```<Flag>```
* Not having flag ```<Flag>```

Depending on the search criteria, the user can specify a value of appropriate type either typing a string in a text field or invoking a specialized Chooser Dialog.

For example, to pick a contributor, the Chooser Dialog looks like this:

![Dialog Contribute Selector](https://github.com/LICEF/comete/blob/master/documentation/screenshots/DialogContributeSelector.png)

To retrieve a particular individual, we can start to type its name in the text field at the top and the list of found contributors will adjust itself to show only the matching contributors.  Once the list is small enough, we can select the desired contributor.

To pick a classification concept, the Chooser Dialog looks like this:

![Dialog Classif Selector](https://github.com/LICEF/comete/blob/master/documentation/screenshots/DialogClassifSelector.png)

Then, we can select the desired concept by browsing through the concept tree.

To make complex queries, it is also possible to specify more than on search criteria.  To add a search criteria, click the ```Add condition``` hyperlink and choose the appropriate logical operator ```OR``` or ```AND```.  To delete a search criteria, click the Trash icon at the beginning of the condition.

