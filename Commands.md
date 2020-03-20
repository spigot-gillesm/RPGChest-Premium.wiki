## Commands

**/rpgchest can be shorten to /rpgc. Every sub-command can be shorten to its first letter: /rpgchest container create Test Example_table -> /rpgc c c Test Example_table**

***

### General commands:

* **/rpgchest reload**

reload the plugin

* **/rpgchest menu**

opens the plugin main menu

### Item commands:

* **/rpgchest item list**

returns a list of all the custom RPGChest items

* **/rpgchest item get \<item name\>**

where \<item name\> is the RPGChest custom item name

gives you a copy of the specified RPGChest custom item

* **/rpgchest item load \<item name\>**

where \<item name\> is the RPGChest custom item name

Save the item's copy you're holding in the main hand in the items.yml file for you to use in game

* **/rpgchest item table \<item table name\>**

where \<item table name\> is the item table you want to generate

simulate a spawn of random items in your inventory from the specified item table

### Key commands:

* **/rpgchest key get \<key name\>**

gives you a copy of the specified key

* **/rpgchest key give \<player\> \<key name\> \<amount\>**

gives to the specified player a certain amount of the specified key

where \<key name\> is the key you want to get a copy of

### Item table commands:

* **/rpgchest table save \<table name\>**

saves the content of the target chest into an auto configured item table with the given name

### Player commands:

* **/keyring**

Opens the player key ring inventory