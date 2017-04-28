Points to be noted while naming:

Capitals and stuff **DONOT** matter just make sure your folder name consists of **ONLY** alphabets and no numbers,
Let's say you want the subfolder to be lol, just in place of the folder name, enter "lol", and it should work, and create a config under the folder lol, and if the folder is not present, the plugin should create it.
Let's say you want a subfolder inside a subfolder, For example, you want a config inside a folder called "PlayerData" which is inside a folder called "Players", to do that, just in place of your folder name, use this,


`"Players" + File.seperator + "PlayerData"`


and that should create the config inside the PlayerData folder.
If you have any problems regarding this, don't hesitate to pm me!


`"Players" + File.seperator + "PlayerData" + File.seperator + "Names"`


should generate the config file at Players\PlayerData\Names
