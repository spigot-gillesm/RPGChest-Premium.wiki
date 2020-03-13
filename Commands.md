## Commands

**/rpgchest can be shorten to /rpgc. Every sub-command can be shorten to its first letter: /rpgchest container create Test Example_table -> /rpgc c c Test Example_table**

***

### General commands:

* **/rpgchest reload**

reload the plugin

* **/rpgchest menu**

opens the plugin main menu

### Container commands:

* **/rpgchest container create \<container name\> <item table name/group name>**

where \<container name\> is the unique name of the new container and <item table name/group name> is the container item table or group

you must target a valid container while executing this command

can be useful if you want to quickly create a lot of simple containers

* **/rpgchest container remove \<container name\>**

where \<container name\> is the unique container name you want to remove

can be useful if you want to quickly remove lots of container (knowing their unique name)

### Item commands:

* **/rpgchest items list**

returns a list of all the custom RPGChest items

* **/rpgchest items get \<item name\>**

where \<item name\> is the RPGChest custom item name

gives you a copy of the specified RPGChest custom item

* **/rpgchest items load \<item name\>**

where \<item name\> is the RPGChest custom item name

Save the item's copy you're holding in the main hand in the items.yml file for you to use in game

* **/rpgchest items table \<item table name\>**

where \<item table name\> is the item table you want to generate

simulate a spawn of random items in your inventory from the specified item table

### Key commands:

* **/rpgchest keys get \<key name\>**

gives you a copy of the specified key

* **/rpgchest keys give \<player\> \<key name\> \<amount\>**

gives to the specified player a certain amount of the specified key

where \<key name\> is the key you want to get a copy of

### Player commands:

* **/keyring**

Opens the player key ring inventory