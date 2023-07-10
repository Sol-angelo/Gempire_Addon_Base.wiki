# Welcome to the Gempire Addon Base wiki!

**Use this to create your own gempire addons!**

A test gem, gem item, and one of each ability type have been made for you with full description on what everything does. There is more information on this wiki for more advanced topics, and a walkthrough of how everything works.

## Setup
After you have setup a basic gradle workspace, gempire needs to be added as a dependency. There are currently 2 different ways to do this, by, manually adding the jar file, or by having the workspace pull it off curseforge itself. The curseforge method is typically cleaner and easier to do, however, it doesnt work for version that have not been released to curseforge, such as release candidates. 
Both then require you to add information to the `mods.toml` file.

Due to gempire having dependencies of its own, you then need to add them as dependencies for gempire to run. You should always use the curseforge method for this.

### Curseforge Method
This method requires two things to be added to the `build.gradle` file, the repository source, and the dependency itself.
The repository source is `cursemaven`, and is added to the second `repositories` section of the `build.gradle` file. The line that is needed is: `maven {url 'https://www.cursemaven.com'}`.
The dependency itself pulls from this, and requires 2 lines in the second dependencies section of the `build.gradle` file, after the minecraft dependency. This requires gempires project id, and file id, which are found on curseforge. The project id stays the same between versions and is `427613`, the file id is found in the url of the curseforge page. On the curseforge page, click on the file you want to bring up that versions page, then there should be a number at the end indicating the file id. For example, in the 2.0.2 download link, `https://www.curseforge.com/minecraft/mc-mods/gempire/files/4500339`, `4500339` is the file id. An example of the dependencies added is,
`compileOnly fg.deobf("curse.maven:gempire-427613:{file id}")`
`runtimeOnly fg.deobf("curse.maven:gempire-427613:{file id}")`
where {file id} is replaced by the file id.

For other mods, such as geckolib, patchouli, and jei, add the following lines.
Repository sources: 
`maven { url 'https://maven.blamejared.com' }`, 
`maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }`, 
`maven {
        name = "Progwml6 maven"
        url = "https://dvs1.progwml6.com/files/maven/"
    }`, 
    `maven {
        name = "ModMaven"
        url = "https://modmaven.dev"
    }`

Dependencies
These should be added under the gempire dependency, the versions are the version names listed on curseforge.
`runtimeOnly(fg.deobf("mezz.jei:jei-1.19.4-forge:13.1.0.15"))`, 
`compileOnly fg.deobf("vazkii.patchouli:Patchouli:1.19.4-79-FORGE:api")`, 
`runtimeOnly fg.deobf("vazkii.patchouli:Patchouli:1.19.4-79-FORGE")`, 
`implementation fg.deobf('software.bernie.geckolib:geckolib-forge-1.19.4:4.2')`, 

### Manual Method
For the manual method, you still need to define a repository source and a dependency.
First, create a folder named repositories in your project, directly under the project folder, not in somewhere like `src`, `gradle`, etc. Then place the jar file in that folder.
After that, add this line to the second repositories section in your `build.gradle`:
`flatDir { dirs 'repositories' }`
this defines the repositories folder as a place your mod can search for dependencies.
Then, in the second dependencies section of your `build.gradle`, add this line:
implementation fg.deobf("blank:{file name}:{file name}.jar")
where `{file name}` is replaced by the name of the file.
You then need to register gempire as a library for your mod. In IntelliJ, click on `File -> Project Structure -> Project Settings -> Libraries`, then click on the `+` icon and click `Java`, then select the gempire jar, select all of the modules, then add it. It will be called the file name. Change the name to `Gradle: blank:{file name}:{file name}.jar` where `{file name}` is the name of the file. Click Apply, then Ok, and refresh gradle.

### Mods.toml
The mods.toml file, located in the resources -> META-INF folder, defines a lot about your mod, such as the version, description, logo, and dependencies. To add gempire as a dependency, add this to your mods.toml file.
`[[dependencies.exampleaddon]]
modId="gempire"
mandatory=true
versionRange="[1.19,)"
ordering="AFTER"
side="BOTH"`,
where exampleaddon is your modid.

## Gems
It is important to note that Gems, and their items are different things and are registered separately, this topic will cover the gem entities.

To make a gem that comes in multiple colours, extend EntityVaryingGem, otherwise, for single colour gems, extend EntityGem, EntityStarterGem is used for pebbles, shales, micas, and nacres, so if you want a gem similar, you can extend EntityStarterGem. AbstractQuartz is extended by Jaspers, Agates, and Quartzes as it provides data that they all share, if you want a gem similar, you can extend AbstractQuartz.

### Goals
This method is where you set different ai's and their priorities to a gem. The lower the priority number is, the more important it is. For example, something with a priority of 1 will overwrite something with a priority of 2 and will run instead.

### Scale
Typically, the `baseXScale()`, `baseYScale()`, and `baseZScale()` methods should be left as 1, but if you want to distort your model, these should be edited to match. These are used by a gem to distort the model further when it is off-color or perfect.

### Instrument
the getInstrument() method returns a sound event that is played when a gem is interacted with, for example `return SoundEvents.NOTE_BLOCK_PLING.get()`

### Markings
Markings are defined by the `hasMarkings()` method, you can use a number of factors to determine this, for example, the gems skin colour being white, or 0, `return this.getSkinColorVariant() == 0` would set the gem to have markings if its skin colour is white.
If you wanted your gem to have markings when it was white, or when it was orange, you would use an _or_ (`||`) statement, `return this.getSkinColorVariant() == 0 || this.getSkinColorVariant() == 1`, and it will return true if the skin colour is orange, or it is white.

`maxMarkings` and `maxMarkings2` determine how many marking variants a gem has.

### Skin, Outfits, Insignias, Visors, & Hair
The `generateSkinVariant()`, `generateRebelInsigniaVariant()`, `generateHairVariant()`, `generateOutfitVariant()`, `generateInsigniaVariant()`, and `generateVisorVariant()` methods are used to define if a gems texture should change depending on variables, for example, gem placement, `return this.getGemPlacement() == 11 ? 11 : 0;` will check if the gem placement is 11, and if so, change the texture variant to 11. This can also use _and_ (`&&`) and _or_ (`||`) statements for multiple different deciding factors.

Insignia and outfit variants are generally the same number, so in the `generateInsigniaVariant()` method it typically returns the outfit variant, and the `generateRebelInsigniaVariant()` typically returns the rebel outfit variant.

The `generateInsigniaColor()`, and `generateOutfitColor()` methods are used to determine what color a gem's outfit and insignia are upon spawn.

### Wings
A few things have to be added for your gem to have wings. Your gem will need a WingLayer in their renderer, as well as a few other methods, for example, `hasWings()`, should return true. The `requiresHydrationToFly()` method indicates whether your gem should lose its wings in the nether. `generateWingVariant()` should also be overriden and used the same way as `generateHairVariant()`, or `generateOutfitVariant()`. Your gem will now need to have a wing palette, (named `wing.png`), and different wing textures for each variant. 

### Gem Placements
The `gemPlacements()` method takes in a list of objects defined by the GemPlacements Class, each one represents an integer that is used to get the correct texture for the gem placement, for example `new GemPlacements[]{GemPlacements.TOP_OF_HEAD, GemPlacements.BACK};` would have a gem that can have gems on its head or its back

### Emotional Threshold & Emotion
Emotional threshold controls how far you can push a gem before (if it has an outburst ability) it has an emotional outburst, for example, rubies is 5, whereas sapphires is 10.

The `isEmotional()` method determines whether a gem will have outbursts.

### Gem Ability Lists
Actual abilities will be discussed further down.
There are two lists within a gem, the `possibleAbilities()` list and the `definiteAbilities()` list

A gem is guaranteed to have the abilities on `definiteAbilities()` with a predetermined chance of getting each of the `possibleAbilities()`, defined in that Ability's class (the `weight`)

For example, sapphire's `definiteAbilities()`, `ArrayList<Ability> arrayList = new ArrayList<>();
        arrayList.add(new AbilityCryokinesis());
        arrayList.add(new AbilityLuck());
        return arrayList;` meaning she will always have cryokinesis and luck.

Note if a gem doesn't have enough ability slots for definite abilities, it will take however many it can, from the start of the list to the bottom of the list, not randomly.

### Focus
Focus is used for certain types of abilities to determine how often a gem completes a task. `baseFocus()` is what is used to determine this, the higher it is, the less focused a gem is, for example, agates have a `baseFocus` of 1, whereas rubies have a `baseFocus` of 7

### Hardness
Hardness is the amount of extra damage required to crack or shatter a gem, for example, quartzes have a hardness of 7 and therefore you have to deal 7 extra damage to have a chance of cracking or shattering them.

### Exit Hole Size
the `exitHoleSize()` method defines how many blocks tall the gem's exit hole should be, if a gem can not be injected, return 0;

### Non Varying Gem Specific Methods
The `getColor()` method is used to determine the color of the shards that drop from a gem when shattered, for example, returning 0 would produce white shards.

### EntityVaryingGem Specific Methods
The `NeglectedColors()` method defines what colours your gem does not come in, for example, spodumes is `return new int[]{0,2,3,5,6,7,8,9,12,14,15,16,17};` as it only comes in the 4 colours not listed there, 16 and 17 are for prismatic gems.

The `NameFromColor()` method defines what each gem is called depending on the colour, for example, spodumes is 
`switch(i){
            case 4:
                return "triphane";
            case 10:
                return "kunzite";
            case 11:
                return "blue_spodumene";
            case 13:
                return "hiddenite";
            default:
                return "spodumene";
        }`.

The `HasSkinColorVariant()` method should be set to true if your gem is an EntityVaryingGem.

### Registry
Gems should be registered as normal entities, and then, in a new method in your `ModEntities` class, `setAddonGems()`, add `AddonHandler.ENTITY_ADDON_ENTITY_REGISTRIES.put("test", ModEntities.class);` for each gem, where `"test"` is the gems name, and `ModEntities.class` is the entity registry class. You will also need to add `AddonHandler.ADDON_ENTITY_REGISTRIES.put("modid", ModEntities.class);`, where `modid` is your mod id and `ModEntities.class` is the entity registry class.

## Gem Items
Gem items in gempire require 2 things, a registry, and a model registry. 

### Registry
The registry of gem items works the same way as normal items, using a deferred registry and a registry object, but instead of a `new Item`, we create a `new ItemGem`, it takes in `new Item.Properties()`, then, it then takes in a String ID, which should be your mod id. This is used to determine what gems are from gempire and which aren't, so that addon gem items work properly.

### Item Models
Gem item models are structured differently to normal item models. For each gem, 4 different item model classes are made. The normal one, the cracked one, the sludged one, and the perfect one. For these to function properly, you need a `ModItemProperties` class  with an `addCustomItemProperties()` method that is called from the `doSetup()` event in your `ModClientEvents` class. In the `addCustomItemProperties()` method you can use gempire's makeGem() method to register the layers for your item, for example, `makeGem(ModItems.AQUAMARINE_GEM.get());`.

For the actual item models, it is recommended that you copy the item models either made by gempire, or in this repository. For different sludged, cracked, or perfect variants, you can simply point to different textures in those files.

## Abilities
Abilities are created by extending the Ability class. You will then need to pass in two integers into its constructor, the weight and id. It is highly recommended you use a different hundreds unit for your addon so that there wont be any compat issues with other addons. For example, gempires abilities ids are 0-100.

All abilities have certain objects and methods that are always there, such as `holder` (the gem that holds the ability), however, different types of abilities have different objects and methods.
There are currently 11 ability types in gempire, each for a different purpose, when making an ability, you can implement one or more different ability type depending on what your ability does.

### Area Abilities
Area abilities allow you to run methods for entities nearby, for example, Stern. To create an area ability, implement IAreaAbility.

IAreaAbility has 1 method that you are required to add to your ability class, this is:
`AOeffect()`, determines what happens to nearby entities.

### Attribute Abilities
Attribute abilities allow you to edit a gem's typical attributes, such as speed, or attack damage, for example, Beefcake. To create an attribute ability, implement IAttributeAbility.

IAttributeAbility has 2 methods that you are required to add to your ability class, these are:
`attribute()`, the attribute your ability changes.
`baseValue()`, the amount it changes the attribute by.

### Crafting Abilities
Crafting abilities allow you to give a gem an item, and they will transform it into a new one, for example, Designer. To create a crafting ability, implement ICraftingAbility.

ICraftingAbility has 2 methods that you are required to add to your ability class, these are:
`recipeAmount()`, states the amount of recipes this ability adds to your gem.
`setup()`, where the input and outputs for each recipe are defined, inputs are added to the `input` list, and outputs are added to the `output` list. The order they are added is what recipe number they are, so the first input added will produce the first output added.

### Effect Abilities
Effect abilities apply an effect to entities in an area, for example, Luck. To create an effect ability, implement IEffectAbility.

IEffectAbility has 4 methods that you are required to add to your ability class, these are:
`effect()`, if the ability only applies one effect, the effect the ability applies, otherwise returns null.
`applicableEntities()`, determines what entities the effect is applied to, for example: `return new Class[]{Player.class};`
`hasMultipleEffects()`, determines if the ability applies more than one effect.
`effects()`, if the ability applies more than one effect, the effects the ability applies, otherwise returns null.

### Emotional Abilities
Emotional abilities determine what happens when a gem has an emotional outburst, for example, Pyrokinesis. To create an emotional ability, implement IEmotionalAbility.

IEmotionalAbility has 1 method that you are required to add to your ability class, this is:
`outburst()`, determines what happens upon an outburst.

### Idle Abilities
Idle abilities are run constantly, for example, Torch Bearer. To create an idle ability, implement IIdleAbility.

IIdleAbility has 1 method that you are required to add to your ability class, this is:
`execute()`, determines when the ability is run and what happens.

### Melee Abilities
Melee abilities run a method when a gem attacks an entity, for example, Lootmaster. To create a melee ability, implement IMeleeAbility.

IMeleeAbility has 1 method that you are required to add to your ability class, this is:
`fight()`, determines what happens when the gem attacks an entity.

### Ranged Abilities
Ranged abilities run a method when a gem fires a projectile at an entity, for example, Archer. To create a ranged ability, implement IRangedAbility.

IRangedAbility has 1 method that you are required to add to your ability class, this is:
`attack()`, determines what happens when the gem attacks an entity.

### Target Abilities
Target Abilities summon blocks occasionally, for example, Cryokinesis. To create a target ability, implement ITargetAbility.

ITargetAbility has 2 methods that you are required to add to your ability class, these are:
`blockToSummon()`, this takes in the blockState that is being summoned by your ability.
`chanceToSummon()`, this determines how often the block is summoned, it is usually effected by the focus of the gem, such as in Cryokinesis: `return this.holder.isFocused() ? 1 : this.holder.focusLevel;`.

### Task Abilities
Task abilities add goals to the gem, for example, Guard. To create a task ability, implement ITaskAbility.

ITaskAbility has 2 methods that you are required to add to your ability class, these are:
`goal()`, this is the goal you are adding to the entity.
`targetTask()`, this determines whether the goal changes what is being attacked, or if it is a normal goal, for example AcidicSaliva returns true, and Guard returns false.

### Violent Abilities
Violent abilities are used as a marker to determine utility vs attack abilities. To create a violent ability, implement IViolentAbility.

IViolentAbility has no methods that you are required to add to your ability class.

### Registry
To register an ability, it needs to be added to the `abilities` list, located in gempire's `ModAbilities` class. Make a new method in your `ModAbilities` class that adds your ability to that list (`abilities.add(new AbilityZilch());` for example) and run that method in the `FMLCommonSetupEvent` event in your addon's main class.

## Injection & Cruxes
There are two things that need to be registered for your gem to be injectable, the cruxes, and the lists.

### Cruxes
For each gem, you need to create a new `GemConditions` method that returns the cruxes for your gem. `return new GemConditions(gemCruxes, essences, primer, gemTemperatureMin, gemTemperatureMax, rarity);`. All of these are defined in the method, for example, `float gemTemperatureMin = 0.7f;
        float gemTemperatureMax = 2f;
        Item primer = Items.BLAZE_ROD;
        String essences = "yellow-white";`, is what jasper uses to define its primer, essences, and temperature. Then to add block cruxes, you create an ArrayList of cruxes, `ArrayList<Crux> gemCruxes = new ArrayList<>();`, and add new cruxes to it.

Each crux takes in a block, a weight, a type, and a min and max temperature. the weight, is how effective the crux is at making that specific gem, the higher it is, the more likely that gem is to be injected. However it is recommended you keep between 1 and 16, where 1 is the weight of stone. The type, is a value determined in the `CruxType` enum, currently, these are not used anywhere else, as they currently don't have any planned uses. There are 4 different types, `MINERAL`, which is for things like ores, `ORGANIC`, which is for things like logs, `INORGANIC`, which is for things like magma blocks, ice, or stone, and `OTHER`, which is for anything that doesn't fit in any other categories, such as things like bookshelves. The min and max temperature should just use `gemTemperatureMin`, and `gemTemperatureMax`.

These cruxes are then put in a method in `ModEntities` called `registerCruxes()` that is called from the `setup()` event in your addons main class. Each set of gem conditions and a string are put into a hashmap called `CRUXTOGEM`, for example, `ModEntities.CRUXTOGEM.put("ruby", ModCruxes.RUBY_CONDITIONS());`, make sure you are adding it to gempire's `CRUXTOGEM` and not one you made in your `ModEntities` class

### Lists
The lists are what determine what dimensions, and tiers, a gem requires to be injected. The lists are also defined in the `registerCruxes()` method, where strings (the name) are added to ArrayLists. There are 6 different ArrayLists currently in gempire. `POSSIBLE_GEMS_TIER_1`, `POSSIBLE_GEMS_TIER_2`, `NETHER_POSSIBLE_GEMS_TIER_1`, `NETHER_POSSIBLE_GEMS_TIER_2`, `END_POSSIBLE_GEMS_TIER_1`, and `END_POSSIBLE_GEMS_TIER_2`. The `POSSIBLE_GEMS_TIER_1`, and `POSSIBLE_GEMS_TIER_2` lists define what gems can be created in any dimension other than the nether and end. To add your gems to these lists, `GemFormation.POSSIBLE_GEMS_TIER_1.add("ruby");` for example.