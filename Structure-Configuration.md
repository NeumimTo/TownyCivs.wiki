When creating your custom structure you should follow default config. 

Here you can find detailed information about each config option

|Key|Description|Optional|Example value |
|---|-----------|------------|----------|
|Id| Unique identificator of a structure, Id is stored into  a database, you should never change its value | false | cobblestone_generator |
|Name | What players see in chat or various inventory menus, can be changed any time | false | Cobblestone Generator |
|Period | Structure Tick rate (Upkeep & production processing), in seconds | false | 3600 |
|Material | Item type representation in inventory menus | false | "minecraft:cobblestone" |
|CustomModelData| Custom model data of the item in inventory menus | true| 13587 |
|MaxCount| How many of structures of the same type can be placed in a town | false | 2 |
|AreaRadius| Size of the structure bounding box <br>Format means XxYxZ<br>Structures bounding box cannot overlap<br>All corners of the bounding box must be within town claim | false | 3x3x3 |
|SaveEachNTicks| How often will be the inventory of the structure saved in the database | false | 1 |
|Tags| List of tags for the structure, currently has no functionality | true | Tags: [<br>  Factory <br> ] |
|Description| Structure description, displayed in inventory menus<br>Supporats minimessage formatting<br>Supports description placeholders | false | Description: [<br>  Automatic <green>cactus</green> farm<br> ] |
| InventorySize | Size of each structure container inventory | false | 5 |
| TownPointPrice | Structure price in "town points"<br>If sum of all structure points exceeds maximal town value players will be unable to build more structures  | false | 1 |
| BuyRequirements | Buy requirements | false | BuyRequirements: [ <br>  { <br>   Mechanic: permissionc <br>  Value: "townycivs.builds.farms.cobblestone" <br>  }<br>]  |
| PlaceRequirements | Place requirements | false | PlaceRequirements: [<br>  {<br>    Mechanic: banned_biomes<br>    Value: [<br>      "minecraft:taiga"<br>      "minecraft:snowy_plains"<br>    ]<br>  }<br>]  |
| Upkeep | Structure upkeep<br>If you want to use mechanic price make sure your economy plugin is threadsafe for transactions<br> | false | Upkeep: [ <br>  {<br>    Mechanic: price<br>    Value: 1<br>  }<br> |
|Blocks | Build requirements for the structure<br>Items prefixed "tc" reference main plugin config block_database<br>"!" prefix means "exactly one block of this type" | false | Blocks: {<br>  "minecraft:dirt_path"<br>  "tc:fence": 5<br>  "!tc:container": 1<br>} |

### Description Placeholders ###

| Placeholder | Fn |
|-|-|
|%toco_lore_tickrate%| translatable key toco_lore_tickrate |
|%tickrate%| structure Period |
|%maxcount%| structure MaxCount |
|%toco_lore_production%| translatable key toco_lore_production |
|%toco_lore_banned_biomes%| translatable key toco_lore_banned_biomes |
|%toco_lore_production_list%| List of produced items |
|%toco_lore_banned_biomes_list%| List of banned biomes |
