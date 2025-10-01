Actor Value Generator is an SKSE plugin designed to allow mod authors to create additional actor values, or extra values to apply within an skyrim plugin or manipulate via script or SKSE plugin.

To get started, you'll need to have an understanding of [toml](https://toml.io/en/v1.0.0), its syntax, and its terminology as I'll be referencing it at times within this documentation. Lastly you'll need [LexiconSKSE](https://www.nexusmods.com/skyrimspecialedition/mods/153176). I'll only make loose references to some terms from it but largely you can get by without an in depth knowledge of it. (Still where relevant address the documentation <~No documentation exists yet>.)
you'll need to have LexiconSKSE <~>Nexus link.

...

Quick start

To create a config, create a toml file within "SKSE/Lexicon/Resources/ActorValueGenerator" with "_AVG" as the suffix to its name. (Ex. Example_AVG.toml).

To create an extra value, create a table with the name of the actor value you desire. It must have a key named "type" that has a valid type of extra value. The ones that act like regular actor values are Adaptive, but if your use case does not require much manipulating or is player exclusive please consider using Functional or Exclusive extra values. <~> Link to each of those in reference.

And the actor value is created now! However while this works well enough operating within an skse plugin or a script, getting it to work in an es plugin is a different story. <~> I would link to aliases to get a better picture of why.
The easiest way to do this is to have a key named "alias" with a value of a string that is set to whatever actor value we want to serve as the default value that this extra value replaces. Then, we have a key called "plugins" with a value of either a string or an array of strings which would change all uses of a given actor value in the given plugins

<~> Show screenshots of this I would say

Ex. -------------------------------

[MyValue]
type = "Exclusive"
alias = "Variable01"
plugins = [ "MyPlugin1.esp", "MyPlugin2.esp", "MyPlugin3.esp" ]

-------------------------------------

And with that your extra value is set up to work on MyPlugin1.esp, MyPlugin1.esp, and MyPlugin1.esp if a form uses Variable01. 