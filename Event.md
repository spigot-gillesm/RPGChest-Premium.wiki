***

## Event

Events is a powerful feature allowing you to create customized actions triggered on a specific moment. An event is a collection of event types

You can set as many different event types per event as you want

Each event type has its own specificities

***

## Event type list

Here is the full list of all the event types and an explanation of how to use it

### Spawnmob

Spawnmob event type allows you to spawn monsters. You can set as many different monsters and chose how many of them must spawn

* To add mobs to spawn, click on the "Add new mobs" button and write a mob section name that makes sens (like "mobs1". This method will be changed in a future update)

* To change the mob type, click on the "Type" button and type in the mob type name (or the MythicMobs mob name) you want to spawn (you can find the full list of all the mob type names [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html))

* To change how many of these monsters should spawn, click on the "Amount" button and type in the amount you want

### Message

Message event type allows you to send custom messages to players interacting with a container. You can send a message to only the player who triggered the event or to all the players in a radius around the container that is involved in the event

* To set the message click on the "Message" button. You can set as many lines as you want (it supports color code) but if you want to modify the message, you'll have to delete the previous lines before with a right click on the same button

* If you want the message to be displayed to all the players around the chest, click on the "Target" button and write "multiple" in the chat. An option to modify the radius will then be displayed

* If you want the message to only be displayed to the player who triggered the event, set the "Target" option to "single"