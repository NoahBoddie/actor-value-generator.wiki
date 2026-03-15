# Overview

Alias values are a term for an actor value that acts as a stand in for an extra value. While it would be rather nice to just have CK or xEdit integration out of the gate with loading one's extra values, due to actor values id being hard coded in the plugin and extra values having their given space determined at runtime, it would be impossible to store the id that would represent an extra value.  

To get around this unused value assigned to a plugin, or aliased by some other means, will be replaced when all configurations and form data loads, correctly pointing to a created extra value. These aliases can be applied in a number of ways. For each example, imagine that the following actor value has been created:

```toml
[FullResist]
type = "Adaptive"
default.formula = "100"
```

***

The kinds of aliases that one can use to apply actor values to forms as well as the order of priority of application (from least priority to most) are as follows:


- Per Plugin - The most common and most broad method of application, this applies a given alias directly to a plugin, and if this alias is being applied to a form in its source plugin, this change will be inherited. Note that this will make changes to all viable actor values

```toml
#In this example, all forms within "ExamplePlugin.esp" will have the use of "ResistFire" replaced with "FullResist"

[Include]
"ExamplePlugin.esp" = [ "FullResist = ResistFire" ]
```
<br>  
<br>  

- Via Keyword - The alias checks for a keyword of a matching type and will apply it to a form that contains this keyword.    

```toml
#In this example any form with the "MagicDamageFire" keyword will have uses of "ResistFire" replaced with "FullResist"

[Include]
MagicDamageFire = [ "FullResist = ResistFire" ]
```
<br>  


- Via Editor ID - The alias is applied to a form that has an editor id that fulfills a set of conditions. These conditions can be if it contains a set of characters, begins with a set of characters, or is exactly those set of characters.

  - The use of exact id is denoted by a string encapsulated in <> (Note, due use of non-alpha numeric symbols the key *must* be encapsulated in quotes). All other forms of editor id aliases are variations of this.  
  - To denote the editor id must contain a string,  a '*' needs to be placed before the intended string, while to denote that an editor id must contain a prefix/suffix '...' needs to be placed at the end/start of the intended string *respectively*.

```toml
#In the following examples forms with editor ids that match each condition blah blah you know what I mean

[Include]
#Any form that has an editor ID that contains this will have ResistFire changed to FullResist, FF being commonly found in fire and forget effects
"<*FF>" = [ "FullResist = ResistFire" ]

#Any form that has FireDamage at the start of its editor id will have ResistFire changed to FullResist
"<FireDamage...>" = [ "FullResist = ResistFire" ]

#Any form that has FFAimed at the end of its editor id will have ResistFire changed to FullResist, 
# in this example it would target all (vanilla and properly named) aimed fire and forget effects
"<...FFAimed>" = [ "FullResist = ResistFire" ]

#Any form that has "FireDamageFFAimed" as its editor id will have ResistFire changed to FullResist
"<FireDamageFFAimed>" = [ "FullResist = ResistFire" ]
```
<br>  
<br>  


- FormList - The alias is applied to the forms within a given formlist, note this *only* includes the hard coded entries, not the scripted entries.

  - The use of the Formlist alias is denoted by a form string encapsulated in <> (Note, due use of non-alpha numeric symbols the key *must* be encapsulated in quotes).

\*TODO: make a glossary entry for form string


```toml
#In the following example, all forms within the form list "SilverWeapons" will have yada yada

[Include]
"|Skyrim.esm::10F75A|" = [ "FullResist = DamageResist" ]

#Alternatively, since this accepts a form you can also use the editor id
"|SilverWeapons|" = [ "FullResist = DamageResist" ]
```
<br>  
<br>  


Exact Form- alias applies directly to the form in question and nothing else


```toml
[Include]
#One can apply the alias like so by designating the full name of the plugin it comes from, followed by a scope separator and the form id
"SkyrimSE.esm::12F03" = [ "FullResist = ResistFire" ]

#Alternatively if it's applying to a skyrim plugin, just the scope separator followed by the form id will suffice
"::12F03" = [ "FullResist = ResistFire" ]

#Additionally, one can use the scope seperator followed the editor id. This will be similar in nature to the exact id match but has the priority of  the exact form search
"::FireDamageFFAimed" = [ "FullResist = ResistFire" ]
```




