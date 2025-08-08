<details><summary>[Work in process]</summary><div>

# How to write json files
## Shaped Gamacrafting
### Properties
* `type`:`hyperdaimc:shaped_desk`
* `pattern`=`array[]`-List the key patterns for ingredient placement in the same way as vanilla `shaped_crafting` (9 * 9 is the size limit).
* `key`=`object{}`-Describe the key and ingredient map in the same way as vanilla `shaped_crafting`.
* `result`=`object{}`-Describe the resulting item in the same way as vanilla `shaped_crafting`.
* (Optional)`minecraft`=`boolean`-Use a special crafting method that involves mining Gamacrafter (Default: false).
* (Optional)`hideFromJei`=`boolean`-Do not show recipes to Jei (Default: false).
### <details><summary>Example</summary><div>

```
{
  "type": "hyperdaimc:shaped_desk",
  "pattern": [
    "    S    ",
    "    D    ",
    "   DDD   ",
    "SDDDDDDDS",
    " DDDSDDD ",
    "  DDDDD  ",
    " DDD DDD ",
    " DD   DD ",
    "SD     DS"
  ],
  "key": {
    "S": {
      "item": "minecraft:stone"
    },
    "D": {
      "item": "minecraft:dirt"
    }
  },
  "result": {
    "item": "minecraft:diamond_block",
    "count": 64
  }
// "minecraft": true (Optional)
// "hideFromJei": true (Optional)
}
```

</div></details>


## Shapeless Gamacrafting
### Properties
* `type`:`hyperdaimc:shapeless_desk`
* Either one is required
  * `ingredients`=`array[]`-List ingredients in the same way as vanilla `shapeless_crafting` (81 is the size limit).
  * `values`=`array[]`-List item ID or tag ID with a # added to the beginning, as in the json file for the vanilla Tag.
  * (Optional)`exclusion`=`array[]`-Can only be used when using `values`. List the items you want to exclude from the list of enumerated items by item ID or tag ID with a # added to the beginning.
* `result`=`object{}`-Describe the resulting item in the same way as vanilla `shapeless_crafting`.
* (Optional)`minecraft`=`boolean`-Use a special crafting method that involves mining Gamacrafter (Default: false).
* (Optional)`hideFromJei`=`boolean`-Do not show recipes to Jei (Default: false).
### <details><summary>Example</summary><div>

```
{
  "type": "hyperdaimc:shapeless_desk",
  "ingredients": [
    {
      "item": "minecraft:stone"
    },
    {
      "item": "minecraft:dirt"
    },
    {
      "item": "minecraft:dirt"
    },
    {
      "item": "minecraft:dirt"
    },
    {
      "item": "minecraft:dirt"
    },
    {
      "item": "minecraft:dirt"
    },
    {
      "item": "minecraft:dirt"
    },
    {
      "item": "minecraft:dirt"
    },
    {
      "item": "minecraft:dirt"
    },
    {
      "item": "minecraft:dirt"
    }
  ],
  "result": {
    "item": "minecraft:diamond_block",
    "count": 64
  }
}
// "minecraft": true (Optional)
// "hideFromJei": true (Optional)
```
</div></details>
</div></details>