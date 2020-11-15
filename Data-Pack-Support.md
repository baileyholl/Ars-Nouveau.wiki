# Data Pack Support
Ars Nouveau supports adding recipes to the Glyph Press and the Enchanting Apparatus using the Minecraft data pack system.
All data pack JSON files for these recipes must be located at `datapacks/(PACK NAME)/ars_nouveau/recipes/*`

### Glyph Press
While the press must still use the clays provided in the mod, you may change the reagent item and the output item. Press recipes MUST have the type property set to "ars_nouveau:glyph_recipe".
Example:
```json
{
  "type": "ars_nouveau:glyph_recipe",
  "tier": "ONE",
  "input": "minecraft:stick",
  "output": "minecraft:ender_pearl"
}
```
Attributes:

type - The recipe type. This must be "ars_nouveau:glyph_recipe"

tier - Denotes the type of clay and amount of mana used in the recipe. You may use "ONE", "TWO", or "THREE", which refer to Magic, Marvelous, and Mythical clay respectively, with increasing mana costs.

input - The item ID used in conjunction with the clay.

output - The item ID  that will return when the crafting is complete.

**NOTE: Ensure that your input items do not conflict with ANY existing glyph press recipe!**