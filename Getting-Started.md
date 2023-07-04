# Welcome to the Gempire Addon Base wiki!

**Use this to create your own gempire addons!**

A test gem, gem item, and one of each ability Type have been made for you with full description on what everything does. There is more information on this wiki for more advanced topics, and a walkthrough of how everything works.

## Gems
It is important to note that Gems, and their items are different things and are registered separately, this topic will cover the gem entities.

To make a gem that comes in multiple colours, extend EntityVaryingGem, otherwise, for single colour gems, extend EntityGem, EntityStartGem is used for pebbles, shales, micas, and nacres, so you can extend that if you want a gem similar. AbstractQuartz is extended by Jaspers, Agates, and Quartzes as it provides a data that they all have in common, if you want a gem similar, you can extend AbstractQuartz.

### Goals
This method is where you set different ai's and their priorities to a gem. The lower the priority number is, the more important it is. For example, something with a priority of 1 will overwrite something with a priority of 2 and will run instead.

### Scale
Typically, the `baseXScale()`, `baseYScale()`, and `baseZScale()` methods should be left as 1, but if you want to distort your model, these should be edited to match.

### Markings
Markings are defined by the `hasMarkings()` method, you can use a number of factors to determine this, for example, the gems skin colour being white, or 0, `return this.getSkinColorVariant() == 0` would set the gem to have markings if its skin colour is white.
If you wanted your gem to have markings when it was white, or when it was orange, you would use an _or_ (`||`) statement, `return this.getSkinColorVariant() == 0 || this.getSkinColorVariant() == 1`, and it will return true if the skin colour is orange, or it is white.

`maxMarkings` and `maxMarkings2` determine how many marking variants a gem has.

### Skin, Outfits, Insignias, Visors, & Hair
The `generateSkinVariant()`, `generateRebelInsigniaVariant()`, `generateHairVariant()`, `generateOutfitVariant()`, `generateInsigniaVariant()`, and `generateVisorVariant()` methods are used to define if a gems texture should change depending on variables, for example, gem placement, `return this.getGemPlacement() == 11 ? 11 : 0;` will check if the gem placement is 11, and if so, change the texture variant to 11. This can also use _and_ (`&&`) and _or_ (`||`) statements for multiple different deciding factors.

Insignia and outfit variants are generally the same number, so in the `generateInsigniaVariant()` method it typically returns the outfit variant, and the `generateRebelInsigniaVariant()` returns the rebel outfit variant.

The `generateInsigniaColor()`, and `generateOutfitColor()` methods are used to determine what color a gem's outfit and insignia are upon spawn.

### Gem Placements
The gemPlacements method takes in a list of objects defined by the GemPlacements Class, each one represents an integer that is used to get the correct texture for the gem placement, for example `new GemPlacements[]{GemPlacements.TOP_OF_HEAD, GemPlacements.BACK};` would have a gem that can have gems on its head or its back

### Emotional Threshold & Emotion
Emotional threshold controls how far you can push a gem before (if it has an outburst ability) it has an emotional outburst, for example, rubies is 5, whereas sapphires is 10.

The `isEmotional()` method determines whether a gem will have outbursts.

### Gem Ability Lists
Actual abilities will be discussed further down
There are two lists within a gem, the `possibleAbilities()` list and the `definiteAbilities()` list

A gem is gaurranteed to have the abilities on `definiteAbilities()` with a predetermined chance or getting each of the `possibleAbilities()`, defined in the Abilities class (the `weight`)

For example, sapphire's `definiteAbilities()` returns this, `return new Abilities[]{Abilities.CRYOKINESIS, Abilities.LUCK};` meaning she will always have cryokinesis and luck. 

Note if a gem doesnt have enough ability slots for definite abilities, it will take the however many it can, from the start of the list to the bottom of the list, not randomly.

### Focus
Focus is used for a few different types of abilities to determine how often a gem completes a task. `baseFocus` is what is used to determine this, the higher it is, the less focused a gem is, for example, agates have a baseFocus of 1, whereas rubies have a baseFocus of 7

### Hardness
Hardness is the amount of extra damage required to crack or shatter a gem, for example, quartzes have a hardness of 7 and therefore you have to deal 7 extra damage to have a chance of cracking or shattering them.

### Exit Hole Size
the `exitHoleSize()` method defines how many blocks tall the gem's exit hole should be, if a gem can not be injected, return 0;

### Non Varying Gem Specific Methods
The `getColor()` method is used to determine the color of the shards that drop from a gem when shattered, for example, returning 0 would produce white shards.

### EntityVaryingGem Specific Methods
The `NeglectedColors()` method defines what colours your gem does not come in, for example, spodumes is `return new int[]{
                0,2,3,5,6,7,8,9,12,14,15,16,17
        };` as it only comes in the 4 colours not listed there, 16 and 17 are for prismatic gems.

The `UsesUniqueNames()` method defines whether the `NameFromColor()` method should be used, or if the gems should just be called 'Pink Pearl', 'Blue Pearl' etc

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