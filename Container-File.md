***

## Manual configuration

This section is going to explain the content of the container.yml file in order to teach you how to manually configure it to create containers

***

## Example

I'm going to use an example containing every customizable aspect of a container to explain the content of the container.yml file

If there is any option you don't know, please read the 'Container options', 'Trigger list' and 'Condition list' pages

Everything is **case sensitive**! Mind the use of upper and lower case!

```yaml
Example_container:
  world: world
  x: -265
  y: 64
  z: 312
  table: Example_table
  cooldown: 300
  displayed name: Example
  type: chest
  facing: SOUTH
  conditions:
    level: 5
    no-monsters: 7
  keys:
    Example_key: 1
  events:
    on-open: Example_event
```

* The **first** line is the **unique** container name (case sensitive) and is the key opening the container section containing its data
* The **second** to the **5th** line are the data storing the coordinate of the container. Modifying these lines modify where the container should be in your server
* The **6th** line is the item table **unique** name attached to the container. Leaving it empty will result in a container without any item inside
* The **7th** line is the container cooldown value (in secs)
* The **8th** line is the custom displayed name of the container (It supports color codes '&x')
* The **9th** line is the container type
* The **10th** line is the direction that the block faces when it re-spawns
* The **11th** line is the conditions key, opening the conditions section
* The **12th** and **13th** lines are condition names followed by their value
* The **14th** line is the keys key, opening the keys section
* The **15th** line is a key name followed by how many of these keys are needed
* The **16th** line is the event key, opening the events section
* The **17th** line is a trigger type name followed by the event name fired by this trigger

***

**Note**:

If there's things regarding the manual configuration of the container.yml file you don't understand don't hesitate to contact me or use the Issues section of the wiki (using the 'Documentation' tag)