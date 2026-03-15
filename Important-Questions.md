> Extra values? Not actor values?

For the average user it's best to think of these as regular actor values but under the hood they are quite different. The actor values in the base game are hard coded entries, with each actor value having a defined place or index within where actor values are stored. Because of this and the way that created extra values can be loaded out of order between saves, the technical distinction for them is extra value.


> Why aliases?


While it would be rather nice to just have CK or xEdit integration out of the gate with loading one's extra values due to actor values having a defined place at compile time and extra values having their given space determined at runtime, it would be impossible to store the index that would represent an extra value.
To get around this, a value serves as an alias. An unused value assigned to a plugin, or aliased by some other means, will be replaced when all configurations and form data loads, correctly pointing to a created extra value.

> What's a formula?


Formerly this may have been called a routine/coroutine (I'll be honest it's been so long since that was the terminology it's gone by I've forgotten how it goes). Now, a formula is a function that's created and managed by LexiconSKSE, and will have their own parameters associated with each. If you see a symbol structure akin  to "[`foo(bar)`]" as an expected toml value type, it's refering to a lexicon formula. The value they take are strings, but each may have a different return or parameter type, however they will always usually be targeting an actor (that is to say that "this" or "self" is the actor it's running on)