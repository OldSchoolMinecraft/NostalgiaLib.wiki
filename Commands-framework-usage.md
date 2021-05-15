# Commands framework usage

So you want to create commands, huh? You've come to the right place.<br /><br />

<b>Here are a few simple steps to get you started</b>

* Create a new class (e.g., <code>MyCommands</code>) that implements <code>NCommandListener</code>
* Add a function with any name you like (please follow naming conventions)
* Annotate the function you just created with <code>@NCommand</code>
<br />
Boom, you've created a command. But wait! Before you compile your plugin, you need to make sure the command is properly registered.
<br /><br />

<b>Registering commands is very simple</b>

* In your plugin class, create a new <code>NCommandManager</code> in the class scope called <code>commandManager</code>. <b><i>Initialize it!</i></b>
* In the <code>onEnable</code> function, call <code>commandManager.register(this, new MyCommands())</code>

Hope this helps!