# OrePrefix
Requires `#loader gregtech` at the top of the file.\
Use `import mods.gregtech.ore.OrePrefix;` to import the necessary class.\
Create a ore prefix with one of the following lines
```zs
OrePrefix.registerOrePrefix(String name, float amount, @Optional String iconType, @Optional int flags);

//examples
val curvedPlate as OrePrefix = OrePrefix.registerOrePrefix("plateCurved", 1);
val curvedPlate as OrePrefix = OrePrefix.registerOrePrefix("plateCurved", 1, "plateCurved");
val curvedPlate as OrePrefix = OrePrefix.registerOrePrefix("plateCurved", 1, "plateCurved", 0);
```
`name` defines the name of the prefix and the ore dictionary name.\
`amount` defines the material amount. Ingot uses 1. Block uses 9;\
`iconType` (optional) defines the material icon type (model location). By default it uses the name of the prefix.\
`flags` (optional) are flags.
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
curvedPlate.setGenerationPredicate(IMaterialPredicate predicate);
// example
curvedPlate.setGenerationPredicate(function(mat as Material) as bool {
    return mat.hasIngot();
} as IMaterialPredicate);
```
`predicate` a function that returns a boolean determining if a item should be generated for that material.\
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
### Auto generated recipes
You must use a script without `#loader gregtech` for this!\
You can add methods to auto generate recipes.\
First add these imports:
```zs
import mods.gregtech.recipe.Utils;
import mods.gregtech.ore.IOreRecipeHandler;
import mods.gregtech.ore.OrePrefix;
```
Then get your desired ore prefix:
```zs
val orePrefix = OrePrefix.getPrefix("orePrefix");
```
And finally use this method on ~~your~~ any ore prefix
```zs
orePrefix.addRecipeHandler(IOreRecipeHandler recipeHandler);

// example
orePrefix.addRecipeHandler(function(orePrefix as OrePrefix, material as Material) {
    // here you can add any recipes like you normally do
    // example (will add a recipe that requires a hammer and the materials plate in crafting table)
    recipes.addShaped(Utils.item(orePrefix, material), [
        [<ore:craftingToolHardHammer>, Utils.ore("plate", material)]
    ]);
} as IOreRecipeHandler);
```
`Utils.item(orePrefix, material)` will return the item that of the material and ore prefix. For more info look [here](https://github.com/brachy84/DevTech/wiki/Recipe-Helper)

### Resources
Add a lang entry in a lang file for the ore prefix `item.material.oreprefix.plateCurved=Curved %s Plate`. (%s will be replaced with the material)
To give the item a texture you need to create models for the desired material sets at `assets/gregtech/models/item/material_sets/`\
The file name should be the material icon type in lower underscore case. In this case `plate_curved.json`
Now you need to put a texture whereever that model points to

### Example
Adds a curved plate with recipes\
File 1:
```zs
#loader gregtech

import mods.gregtech.ore.OrePrefix;
import mods.gregtech.material.IMaterialPredicate;
import mods.gregtech.material.Material;

val curvedPlate as OrePrefix = OrePrefix.registerOrePrefix("plateCurved", 1);

curvedPlate.setGenerationPredicate(function(mat as Material) as bool {
    return mat.hasIngot();
} as IMaterialPredicate);

curvedPlate.createMaterialItem();
```

File 2:
```zs
import mods.gregtech.ore.OrePrefix;
import mods.gregtech.ore.IOreRecipeHandler;
import mods.gregtech.recipe.Utils;

val curvedPlate as OrePrefix = OrePrefix.getPrefix("plateCurved");

curvedPlate.addRecipeHandler(function(orePrefix as OrePrefix, material as Material) {
    recipes.addShaped(Utils.item(orePrefix, material), [
        [<ore:craftingToolHardHammer>, Utils.ore("plate", material)]
    ]);

    <recipemap:bender>.recipeBuilder()
        .inputs(Utils.ore("plate", material))
        .circuit(3)
        .outputs(Utils.item(orePrefix, material))
        .EUt(24)
        .duration(50)
        .buildAndRegister();

} as IOreRecipeHandler);
```

# Material Flags
You can create custom material flags as way to determine if something should be generated for that item.\
This example will generate curved plate only for copper since the flag was only added to copper.
```zs
#loader gregtech

import mods.gregtech.MaterialFlag;
import mods.gregtech.MaterialFlagBuilder;

val customFlag = MaterialFlagBuilder.create("my_custom_flag")
   .requireIngot()
   .build();

<material:copper>.addFlags(customFlag);

// using curved plate prefix from above as example
curvedPlate.setGenerationPredicate(function(mat as Material) as bool {
    return mat.hasFlag(customFlag);
} as IMaterialPredicate);
```
Here a new flag is created called `my_custom_flag` which requires the ingot property. That means if the material does not have the ingot property it will be added automatically. You can require various properties and all flags.
```zs
.requireFlag(String flag)
.requireFlag(MaterialFlag flag)
.requireDust()
.requireIngot()
.requireGem()
.requireFluid()
.requirePlasma()
.requireTool()
```


# Stone Types
Stone types will create other types of ores. To start add these imports.
```zs
import mods.gregtech.StoneType;
import mods.gregtech.material.MaterialBuilder;
```
Now create a material that represents the stone. We are going to use Erebus umberstone. (You can use existing materials)
```zs
val erebusStone = MaterialBuilder(32000, "umberstone")
    .dust(1)
    .build();
```
Note: The material MUST have dust, ingot, or gem property!\
Now we create a helper string that defines the block state.
```zs
val blockState = "erebus:umberstone:type=umberstone";
```
`erebus:umberstone` is the block id. After that you can add properties that define the block states (use multiple with `,`).\
Finally create the stone type.
```zs
StoneType.create(16, "umberstone", "oreUmberstone", erebusStone, blockState);
```
Parameters:
* `16` - is the numerical id. GTCEu adds from 0 - 11. I recommend to start at 16. (Starting at higher values will cause issues)
* `"umberstone"` - the name of the stone type. Can be pretty much anything
* `"oreUmberstone"` - is the name of the ore prefix that will be created automatically.
* `erebusStone` - is the stone material we created earlier
* `blockState` - is the block state string we created earlier
* Optional - `IBlockStateMatcher` defines what blocks this type can replace in generation. (By default only replaces the Stone types block state)
* Optional boolean - defines if a item for the ore should be generated. (Default is false)
```zs
```