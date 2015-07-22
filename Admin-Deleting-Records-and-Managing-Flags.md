Additional functionalities are available for the administrator to manage the resources of the system.  

Whenever the administrator performs a search query, he is allowed to invoke a special menu by right-clicking a resource in the list of found resources.

![Special Administration Menu](https://github.com/LICEF/comete/blob/master/documentation/screenshots/SearchResultAdminMenu.png)

This menu allows the administrator to delete resources or affect their management flags.  After choosing an operation from this menu, he will be asked whether he wants to apply it on the selected resources or on all the found resources of the previous search query.  As the operation can alter several resources, the administrator must be exra careful before confirming the changes.

### Management Flags

Various flags are provided to associate particular states or attributes to a resource:

| Flag  | Meaning  |
|-------|----------|
| Active/Inactive  | This indicates whether the resource is active or not.  An inactive resource will not be visible to the normal users  |
| Valid Link/Broken Link  |   |
| Forced Diffusion or not  |   |
| Approved/Pending for approval |   |

It's also possible to delete all the flags of the selected resources.  This means that the resource will be active, with a valid link, approved with an unforced diffusion.  Effectively, such a resource will be visible to the normal users.

