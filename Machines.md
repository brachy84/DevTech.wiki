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
NOTE: the tier gets added to the id! So bronze steam would be id + 1, steel steam -> id + 2, ULV -> id + 3...\
\
**This means you should reserve at least 15 (16 if you will use MAX) Ids for each machine.**
```zs
MachineBuilder.create(int id, String baseName)
MachineBuilder.create(32000, "assembler")
```
***
### Set the recipe map (Required!)
Unfortunatly you can not use the brackethandler here. Later we will create custom recipe maps which you can also use.
```zs
.setRecipeMap(RecipeMap recipeMap)
.setRecipeMap(RecipeMaps.ASSEMBLER_RECIPES)
```

***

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
### Set tank scaling function
This will determine the tank size of each fluid slot in the machine. The machine takes the tier (0-14) and returns the tank size in mB. By default the default function is applied.\
The example sets the tank size to 4000 for all tiers.
```zs
.setTankScalingFunction(ITankScalingFunction tankScalingFunction)
.setTankScalingFunction(function(tier as int) as int {
    return 4000;
})
```
## Steam machines
The following methods are only for steam machines/boilers.

### Add steam machines
Actualy every of the following machines will automatically add steam machines, but only with this method you can set them to bricked. If `bricked` is true, it will use the texture where the bottom half is bricked (purely visual). If `highPressure` is true, the machine will be a steel machine.
```zs
.addSteamTier(boolean highPressure)
.addSteamTier(false)

.addSteamTier(boolean highPressure, boolean bricked)
.addSteamTier(true, true)
```

### Set progress bar
Only for steam machines, as the progress bar is normally defined in the RecipeMap.
`boolean highPressure` defines for which tier you want to set the texture. String path is the path of the texture. Here the default progress bar is defined. Some bars should move in a different direction. You can define that with `MoveType` (import `mods.gregtech.machine.MoveType`). Valid values are `RIGHT`, `UP` and `DOWN`.\
If MBT is installed `String path` can be replaced with a `ITextureArea` object
```zs
.setProgressBar(boolean highPressure, String path)
.setProgressBar(false, "textures/gui/progress_bar/progress_bar_arrow_bronze.png")

.setProgressBar(boolean highPressure, String path, MoveType moveType)
.setProgressBar(false, "textures/gui/progress_bar/progress_bar_arrow_bronze.png", MoveType.RIGHT)
```
### Set steam conversion rate
Determines how much Steam equals 1 EU for this specific machine (only machine, not boiler).\
Default is `1.0`
```zs
.setSteamConversionRate(boolean highPressure, double conversionRate)
.setSteamConversionRate(true, 1.5)
```
### Set boiler values
Defines values for the steam behaviour.\
`steamOutput` = how much steam is outputet per 0.5 seconds (Default 240 for highPressure and 100 for normal)\
`coolDownInterval` = how long it will take until the boiler starts to cool down (Default 40 for highPressure and 45 for normal)\
`coolDownRate` = how fast the machine cools down (Default 1)
```zs
setBoilerValues(boolean highPressure, int steamOutput);
setBoilerValues(boolean highPressure, int steamOutput, int coolDownInterval);
setBoilerValues(boolean highPressure, int steamOutput, int coolDownInterval, int coolDownRate);
```
### Set steam tank size
Self eplainaratory
```zs
.setSteamTankSize(boolean highPressure, int tankSize)
.setSteamTankSize(false, 8000)
```
### Set slot overlays
Only for steam machines as normally they are defined by the recipe map.\
Defines a texture overlay for the slots. Look at the progress bar for help.\
If MBT is installed `String path` can be replaced with a `ITextureArea` object
```zs
.setSlotOverlay(boolean highPressure, String path, boolean isOutput);
.setSlotOverlay(boolean highPressure, String path, boolean isOutput, boolean isFluid);
.setSlotOverlay(boolean highPressure, String path, boolean isOutput, boolean isFluid, boolean isLast);
```
### Register
Finally build and register the machines.
```zs
.buildAndRegister()
```

# Examples
```zs
MachineBuilder.create(32000, "assembler")
    .setRecipeMap(RecipeMaps.ASSEMBLER_RECIPES)
    .setRenderer("machines/assembler")
    .addTier(0)
    .addSteamTier(false, true)
    .addSteamTier(true)
    .buildAndRegister();

// creating a recipe map here
val boilerRecipes as RecipeMap = RecipeMapBuilder.create("awesome_boiler")
    .setInputs(1, 1)
    /*.setOutputs(1)
    .setFluidInputs(1)
    .setFluidOutputs(1)
    .setHidden(false)
    .setDurationBar()*/
    .build();

MachineBuilder.create(32015, "awesome_boiler")
    .setRecipeMap(boilerRecipes)
    .setRenderer("generators/boiler/coal")
    .setGenerator()
    .addSteamTier(false, true)
    .addSteamTier(true)
    .buildAndRegister();
```