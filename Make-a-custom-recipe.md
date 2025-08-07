# How to write json files
## Shaped Gamacrafting
### Properties
* `type`:`hyperdaimc:shaped_desk`
* `pattern`=`array[]`-List the key patterns for item placement in the same way as vanilla `shaped_crafting` (9 * 9 is the size limit).
* `key`=`object{}`-Describe the key and item map in the same way as vanilla `shaped_crafting`.
* `result`=`object{}`-Describe the resulting item in the same way as vanilla `shaped_crafting`.
* (Optional)`minecraft`=`boolean`-Use a special crafting method that involves mining Gamacrafter (Default: false).
* (Optional)`hideFromJei`=`boolean`-Do not show recipes to Jei (Default: false).
### Example
```
{
  "type": "hyperdaimc:shaped_desk",
  "pattern": [
    "SSRRRRRSS",
    "S RRRRR S",
    "d  RRR  d",
    "S       S",
    "H       H",
    "S       S",
    "d  DBD  d",
    "S  DFD  S",
    "SSSHHHSSS"
  ],
  "key": {
    "S": {
      "item": "hyperdaimc:soul"
    },
    "R": {
      "item": "minecraft:redstone_block"
    },
    "H": {
      "item": "minecraft:hopper"
    },
    "d": {
      "item": "minecraft:diamond"
    },
    "D": {
      "item": "minecraft:diamond_block"
    },
    "B": {
      "item": "hyperdaimc:bug_star"
    },
    "F": {
      "item": "minecraft:furnace"
    }
  },
  "result": {
    "item": "hyperdaimc:materializer"
  },
// "minecraft": true (Optional)
// "hideFromJei": true (Optional)
}
```