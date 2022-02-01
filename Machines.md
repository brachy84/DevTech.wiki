DevTech allows you to create machines, generators, steam machines and steam generators (aka boiler).\
To start you'll probably want these imports
```zs
import mods.gregtech.machine.MachineBuilder;
import mods.gregtech.recipe.RecipeMapBuilder;
import mods.gregtech.recipe.RecipeMaps;
import mods.gregtech.recipe.RecipeMap;
```
Everything that you can define for a machine is based on a `MachineBuilder` object.\
Start at 32000 for id in ct.\
The base name should bot contain any `:` or tier postfixes like `.lv`. Those will get added automatically.\

```zs
MachineBuilder.create(int id, String baseName)
MachineBuilder.create(32000, "assembler")
```
### Set the recipe map (Required!)
Unfortunatly you can not use the brackethandler here. Later we will create custom recipe maps which you can also use.
```zs
.setRecipeMap(RecipeMap recipeMap)
.setRecipeMap(RecipeMaps.ASSEMBLER_RECIPES)
```
### Set the renderer (Required!)
There are 3 methods to get set a renderer. The base renderer is always defined by the tier.\
1. Method: Use the base path of existing renderers. [Here](https://github.com/GregTechCEu/GregTech/blob/aba7d2e34134cb05364f4cd20f9242384a48219b/src/main/java/gregtech/client/renderer/texture/Textures.java#L83) are predefined renderers from GregTech 
2. Method: Create your own renderer. First import `mods.gregtech.machine.Renderer`.
Then you call `Renderer.create(String basePath, String... faces)`. If the base path is `machines/awesome_machine`, then you should put the textures at `assets/gregtech/textures/blocks/machines/awesome_machine`. The faces define on what faces you want an overlay. In the example you can find all valid faces. Short forms (`f, t, bo, ba, s`) are also valid.\
3. Method: Use a renderer from MBT (Multiblocktweaker).
I will not explain here how to do that.
```zs
.setRenderer(String rendererBasePath)
.setRenderer("machines/assembler")

.setRenderer(MachineRenderer machineRenderer)
.setRenderer(Renderer.create("machines/awesome_machine", "front", "top", "bottom", "back", "side"))

.setRenderer(ICubeRenderer cubeRenderer) // ICubeRenderer is from MBT
```
### Adding tiers (Optional)
You will want to add some tiers for your machine or else there will be nothing to register.\
Min valid is 0 (ULV) and max is 14 (MAX). Both examples do the same thing here: They add tiers from 1 (LV) to 4 (EV).\
We will get to steam machines later.
```zs
.addTier(int... tier)
.addTier(1, 2, 3, 4)

.addTierRange(int minTier, int maxTier)
.addTierRange(1, 4)
```
### Set generator/machine
Maybe you want your machine to be a generator, then use one of the self explainaratory line.
The machine is by default set to `machine`, so you'll probably never need the second method.\
Mote: For steam machines, generator means boiler.
```zs
.setGenerator()

.setMachine()
```


```zs
```