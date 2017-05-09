There are currently 2 working types of Folders, And a W.I.P. Folder, 

Most of the time, we will use the 2 working types, which are:-

** 1) BaseFolder:- ** The folder which is present inside your plugins directory, Which contains all the SubFolders(See below) and the configs. This plugin allows the creation of multiple BaseFolders, and the Folder's name is not bound to the plugin's name. Pretty Self Explanatory :)

For example:
plugins/ConfigAPI, ConfigAPI is the Base Folder
plugins/Test/Bleh, Test is the Base Folder, and Bleh is the Subfolder.

**2) SubFolder: -** The Folders which are present inside of a BaseFolder, and can further contain more SubFolders, or configs.
One BaseFolder can contain multiple SubFolders, so can A SubFolder.

For Example:
plugins/testAPI/lol, testAPI is the BaseFolder, and lol is the SubFolder
plugins/testAPI/test/test1, Both test and test1 are sub Folders, present inside the testAPI BaseFolder 


**3) **(Beta)** PlayerConfigFolder: -** The folder that the API creates to maintain PlayerConfigurations. (You do not need to touch any of the files inside, especially the userlist.yml unless you know what you're doing). All the configurations of a particular player are stored with their UUIDs.
To add something to the Player Configurations, simply find their UUID, and edit the configs. (Or) Use the multitude of the methods provided by the API!