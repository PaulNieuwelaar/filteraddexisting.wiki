### Download the code from [source_v9.js](https://github.com/PaulNieuwelaar/filteraddexisting/blob/master/source_v9.js)

The first function is an example of how to use this. In this example it's filtering the contact lookup on a custom N:N between account and contact, which only shows contacts associated to the account via the parent customer. The bottom two functions are generic functions that perform the lookup/associate logic, so they don't need to change.

**NOTE:** This currently does not work properly in the Unified Interface, due to the Lookup filtering not being applied.

## How to use it:
First add the code into a JavaScript web resource. The first function will need to be tweaked based on your filtering requirements. In my example, the selectedEntityTypeName, selectedControl, and firstPrimaryItemId are CRM parameters passed in from the ribbon context. We're checking the relationship matches what we're expecting, then we create the lookup options by specifying the entityTypes, and customFilters (as well as other options defined [here](http://butenko.pro/2017/11/22/microsoft-dynamics-365-v9-0-lookupobjects-closer-look)). 

The primaryEntity and relatedEntity parameters will depend on which side you created the N:N from. Typically the primary will be the one which comes first in the relationship schema name, but if it doesn't work just switch them around (blame Web API for this).

If we needed to filter N:N's for other entities, we'd just need to copy this first function and modify it as needed for our other requirements. If we need to filter multiple N:N's or 1:N's for the same entity, just add an "else if" on the relationship name check to perform your specific logic.

Once you've got the JavaScript sorted, you need to customize the ribbon button (using the ribbon workbench). If you're filtering a N:N, you need to customize the command for the N:N button (called AddExistingAssoc) on the SubGrid ribbon for your related entity. If you're filtering a 1:N, you need to customize the command for the AddExistingStandard button. 

The code in this blog works the same for both 1:N and N:N, so you can use the same functions for both, and just check the relationship name so you know which is which. Also make sure to use the relationship schema name from the 1:N relationship, not the lookup name.

![](https://user-images.githubusercontent.com/14048382/39501205-a5199020-4e0d-11e8-81be-ac964cec9cd1.png)

Change the command to use your custom function and library, and then tweak the parameters to pass in the required CRM values. In my case I just needed to add the FirstPrimaryItemId. Also remember to update all the Mscrm display rules/enable rules to "Un-customised = True".

![](https://user-images.githubusercontent.com/14048382/39501204-a4c152c0-4e0d-11e8-956d-575bae801331.png)

Publish, and that's it. The rest should just work. I also added a custom notification indicator to show the associate progress, since Web API does the associates asynchronously, if there's a lot of records being associated it can take a while to complete, so the notification makes the user experience a bit nicer.

![](https://user-images.githubusercontent.com/14048382/39501206-a54d752a-4e0d-11e8-959c-bdf0feff6ea6.png)

Note that there are a few "undocumented" functions being used in this code, including gridControl.refresh(), selectedControl.getRelationship().name, some of the options added to Xrm.Utility.lookupObjects, and defaulting to the out-of-the-box function: XrmCore.Commands.AddFromSubGrid.addExistingFromSubGridAssociated. These can be removed if needed, as they don't directly affect the core functionality.