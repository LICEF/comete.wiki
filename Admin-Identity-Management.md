This page is mainly used by the administrator to clean up discrepancies among the identities referred by the the metadata records imported into the Comète repository.  

There are two kinds of identities: 

* Persons
* Organizations

For some reasons, identities are sometimes spelled differently from one metadata record to another.  This might happen because the records come from different sources or because the identities have been entered manually.  No matter the reasons, it is always useful to unify the similar identities to a single one when we are confident that they refer to the exact same person or organization.  Hence, when we perform a search on a specific entity, we will find all the associated resources despite the discrepancies of the orginal metadata records.

Two pairs of tools are accessible through this page.  Each pair of tools handles the two kinds of identities.

The first tool is the ```Persons``` tool:

![Administration Identity Management Persons](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminIdentityManagementPersons.png)

It is used to browse the persons in the system.  It is divided in two parts: a list of persons in the left part and the detailed information in the right part, including attributes like Display Name, Firstname, Lastname, Email, Telephone, Fax, etc.  

Above the list of persons, a text field is provided to enter the name of a person to retrieve a particular identity quickly.  There is also the ```All``` button that will retrieve all the persons known to Comète.

This tool is read-only.

The second tool is the ```Similar Persons``` tool:

![Administration Identity Management Similar Persons](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminIdentityManagementSimilarPersons.png)

Again, it is divided in two parts, a list of persons on the left side and their detailed information on the right side.  This time though, the left side has a bottom section with various control buttons:

* ```Start```: To initiate the persons unification task.
* ```Previous```: To jump to the previous group of similar persons.
* ```Next```: To jump to the next group of similar persons.
* ```Take off```: To remove the selected persons from the group of similar persons if the administrator believes that they are different entities.  This is sometimes useful because the heuristics used to determine similar persons are not 100% accurate.  
* ```Merge```: To merge the selected persons into one.

When the unification task is started, the number of similar groups found will be displayed at the top of the list, on the left side.  For each group of similar persons, the administrator can select the persons that he wants to merge together.  For convenience, he can check all the persons in one click if he clicks on the checkbox at the top of the list of persons.  It's possible to navigate through the groups of similar persons using the ```Previous``` and ```Next``` buttons.  

When some persons are merged together as one, the administrator will be shown the following edition dialog:

![Administration Identity Management Persons Merger Dialog](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminIdentityManagementPersonMergerDialog.png)

Then, he can edit the detailed information of the unified person. This is useful to select the right value for each attribute.  For example, if the similar persons have different emails, the administrator will be able to pick the most adequate email among all the similar persons' emails or even provide a new value.  As another example, if the similar persons have different pictures, the administrator will be able to pick the one that is the most recent, or again, provide a new picture.

When similar persons are merged together, the different attribute values are not lost.  They are actually accumulated as alternate values that will still be available for ulterior merges.  Naturally, only the the most appropriate value will be visible through the interface and considered when performing search queries.  The alternate values are otherwise invisible for the normal users.

The other pair of tools looks alike but this time they are used to handle the organizations.

There is the ```Organizations``` tool:

![Administration Identity Management Organizations](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminIdentityManagementOrganizations.png)

And the ```Similar Organizations``` tool:

![Administration Identity Management Similar Organizations](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminIdentityManagementSimilarOrgs.png)

When the administrator merges similar organizations together, the following edition dialog will be shown:

![Administration Identity Management Organizations Merger Dialog](https://github.com/LICEF/comete/blob/master/documentation/screenshots/AdminIdentityManagementOrgMergerDialog.png)

And he can pick the most appropriate value for each attribute.