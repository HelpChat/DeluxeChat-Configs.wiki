You can install and use DeluxeChat on both Spigot and BungeeCord.  
Here's a small guide on how to install it.

# Spigot
Before installing the plugin on spigot, make sure to have the latest DeluxeChat and PlaceholderAPI!  
Simply put PlaceholderAPI and DeluxeChat into the `plugins` folder of your server and (re)start it, to generate the files.  
The folders and files should generate normally and you can go to the config.yml and start [[configuring|Configuration]] it.

# BungeeCord
The bungeecord-installation is a bit more tricky since it needs a few extra-steps and also a bit more preparation.  
Before starting to install the plugin, check the following things:
* If you use DeluxeChat version [1.13.1](https://www.spigotmc.org/resources/deluxechat.1277/update?update=235151) or never, make sure, to have the **exact same version** on spigot and bungeecord!
* **Don't** install PlaceholderAPI on your bungeecord! It won't work and isn't needed for bungeecord.  

You install DeluxeChat like you do with a normal [[spigot-installation|Installation#spigot]], with the difference, that you also install it in the plugins folder of bungeecord.  
The configuration will still happen in the spigot-servers. DeluxeChat won't generate any folders nor files on BungeeCord. It will just act as an receiver and sender of the messages, to make messages appear across servers.