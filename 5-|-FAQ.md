## FAQ

### Can I write C++?
_No the modkit only packages assets, all your code needs to be in blueprint_

### How do I add support for the copy tool?
_You can subclass **UCopyToolUsableSimulationComponent** and then add your values with **AddData** in **OnCopyValues** and handle pasting your data in **OnPasteValues**_

### My mod does not properly upoad to the steam workshop?
_When you use an "Icon" like the RecipeSwitcher sample, make sure the icon is < 1MB_

### After the game updated, my mod crashes
_Make sure you have version controlled your mod! The next step is a bit dangerous._<br>
_Unzip the pdb.zip in Loc/Binaries (so that the .pdb is in the same folder as the .exe) to see the offending asset on crash._<br>
_Right click the asset in Unreal and select **Fixup Dummy References**_

### I want to mod a new language into the game
_[Localization](https://github.com/MassiveMiniteam/OddModKit/wiki/Localization)_

### Do I have to upload my mod to the Workshop to test it?
_No, you can test locally. Uploading is invisible until you make it public, and you can delete it easily._
