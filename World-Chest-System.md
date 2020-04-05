***

## World Chest System

RPGChest Premium allows you to replace the content of the chests that appear during the loading of new chunks meaning that you get full control over what can be found inside dungeons chests, etc...

**This feature is disabled by default**

***

## World Chest System Configuration

The configuration of this feature is not done in-game but must be done directly in the config.yml file:

**If you do not have this inside your config.yml file you must copy paste it inside or delete your config.yml file and restart your server!**

```yaml
#Wether or not replacing world generated chests content
#Needs a server restart if the value is changed
replace-world-chest: true

#The item table to use to replace world generated chests content
world-item-table: Example_table

#The list of worlds where the chests must be replaced
worlds:
- world

#Wether or not to display the replaced world generated chests location in the console
debug: true
```

### Replace world chest

This option enables/disables the use of the world chest system feature. Default set to false

### World item table

This option allows you to choose what item table will be used to replace the world chests content

### Worlds

This option allows you to decide what world this feature will be used in. If you want to only have certain worlds where the naturally spawned chests have their content replaced instead of all your worlds, it's possible

### Debug

This options will make your console display the raw coordinates of all the replaced chests content when new chunks are generated. Default set to false