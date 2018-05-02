![](https://user-images.githubusercontent.com/14048382/30041528-eb17b56a-923e-11e7-9b63-55fb0042ccb3.png)

### Download the code from [source.js](https://github.com/PaulNieuwelaar/filteraddexisting/blob/master/source.js)

The first function shows the generic method for filtering N:N and 1:N add existing lookups. The second function shows an example of how this can be used. The second function (which you should customize to meet your specific requirements) should be used to replace the out-of-the-box function for the Mscrm.AddExistingRecordFromSubGridAssociated (N:N) or Mscrm.AddExistingRecordFromSubGridStandard (1:N) button/command for the "Add Existing {0}" SubGrid command bar. The parameters passed into the function are the same as the existing command, with the addition of the primary entity name to allow more control over when to filter.

![](https://user-images.githubusercontent.com/14048382/39019255-c7df9ed2-447c-11e8-9e26-402ac2296ec0.PNG)

Note: This code is unsupported, and is likely to break in any major releases (as it has in the past). If you're using Dynamics 365 v9.0, you can use the [supported method](https://github.com/PaulNieuwelaar/filteraddexisting/wiki/Dynamics-365-v9.0).