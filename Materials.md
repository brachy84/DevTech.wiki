# OrePrefix
Requires `#loader gregtech` at the top of the file.\
Use `import mods.gregtech.ore.OrePrefix;` to import the necessary class.\
Create a ore prefix with one of the following lines
```zs
val curvedPlate as OrePrefix = OrePrefix.registerOrePrefix("plateCurved", 1);
val curvedPlate as OrePrefix = OrePrefix.registerOrePrefix("plateCurved", 1, "plateCurved");
val curvedPlate as OrePrefix = OrePrefix.registerOrePrefix("plateCurved", 1, "plateCurved", 0);
```
First parameter `"plateCurved"` (String) defines the name of the prefix and the ore dictionary name.\
Second parameter `1` (float) defines the material amount. Ingot uses 1. Block uses 9;\
Third parameter `"plateCurved"` (String) defines the material icon type (model location). By default it uses the name of the prefix.\
Fourth parameter `0` (long) are flags.
* 0 = nothing (Default)
* 1 = enable unification
* 2 = self referencing
* 3 = both

## Material Item
Creating a material item is easy.
First you need a ore prefix. Eather create one or get a existing with `OrePrefix.getByName(String name);`.\
Next add these imports to your file
```zs
import mods.gregtech.material.IMaterialPredicate;
import mods.gregtech.material.Material;
```
Now you need to define a generation predicate. It defines which material should actually have that item. fe. the plate item requires the material to eather have a ingot property or a gem property.
```zs
curvedPlate.setGenerationPredicate(function(mat as Material) as bool {
    return mat.hasIngot();
} as IMaterialPredicate);
```
This checks if the material has a ingot property. There are predefined predicates you can use.
```zs
curvedPlate.setGenerationPredicate(IMaterialPredicate.hasIngot);
curvedPlate.setGenerationPredicate(IMaterialPredicate.hasGem);
curvedPlate.setGenerationPredicate(IMaterialPredicate.hasDust);
curvedPlate.setGenerationPredicate(IMaterialPredicate.hasFluid);
```
Finall add this to your ore prefix, to actually create the item.
```zs
curvedPlate.createMaterialItem();
```