# FAQ

### #1: plugin-induced save
**Question:** I get "A manual (plugin-induced) save has been detected while server is configured to auto-save. This may affect performance." spammed in my console, what should I do?

**Answer:** set ```ticks-per.autosave``` to ```0``` in your ```bukkit.yml``` file to disable the default autosave

### #2: dual notification
**Question:** I get two notifications when the plugin saves, what should I do?

**Answer:** you most likely have both notify permission nodes set, or you have one and are OP:ed so you get both, make sure to only have one of the permission nodes set.