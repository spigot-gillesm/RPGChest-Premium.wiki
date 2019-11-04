***

## Manual configuration

This section is going to explain the content of the tables.yml file in order to teach you how to manually configure it to create item tables

***

## Example

I'm going to use an example containing every customizable aspect of an item table to explain the content of the tables.yml file

If there is any option you don't know, please read the 'Item table' and 'Item section' pages

Everything is **case sensitive**! Mind the use of upper and lower case!

```yaml
Example_table:
  Min: 2
  Max: 4
  Items:
    item1:
      Material: Example_item
      Chance: 2
      Min: 1
      Max: 2
    item2:
      Material: Other_item
      Chance: 1
      Min: 1
      Max: 1
    golden_apple:
      Material: GOLDEN_APPLE
      Chance: 3
      Min: 1
      Max: 3
    iron_ingot:
      Material: IRON_INGOT
      Chance: 4
      Min: 3
      Max: 7
    healing_pot:
      Material: POTION
      Effect: INSTANT_HEAL
      Upgraded: true
      Extended: false
      Chance: 5
      Min: 1
      Max: 3
Another_table:
  Min: 1
  Max: 2
  Items:
    mmItem:
      Provider: mythicmobs
      Name: SkeletonKingSword
      Chance: 1
      Min: 1
      Max: 1
    mmoiItem:
      Provider: mmoitems
      Name: CUTLASS
      Type: SWORD
      Chance: 3
      Min: 1
      Max: 1
```

The first line is the **unique** item table name (the one used for container configuration) and is the key opening the item table section containing its data

***

### Main section

#### 'Min'

The minimum amount of **different** items that will be set in the container

#### 'Max'

The maximum amount of **different** items that will be set in the container

#### 'Items'

It is the key word opening the item sections which contain data over the items attached to the item table

***

### Item sections

#### 'item1'

It is the name of an item section (this name is the name you choose and can be anything you want) opening the item section containing data over its specific item. It **doesn't** need to be equal to the item the section refers to

#### 'Material'

It is the Minecraft material name
When in-game you can press F3 + H to show the item material name

You can set the material name to any custom internal item name if you wish to set a custom item in the container

**If you set the Material to 'Potion', the Effect section must be provided**

#### 'Chance'

It is the relative chance for the specific item to be found in the container

#### 'Min'

The minimum amount of **that specific item** that will be set in the container

#### 'Max'

The maximum amount of **that specific item** that will be set in the container

#### 'Effect' (Optional)

The Minecraft potion effect. Must be provided if the Material is set to 'Potion'

#### 'Upgraded'* (Optional)

Whether or not the potion has an upgraded effect (level I -> II)**. Default is false

#### 'Extended'* (Optional)

Whether or not the potion has an extended effect duration**. Default is false

#### 'Provider' (Optional)

The name of the plugin you're referring to when setting an external item (example: MMOItems). Check the 'Compatibilities' page if you want to know if you can set items from the plugin you use

#### 'Name' (Optional)

The name of the external item. Must be provided if the Provider is set

#### 'Type' (Optional)

The MMOItem item type of the item. **Must be provided if Provider is set to 'mmoitems'** (example: DAGGER)

***

###### *For the free version, 'Upgraded' is replaced by 'Level' which corresponds to the potion level. The 'Extended' option is not available in the free version

###### **A potion cannot be both upgraded and extended at the same time