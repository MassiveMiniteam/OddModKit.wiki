## FAQ

### Can I write C++?
_No the modkit only packages assets, all your code needs to be in blueprint_

### How do I add support for the copy tool?
_You can subclass **UCopyToolUsableSimulationComponent** and then add your values with **AddData** in **OnCopyValues** and handle pasting your data in **OnPasteValues**_