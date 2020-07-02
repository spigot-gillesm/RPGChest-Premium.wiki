## Container options

***

### Coordinate

Very simple here as this option's name tells what it is: It sets the container coordinate. If you want to move your container somewhere else without deleting/recreating the same container, click on the coordinate option and left click on another chest

**Don't set 2 containers at the same coordinate**

### Radius

Setting a value will make the container spawn at random positions within the given radius around the location. Only working in 1.13+

### Item table

This option allows you to change the attached item table of a container

There should always be one item table attached to a container (the only case where it is not true is when the container has just been created)

You can remove a container's item table **only if the container is in a group where an item table is specified**

### Cooldown

This option allows you to modify how much time a container takes to reset its content

You can change the cooldown by any value from 0 to a not-to-big-number. It must be an integer

The cooldown is in seconds

If no cooldown is specified (from the container or its group) then the cooldown will be the default plugin's cooldown (default is 180 seconds)

### Display name

This option allows you to change the container's menu name by replacing the "Chest" string by the one you choose

It supports color codes

If no displayed name is specified (from the container or its group) then the displayed name will be the default plugin's container displayed name (default is set to an empty string)

### Conditions

This option allows you to set conditions to open the container

You can set as many conditions as you want

Read the 'condition list' page for further informations

### Keys

This option allows you to set keys that are required (and consumed when used) to open the container

You can set as many keys as you want

You must specify the key amount (it must be an integer greater than 0)

Syntax: <key-name> <amount>

### Events

This option allows you to set the container events that are fired under certain circumstances

You can set as many events as you want but not fired by the same trigger (you can't set 2 events fired when a player opens the container*)

### Group

This option allows you to set the container's group

A container can have only one group

Read the 'Group' page for more information on groups

### Particles

This option allows you to set particle spawning around the container

### Despawning (MC 1.13+)

This option allows you to decide if the container should despawn when left empty and then respawn when off cooldown

It does nothing if the per player loot option is enable

### Per player loot

This option allows you to set the container content to be loot by everyone

### Money

This option allows you to give money when the container is opened. A Vault plugin must be installed in order for this option to work

### Type

This option is not directly editable with the in-game gui

This option determine what type of block the container is (used for the container spawning feature)

It is determined when you set the container's coordinate

### Facing

This option is not directly editable with the in-game gui

This option determine what direction the container faces (used for the container spawning feature)

It is determined when you set the container's coordinate

***

###### *You can set as many actions per event as you want so it doesn't prevent you from doing multiple things at a time