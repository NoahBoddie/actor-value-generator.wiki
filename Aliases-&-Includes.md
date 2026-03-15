# Overview

Aliases as covered previously<\~> are actor values that serve as a stand in for an extra value to be applied within a skyrim plugin's forms. There are 2 methods of using an alias. First is the easiest, assign it directly to the extra value <\~>. This will automatically replace the use of that actor value with the extra value in all the plugins designated within the plugin field of the extra value.

The second method is through an include list, which is a table named `Include`, with each entry being an array of strings that control how the alias is to be included. The key represents the what the alias applies to (as well as the type) and the strings in the array represent each extra value, and optionally (but only if the extra value does not have its alias field filled) what specific actor value it replaces.

Ex.

```toml
[ExampleAV]
type = "Adaptive"
alias = "Variable01"

[Include]
#In the first example the default alias value is applied to the target of ExampleA,
# while in the second example a custom target is applied to the target of ExampleB
ExampleA = [ "ExampleAV" ]
ExampleB = [ "ExampleAV = Variable10" ]
```


## Aliases

While alias application directly through the extra value's settings are fairly straight forward and singlar in their application, include lists have several methods of application. For each example, imagine that the following extra value has been created:

```toml
[FullResist]
type = "Adaptive"
default.formula = "100"
```
<br>  

The kinds of aliases that one can use to apply extra values to forms as well as the order of priority of application (from least priority to most) are as follows:

- Per Plugin - The most common and most broad method of application, this applies a given alias directly to a plugin, and if this alias is being applied to a form in its source plugin, this change will be inherited. Note that this will make changes to all viable actor values
  - Note: This has the same priority as attaching aliases directly via the extra value's alias and plugin settings.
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


  >\* Note: these are not necessary for use within scripts or skse plugins, as those can use the string name of actor values to query their values, which by extension will also query extra values.


## Include Restrictions

Not all extra values can be included in every location. Certain uses of actor values have more specialized requirements that extra values need to fulfill in order to be used in certain slots. These restrictions are as follows:

* Requires Modifier - An extra values ability to modify it's temporary/permanent modifiers. This is a requirement for an extra value to find itself in a place such as a value modifier effect. This flag is fulfilled automatically in adaptive values, and a functional value fulfills this if it has a set formula for its temporary or permanent modifiers*.

* Requires Damage - An extra values ability to be damaged, reducing it's current but not it's maximum value. This is similarly a requirement for extra values that are used in value modifiers that aren't recoverable, as well as within cast aliasing. This flag is fulfilled automatically in adaptive values, and a functional value fulfills this if it has a set formula for its damage modifiers*.



* Requires Skill - An extra value's ability to be perceived as a skill and have some level of associated skill data with it. This part doesn't require things like experience, merely for the extra value to have a skills field at all. This would be used in places where skills would be expected for functionality, but not explicitly needed to advance said skill. So examples would be the skill on a weapon or magic skill, or the skill in a condition function.

* Requires Advance - An extra value's ability to advance its experience as a skill, this requirement means the skill **must** implement some form of advancing skill. Current examples would be the condition function [`IsAdvanceSkill`](https://ck.uesp.net/wiki/EPModSkillUsage_IsAdvanceSkill). Skill data is only stored for adaptive values, as such functional values are currently unable to be used in any place that would demand this of them.

  >\* Restrictions of these settings within an functional value can be disabled by setting restrictions<~> to false.
