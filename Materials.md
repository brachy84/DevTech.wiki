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
 
