So, let us start with the simplest, cheapest in terms of memory, and the most obvious type of config, the Abstract Config.

These are simple config files that you make, and have them in any of your defined BaseFolders.

To make one of these bad boys, Please Choose one of the following methods:


## One-Liners:

Creating a One Liner config is a piece of cake, Just use the following syntax:

`private AbstractConfig NameHerePLZ = new AbstractConfig(<Mainclass instance>, <name>, <BaseFolderName>);`


You have to use cAPI as the ConfigAPI instance (For info: )
the name is a string (Obviously). And the BaseFolderName is the name of the BaseFolder, if the BaseFolder is not found, the plugin will make one! Here are Examples:

`private AbstractConfig lol = new AbstractConfig(cAPI, "LOL.yml", "FolderLol"); // here FolderLol is the BaseFolder.`

`private AbstractConfig lol = new AbstractConfig(cAPI, "LOLI", "FolderLol"); // here FolderLol is the BaseFolder.`


**NOTE:** The name need not end with .yml, but it is a good practice to do so, if it doesn't end with .yml, the plugin will simply add the .yml to the name. (Just telling these to stop people to bothering about adding a .yml to a string  )

## Custom Class

There is another way of making an abstractConfig, and that is to make it using a class, that extends AbstractConfig.
The advantage of this is that you can make your custom predefined methods for the config you create, and every time you make an instance of your custom class, the predefined methods will act upon the config!

Method of creation:

Create a new class that extends AbstractConfig. And then make it something like this:

`package com.raunak114.files;`

`import com.raunak114.main.ConfigAPI;`

`public class Example extends AbstractConfig{`
`    public Example(<yourmainclass> configuration){`
 `       super(configuration, "Example.yml", "ConfigAPI");`
`//Example.yml will be created inside the BaseFolder ConfigAPI.`
    `}`
`}`
 
You can make your custom methods inside the class body, for whatever purposes you like, won't go into that right now thou :P. Play with it!

If you noticed, we created a config class, but never initialized it!


To do that, in your main class, above your onEnable add this:


`private Example example;`


After that, inside your onEnable, add this:


`this.example = new Example(this);`


What that does, should be pretty obvious, it creates a new Example class and assignes it to the object example.
After all of that, your main class should somewhat look like this:


`
public class MyMainClass extends JavaPlugin{
    private Example example;
@Override
public void onEnable(){
    this.example = new Example(this);
}`


Thats pretty much it! You just created your own custom config within 30 seconds!