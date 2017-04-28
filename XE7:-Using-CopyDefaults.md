This API simplifies the use of copydefaults, a method that is used when you want to derive the config from inside the jar.

So as you know, custom configs don't really support copydefaults.... With this API, it is possible! And really simple.

Just take a look at these examples,


`settings.copyDefaults(true);`

`example.copyDefaults(true);`


Like seriously, how easy can it get

**NOTE:** For copyDefaults to work, you need to create a yml file, inside the jar, for eclipse, right-click the src folder -> new -> file -> <configname.yml>
also make sure that name of the yml file should be in **lower case**, and should be created after right clicking the src folder **ONLY**.
![Example](http://i.imgur.com/bvtHZrF.png)