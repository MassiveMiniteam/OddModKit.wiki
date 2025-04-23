## FAQ

### Can I write C++?
_No the modkit only packages assets, all your code needs to be in blueprint_

### How do I add support for the copy tool?
_You can subclass **UCopyToolUsableSimulationComponent** and then add your values with **AddData** in **OnCopyValues** and handle pasting your data in **OnPasteValues**_

### My mod does not properly upoad to the steam workshop?
_When you use an "Icon" like the RecipeSwitcher sample, make sure the icon is < 1MB_