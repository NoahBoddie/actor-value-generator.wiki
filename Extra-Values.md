# Overview

Extra values are actor values created by Actor Value Generator. They can be accessed from within skyrim plugins, in other skse plugins, as well as papyrus scripts. Roughly anything that engages with actor values through the enum value or by string will be able to work with them out of the box.

To create an extra value, it's required that you create a table with its desired name.

Ex.
```toml
[MyValue]
type = "Adaptive"
```

### Fields
The following are fields that are used for all extra values. Required fields are in **bold**, while conditionally required fields and their conditions are in _italiacs_.  


- **type**[`string`] - The designated type of the extra value.  
- plugins[`array of strings`] - The plugins you'd like to apply this extra value to. By default it's applied to no plugins.  
- _**alias**_[`string`] - The primary and default actor value you'd like to override when applied either directly through plugins, or through an include list <~> make link. _Required only if plugins is declared_
- skill[`bool`] - A true or false whether this can be used in a skillful setting. If true it can be used where skills are queried, but is unable to be used where skill advances are expected. If used normal skill settings cannot be used on an adaptive skill. Defaults to false.  

# Adaptive Values
Adaptive values are the closest to regular actor values as extra values can get. They can of course be set, decremented and incremented, have formulas for regeneration or default values, as well as have skill data. Each actor is given their storage of adaptive values that are created when its base or modifier values are set, or if a qualifying get function demands permanent data to be stored.

## Regen
By default, adaptive values do not regenerate, so all settings are optional from that point of view. The ones marked required are only required if some regen settings are enabled.

- **regen.rate**[`float()`] - controls by how much one recovers this actor value by per update.  
- regen.delay[`float()`] - The formula that controls how long it takes for this extra value to begin recovering after taking damage. By default it's 0.  
- regen.fixed[`bool`] - A boolean that determines if the rate given is a fixed regeneration rate, or a percent of the extra values maximum value (base value + temporary and permanent modifiers, excluding damage). By default is SOMETHING I FORGET.

## Default
Default values control the base value of the extra value when it hasn't been directly set, and in some cases, overrides the ability to directly set a base value. By default, extra values have no default and thus start at the same value as most normal actor values, 0. Similar to before, from this point of view all settings are optional, and if marked required are only necessary when using default values.    

- **default.formula**[`float()`] - Determines the default value of the extra value.
- default.type[`string`] - Determines to what degree the default value remains equal to the formula. The setting are  
  - Implicit - The base value is equal to the formula only on creation, setting the value to the result of it. By default the default type is implicit
  - Explicit - The base value is equal to the formula as long as it hasn't been set to a different value
  - Constant - The base value is always equal to the formula, even if it is manually set.

## Skill
Skill settings control how the extra value experiences skill increases and if it can advance or not. Both skill and all settings in of themselves are optional, but at least one is needs to be present. It shares many settings with regular actor value infos in relation to handling skill boosts, so if you're familiar with those it's quite similar. If not, more info on it here:
https://en.uesp.net/wiki/Skyrim:Leveling

- skill.useMult[`float`] -  Multiplies skill xp by this value when incrementing skill. Defaults to 1.  
- skill.useOffset[`float`] - Adds this value to skill xp when incrementing the skill. Defaults  to 0.  
- skill.improveMult[`float`] - Multiplies  how much xp it takes to level the skill. Defaults to 1.  
- skill.improveOffset[`float`] - Adds this value to how much xp it takes  to level the skill. Defaults to 0.  
- skill.increment[`float`] - Controls by how much a skill increments when it levels up. Defaults to 1.  
- skill.grantsXP[`float`] - Controls if the given skill will contribute to character level xp or not. Defaults to true.  


# Functional Values
Functional values are extra values that don't exist relative to an acttor,, instead getting and setting their values are purely handled via formulas. Similar to real actor values, functional values have 4  different values that make up their whole. The base value, the permanent value, the temporary value, and the damage value. Largely, the temporary and permanent values are interchangable. The specific value for each section can be controllled by having the get/set followed by the name of the value.

Ex. 
```toml
#The below would make the damage count of the extra value equal to that of how much gold the npc was carrying.
[MyValue]
type = "Functional"
get.damage = "GetItemCount(gold)"
```

- get[`float(int)`] - get formulas determine the result of the functional value when queried. Parameters are:  
  - modFlags[`int`] - The integer value that represents which modifier is currently being processed

- set[`float(Actor, float, float, string)`]- get formulas determine the result of the functional value when queried. Parameters are:  
  - cause[`Actor`] -  The actor responsible for the change. Only used in the case of damage
  - from[`float`] - what the value is coming from
  - to[`float`] - what the value is being set to
  - modifier[`string`] - What actor value modifier is being used

- restrictions[`bool`]- Determines if it should use access restrictions or not. Defaults to true. *See Include Restrictions for more information.

 \* Additional keys for get/set are:  
  - get/set - Simply setting the get/set will set the base formula, leaving the rest empty
  - get/set.modifier - Assigns the same formula to the temporary and permanent slots of the get/set modifier.
  - get/set.all - uses the same formula for all modifiers of the get/set modifiers  




# Exclusive Values
Exclusive extra values are extra values with traits of both adaptive and functional values. On the player they serve as adaptive values, while on npcs will serve as functional ones. This would be best for situations where a desired extra value only has some input on the player and otherwise, other NPCs aren't within consideration. To this end it shares all settings between both adaptive and functional values



**Remember to provide examples of each.
**I'd like 2 different additives for the get/set members, this being modifier and all. These will apply a copy of the get formula to the all things that are applicable. So modifier would apply the rules to both the temporary and permanent, while all would apply it to ever single modifier
**I'd like to provide an int for get functions and a string for set functions to be able to pass on their values.

