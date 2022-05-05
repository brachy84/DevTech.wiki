`import mods.gregtech.recipe.helpers;`\
This class adds some helpers to get items for ore prefixes and materials.\
Usefull for custom ore prefix recipe handlers.\
After all of the following methods a amount can be specified fe. `helpers.item("minecraft:clay", 1, 4) == <minecraft:clay:1> * 4`

```zs
helpers.item("minecraft:clay", 1)                             // <minecraft:clay:1> (1 is meta)
helpers.item(OrePrefix.getPrefix("ingot"), <material:copper>) // <metaitem:ingotCopper>
helpers.item("ingot", <material:copper>)                      // <metaitem:ingotCopper>
helpers.item(OrePrefix.getPrefix("ingot"), "copper")          // <metaitem:ingotCopper>
helpers.item("ingot", "copper")                               // <metaitem:ingotCopper>

helpers.ore("ingotCopper")                                    // <ore:ingotCopper>
helpers.ore("ingot", "Copper")                                // <ore:ingotCopper>
helpers.ore(OrePrefix.getPrefix("ingot"), <material:copper>)  // <ore:ingotCopper>
helpers.ore("ingot", <material:copper>)                       // <ore:ingotCopper>
helpers.ore(OrePrefix.getPrefix("ingot"), "copper")           // <ore:ingotCopper>

helpers.fluid("copper")             // <liquid:copper>
helpers.fluid(<material:copper>)    // fluid of the copper material (<liquid:copper>)
```