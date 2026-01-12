## Configs useful for Mod customization
(Can be set in the hyperdaimc-common.toml file and all values are the default values in 1.20.1)

### [Fumetsu]
- Enable recipes = true
  - Enable Chemical-MAX and Fumetsu Skull brewing recipes.
- Enable summoning = true
  - Enable Fumetsu summoning by assembling blocks

### [Materializer]
- Process time = 6000
  - Materializer processing time
- Stack same ingredients = false
  - If the same ingredients appear in recipes, stack them(By default, even if the same material exists, only one item of each type will be extracted)
- Materializer recipe types = [ "minecraft:crafting", "minecraft:smelting", "minecraft:blasting", "minecraft:smoking", "minecraft:campfire_cooking", "minecraft:smithing", "hyperdaimc:desk", "avaritia:crafting_table_recipe", "avaritia:compressor_recipe", "avaritia:extreme_smithing_recipe" ]
  - Recipe types searched by Materializer
- Materializer fuels = [ "hyperdaimc:god_sigil=64" ]
  - Specify the items that can be used as fuel for the materializer, along with the number of times they can be used
  - Write the item ID on the left side of the = and the number of times on the right side
  - The item ID can also be used as a tag ID by adding a # at the beginning
- Recipe blacklist = [ "hyperdaimc:nether_star", "hyperdaimc:desk", "hyperdaimc:game_orb", "hyperdaimc:hyper/muteki", "hyperdaimc:hyper/novel", "hyperdaimc:hyper/chronicle", "hyperdaimc:hyper/paradox", "hyperdaimc:hyper/vrx" ]
  - Specify recipes to ignore when searching recipes
- Tag blacklist = [ "forge:ingots", "forge:gems", "forge:storage_blocks", "forge:nuggets", "hyperdaimc:essences", "hyperdaimc:cores", "hyperdaimc:gists", "tconstruct:anvil_metal" ]
  - Specify tags to ignore when searching recipes

## VRX settings

### Configs
- Just Enough VRX = true
  - Can configure VRX using JEI
- Seal Hyperlink = true
  - Unable to set Hyperlink items in VRX
### Item tag
 - Items tagged with “hyperdaimc:vrx_banned” cannot be registered with VRX.

## Events
(All are fired by MinecraftForge.EVENTS_BUS)
### MaterializerRecipeEvent.Load
- Fired when the Materializer loads recipes
  - `Level getLevel()`-Returns the Level of the Materializer being loaded
  - `Set<Recipe<?>> getSearched()`-Returns a modifiable set of recipes loaded from the config settings
  - `void addSimple(ItemStack, List<ItemStack>)`-Add a simple materialization recipe
### MaterializerRecipeEvent.Add
- Fired when the Materializer adds a recipe
- Cancelable
  - `Level getLevel()`-Returns the Level of the Materializer being loaded
  - `Recipe<?> getRecipe()`-Return the recipe to be added
  - `List<ItemStack> getIngredients()`-Returns a modifiable list of material items in recipes that result in materializer processing results