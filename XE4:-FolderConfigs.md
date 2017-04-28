FolderConfigs are basically abstract configs, but they contain another parameter for you to fill up! They allow the creation of SubFolders!

So, the basic syntax of this is:
`private FolderConfig a = new FolderConfig(this, "abc.yml", "daABcfolder", "MainFolderFTW");`
`//here MainFolderFTW is the Folder which will be created inside the plugins folder, with "daABcfolder" as the subfolder inside MainFolderFTW!`


Similar to the abstractConfig, you can also use a class that extends FolderConfig, but just add the extra field, in the super().


Like this:
`super(configapi, "FolderEample.yml", "ExFolder", "ConfigAPITest");`