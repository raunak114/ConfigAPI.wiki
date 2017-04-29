This type of course fig is created in a SubFolder which is defined by you.
It creates one config per player, so you can store all kinds of wiered player data, with a blink of your eyes.
It adds some custom grouped methods (using these will affect all the configs in the player config directory).

To use one of these bad boys, Just do the following steps.

`private PerPlayerConfig PerPC = new PerPlayerConfig(cAPI);`

And then, in your one able, add this:


`PerPC.setUpConfigOnline(<SubFolder>, <Folder>);`


After that, you are ready to use it, in your main class.
Just explore PerPc's methods, as I am not at home it'll not be possible to make a better version of this tutorial as of now

This s still in beta, and I am yet to find out a way to use the same instance of perpc in your other classes, except for creating a new one, once I get back home, I'll try and give you a method