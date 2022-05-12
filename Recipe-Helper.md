**The recipe helper can only be used in scripts without `#loader gregtech`**

`import mods.gregtech.recipe.Utils;`\
This class adds some helpers to get items for ore prefixes and materials.\
Usefull for custom ore prefix recipe handlers.\

```zs
Utils.item("minecraft:clay", 1)                             // <minecraft:clay:1> (1 is meta)
Utils.item(OrePrefix.getPrefix("ingot"), <material:copper>) // <metaitem:ingotCopper>
Utils.item("ingot", <material:copper>)                      // <metaitem:ingotCopper>
Utils.item(OrePrefix.getPrefix("ingot"), "copper")          // <metaitem:ingotCopper>
Utils.item("ingot", "copper")                               // <metaitem:ingotCopper>

Utils.ore("ingotCopper")                                    // <ore:ingotCopper>
Utils.ore("ingot", "Copper")                                // <ore:ingotCopper>
Utils.ore(OrePrefix.getPrefix("ingot"), <material:copper>)  // <ore:ingotCopper>
Utils.ore("ingot", <material:copper>)                       // <ore:ingotCopper>
Utils.ore(OrePrefix.getPrefix("ingot"), "copper")           // <ore:ingotCopper>

Utils.fluid("copper")             // <liquid:copper>
Utils.fluid(<material:copper>)    // fluid of the copper material (<liquid:copper>)

Utils.metaitem("some.item")       // <metaitem:some.item>
Utils.material("copper")          // <material:copper>
```