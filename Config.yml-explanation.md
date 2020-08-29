If you want that all the worlds load at startup read this.

First make sure that the plugin is in your server!

If so you need to go to the plugin_data folder and then to the LoadAllWorlds folder in that folder there is a config.yml

(If the config.yml or the LoadAllWorlds folder is not in the plugin_data folder start and stop the server)

Open the config.yml and set "load-worlds" to "true" instead of "false".

When you have done that, all worlds will be loaded at startup!

If you want to exclude specific worlds from loading at startup, use the "exclude" line in config.yml.

There is a seperate line for excluding worlds from loading at startup and from loading using /loadworlds.