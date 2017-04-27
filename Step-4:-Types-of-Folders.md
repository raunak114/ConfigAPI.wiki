There are currently 2 working types of Folders, And a W.I.P. Folder, 

Most of the time, we will use the 2 working types, which are:-

**1) BaseFolder:- **The folder which is present inside your plugins directory, Which contains all the SubFolders(See below) and the configs. This plugin allows the creation of multiple BaseFolders, and the Folder's name is not bound to the plugin's name. Pretty Self Explanatory :)

For example:
plugins/ConfigAPI, ConfigAPI is the Base Folder
plugins/Test/Bleh, Test is the Base Folder, and Bleh is the Subfolder.

2) SubFolder: - The Folders which are present inside of a BaseFolder, and can further contain more SubFolders, or configs.
One BaseFolder can contain multiple SubFolders, so can A SubFolder.

For Example:
plugins/testAPI/lol, testAPI is the BaseFolder, and lol is the SubFolder
plugins/testapi/test/test1, Both test and test1 are sub Folders, present inside the testAPI BaseFolder 