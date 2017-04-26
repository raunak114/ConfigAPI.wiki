In order to use the plugin, you have to instantiate its main class, to do so, follow the given steps:


Just above you onEnable() method, add this line of code:
`    private ConfigAPI cAPI;`


Inside the onEnable() method, add the following code:

`    if(this.cAPI == null){
            this.cAPI = ConfigAPI.instance;
     }`

NOTE: You have to instantiate in every class you want to use! The process is same, declare the cAPI, and then check whether it's null or not, with the code above.



EXPERIMENTAL (Not guaranteed to work):
`private ConfigAPI cAPI = ConfigAPI.instance`
           NOTE: Don't try doing that in the main class!



You are now ready to use the API! 
