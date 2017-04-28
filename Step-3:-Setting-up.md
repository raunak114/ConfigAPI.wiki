In order to use the API, there is some code you will need to instantiate the plugin.
To set up the plugin,
Please add the following code to your main class.


right on the top, just after the class declaration, add this:


`private ConfigAPI cAPI;`

After that, below the onDisable, add this:


`public void regConfigAPI(){
 if(this.cAPI == null){
            this.cAPI = ConfigAPI.instance;
     }
}
`


and then, in the onEnable, call this code:

`regConfigAPI();`

You are pretty much done, 
Now I'll tell you what you did, and how to use the API.

You created an instance of ConfigAPI called cAPI, might be using "cAPI" or "configapi" in some places in a few methods or to access methods, this is just for that.

Well, you registered the instance for your Main class (The one which extends javaplugin), for the other classes, please use the same code :) 

**EXPERIMENTAL** (Not guaranteed to work): private ConfigAPI cAPI = ConfigAPI.instance NOTE: Don't try doing that in the main class!