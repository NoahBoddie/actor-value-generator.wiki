# Overview

With the advent of version 2.0 many changes were made to the file structure, but also to features that while are ported remain unsupported. To remedy this, anything that adheres to the old file structure will have a special ruleset that will allow it to use this feature. Please note that these legacy features remain **unsupported**, and the ability to use this is to prevent invalidating existing projects that use this one.


## Properties

Formerly when Lexicon was still a part of AVG, what are now just global variables were known as properties. Objects could only be forms and there weren't any types, and there was no distinction between integers and floats. Instead they would simply be referred to as numbers, and would be represented by a 32 bit floating number. Now, Lexicon handles this feature in it's entirety, and when attempting to create a property outside of legacy spaces it will present an error that legacy features are not allowed for newer configs.

Instead to make a property, TODO:Blay blah blah make a script need to describe how to do that later, and to parse information about existing legacy properties please refer to the old readme<\~>.



## Routine

Routines, much like properties, have had their functionalities entirely moved into Lexicon. They shared the same issues that properties had, and only had one return type. 

Instead, to make a routine TODO: refer to making a script and then making a function. To parse information about legacy routines, please refer to the old readme<\~>