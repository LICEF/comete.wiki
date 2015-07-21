This page explains how to use the Thematic Navigation Search:

![Thematic Navigation Search](https://github.com/LICEF/comete/blob/master/documentation/screenshots/SearchThematicNavigation.png)

Two methods of navigation are proposed:

* Hierarchical Browsing
* Direct Access

For users that are not familiar with a classification, the first method might be more useful.  For users that already know the name of the interested concept, it is faster to use the second approach.

### Hierarchical Browsing

The classification must first be selected in the top-left combobox.  After that, the child category can be selected by clicking the right arrow next to the first element of the [breadcrumb](https://en.wikipedia.org/wiki/Breadcrumb_%28navigation%29) graphical control element below the previously mentioned combobox.  As soon as a child category is chosen, the result set will update itself and list all the resources that are related to the child category.  Repeating this process with other child category allows a user to browse through the whole tree of categories and concepts.

By default, resources that belong to all subcategories of the chosen category will also be taken into account in the result set.  To view only the resources that belong strictly to the chosen category, the checkbox ```Include subcategories``` must be unchecked.

### Direct Access

The name of the interested concept must be entered in the top-right text field, just after the "OR" literal.  As soon as enough characters have been entered, a list of possible values will be shown.  The user can pick the value that he is looking for.  The [breadcrumb](https://en.wikipedia.org/wiki/Breadcrumb_%28navigation%29) graphical control element and the result set will update themselves automatically in function of the selectede vocabulary concept.

### Additional options

The ```Include equivalent categories from``` checkbox is useful only when the system uses multiple classifications that have equivalence relationships defined among themselves.  When this is the case, other classifications will be available in the list beside the checkbox and the user will be allowed to pick one.  The result set will update itself automatically and add all resources that are tagged with equivalent categories and their subcategories (if the ```Include subcategories```  checkbox is checked).  

Finally, there is a ```Show category IDs``` checkbox that can be checked so that the category identifiers are displayed in the breadcrumb graphical control.  For classifications that use meaningful identifiers, this can sometimes be easier to read.  This is not always the case though especially for classifications using uuids for category identifiers.  In such case, it's better to leave this checkbox unchecked. 





