# Welcome to the Gempire Addon Base wiki!

**Use this to create your own gempire addons!**

A test gem, gem item, and one of each ability Type have been made for you with full description on what everything does. There is more information on this wiki for more advanced topics, and a walkthrough of how everything works.

## Gems
It is important to note that Gems, and their items are different things and are registered separately, this topic will cover the gem entities.

### Goals
This method is where you set different ai's and their priorities to a gem. The lower the priority number is, the more important it is. For example, something with a priority of 1 will overwrite something with a priority of 2 and will run instead.

### Scale
Typically, the baseXScale(), baseYScale(), and baseZScale() methods should be left as 1, but if you want to distort your model, these should be editted to match.

### Markings
Markings are defined by the hasMarkings() method, you can use a number of factors to determine this, for example, the gems skin colour being white, or 0, `return this.getSkinColorVariant() == 0` would set the gem to have markings if its skin colour is white.
If you wanted your gem to have markings when it was white, or when it was orange, you would use an _or_ (`||`) statement, `return this.getSkinColorVariant() == 0 || this.getSkinColorVariant() == 1`, so it will return true if the skin colour is orange, or it is white