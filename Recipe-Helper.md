`import mods.gregtech.recipe.helpers;`\
This class adds some helpers to get items for ore prefixes and materials.\
Usefull for custom ore prefix recipe handlers.
```zs
IItemStack getItem(OrePrefix orePrefix, Material material, @Optional(valueLong = 1) int amount)
IItemStack getItem(String orePrefix,    Material material, @Optional(valueLong = 1) int amount)
IItemStack getItem(OrePrefix orePrefix, String material,   @Optional(valueLong = 1) int amount)
IItemStack getItem(String orePrefix,    String material,   @Optional(valueLong = 1) int amount)

IIngredient getOreEntry(OrePrefix orePrefix, Material material, @Optional(valueLong = 1) int amount)
IIngredient getOreEntry(String orePrefix,    Material material, @Optional(valueLong = 1) int amount)
IIngredient getOreEntry(OrePrefix orePrefix, String material,   @Optional(valueLong = 1) int amount)
IIngredient getOreEntry(String orePrefix,    String material,   @Optional(valueLong = 1) int amount)
```

```zs
helpers.getItem("ingot", "Copper")     == <metaitem:ingotCopper>
helpers.getOreEntry("ingot", "Copper") == <ore:ingotCopper>
```