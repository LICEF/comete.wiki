Additional functionalities are available for the administrator to manage the resources of the system.  

Whenever the administrator performs a search query, he is allowed to invoke a special menu by right-clicking a resource in the list of found resources.

![Special Administration Menu](https://github.com/LICEF/comete/blob/master/documentation/screenshots/SearchResultAdminMenu.png)

This menu allows the administrator to delete resources or affect their management flags.  After choosing an operation from this menu, he will be asked whether he wants to apply it on the selected resources or on all the found resources of the previous search query.  As the operation can alter several resources, the administrator must be exra careful before confirming the changes.  Note also that operation will be applied asynchronously to prevent blocking the system.  Because of that, depending on the number of affected resources, it might take a few minutes to complete the operation.

### Management Flags

Various flags are provided to associate particular states or attributes to a resource:

| Flag  | Name | Meaning  |
|-------|------|----------|
| <img src="https://github.com/LICEF/comete/blob/master/src/main/webapp/images/flag-invalid.png" width="64" height="64"/> | Invalid | Indicates that the resource is invalid in regard to a specified application profile. |
| <img src="https://github.com/LICEF/comete/blob/master/src/main/webapp/images/flag-brokenLink.png" width="64" height="64"/> | Broken Link | Indicates that the resource's location is a dead link. |
| <img src="https://github.com/LICEF/comete/blob/master/src/main/webapp/images/flag-pending.png" width="64" height="64"/> | Pending for approval  | Indicates that the resource requires the intervention of a moderator (i.e. administrator) before its diffusion. |
| <img src="https://github.com/LICEF/comete/blob/master/src/main/webapp/images/flag-inactive.png" width="64" height="64"/> | Inactive | Indicates that a resource is inactive and should not be considered. |
| <img src="https://github.com/LICEF/comete/blob/master/src/main/webapp/images/flag-forcedDiffusion.png" width="64" height="64"/> | Forced Diffusion | Indicates that the resource will be visible to normal users regardless of the presence of other flags.  |

When a resource has at least one flag, it is not visible to normal users, unless it has the Forced Diffusion flag.  In that case, the Forced Diffusion flag overrides all the other flags and the resource becomes visible to normal users.

These flags are used to control the dissemination of the resources, and also serve as a communication and coordination tool between the actors in charge of assuring the quality of the repository content.  

It's also possible to delete all the flags of the selected resources.  This resources will be be marked as active, with a valid link, approved with an unforced diffusion.  Effectively, such resources are visible to normal users.

