> Q: Extra values? I thought they were called actor values, what's the difference?

A: For the average user it's best to think of these as regular actor values but under the hood they are quite different. The actor values in the base game are hard coded entries, with each actor value having a defined place or index within where actor values are stored. Because of this and the way that created extra values can be loaded out of order between saves, the technical distinction for them is extra value.


> Q: What are aliases and why use them?

While it would be rather nice to just have CK or xEdit integration out of the gate with loading one's extra values due to actor values having a defined place at compile time and extra values having their given space determined at runtime, it would be impossible to store the index that would represent an extra value.

To get around this, a value serves as an alias. An unused value assigned to a plugin, or aliased by some other means, will be replaced when all configurations and form data loads, correctly pointing to a created extra value.


> Q: What's a formula?

A: Formerly this may have been called a routine/coroutine (I'll be honest it's been so long since that was the terminology it's gone by I've forgotten how it goes). Now, a formula is a function that's created and managed by LexiconSKSE, and will have their own parameters associated with each. To identify its use within this documentation note the following "[`foo(bar)`]", the key's name will be followed by a function call like syntax where in this case foo is the return type and bar is the parameter type. The value they take are strings, but each may have a different return or parameter type, however they will always be targeting an actor (that is to say that `this` or `self` is the actor it's running on) unless explicitly stated otherwise.  



> Q: Lexicon wasn't a requirement before, why is it now?

A: As mentioned above, Lexicon is a new requirement in 2.0 that was previously integrated in AVG. If you are looking for documentation about syntax, specific terminology related to functions, or rules about how those scripts work they have been moved to documentation respective to Lexicon (if it exists at this moment).


> Q: The location of the avg files are different and some rules aren't mentioned, what gives?

A: When looking at other projects that utilize AVG you may notice the file locations aren't the same file locations specified in this documentation. Prior to AVG 2.0, Lexicon wasn't a dependency, rather it was a part of AVG. Though it was made for lexicon it developed separately for a very long time before it became reintegrated back into its code for the 2.0 version. During that process many new features as well as new rules rules were established that would cause issues if older configuration, so to remedy this, all files stored within `Data/SKSE/Plugins/ActorValueData` are considered legacy files and are processed some what differently. 

For more information on this go to TODO MAKE LEGACY LINK