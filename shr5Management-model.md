# concret classes in the model shr5Management

## all CharacterGeneratorSystem

* [FreeStyle] (shr5management-model#freestyle)
* [Shr5System] (shr5management-model#shr5system)


## all Changes

* [KarmaGaint] (shr5management-model#karmagaint)
* [AttributeChange] (shr5management-model#attributechange)
* [PersonaChange] (shr5management-model#personachange)


## all PriorityCategorie

* [MetaType] (shr5management-model#metatype)
* [Attributes] (shr5management-model#attributes)
* [Skill] (shr5management-model#skill)
* [Resourcen] (shr5management-model#resourcen)
* [Technomancer] (shr5management-model#technomancer)
* [Spellcaster] (shr5management-model#spellcaster)
* [Adept] (shr5management-model#adept)
* [Mudan] (shr5management-model#mudan)


## all CharacterGenerator

* [FreeStyleGenerator] (shr5management-model#freestylegenerator)
* [Shr5Generator] (shr5management-model#shr5generator)
* [Shr5KarmaGenerator] (shr5management-model#shr5karmagenerator)



# all classes


## ManagedCharacter


**attributes**

name | type | cardinality | changeable 
----|----|---|---
sex|Sex|1-1|true
streetCred|EInt|0-1|false
notoriety|EInt|0-1|false
notorietyBasic|EInt|0-1|true
publicAwareness|EInt|0-1|true
karmaGaint|EInt|0-1|false
currentKarma|EInt|0-1|false

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
persona|AbstraktPersona|true|1-1|true
changes|Changes|true|0-*|true
chracterSource|CharacterGenerator|false|1-1|true
inventar|AbstraktGegenstand|true|0-*|true
contracts|Vertrag|true|0-*|true
connections|Connection|true|0-*|true
vehicels|Fahrzeug|true|0-*|true
choosenLifestyle|Lifestyle|false|1-1|true
nativeLanguage|Sprachfertigkeit|false|1-1|true
generatorSrc|CharacterGenerator|true|0-1|true

## CharacterGeneratorSystem

|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|SourceBook|false|0-1|true
instructions|GeneratorStateToEStringMapEntry|true|0-*|true
lifestyleToStartMoney|LifestyleToStartMoney|true|0-*|true
characterAdvancements|CharacterAdvancementSystem|false|1-1|true

## PrioritySystem

|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[CharacterGeneratorSystem] (shr5management-model#charactergeneratorsystem)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
karmaPoints|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|SourceBook|false|0-1|true
instructions|GeneratorStateToEStringMapEntry|true|0-*|true
lifestyleToStartMoney|LifestyleToStartMoney|true|0-*|true
characterAdvancements|CharacterAdvancementSystem|false|1-1|true
priorities|PriorityCategorie|true|0-*|true

## NonPlayerCharacter

|[ManagedCharacter] (shr5management-model#managedcharacter)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
sex|Sex|1-1|true
streetCred|EInt|0-1|false
notoriety|EInt|0-1|false
notorietyBasic|EInt|0-1|true
publicAwareness|EInt|0-1|true
karmaGaint|EInt|0-1|false
currentKarma|EInt|0-1|false

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
persona|AbstraktPersona|true|1-1|true
changes|Changes|true|0-*|true
chracterSource|CharacterGenerator|false|1-1|true
inventar|AbstraktGegenstand|true|0-*|true
contracts|Vertrag|true|0-*|true
connections|Connection|true|0-*|true
vehicels|Fahrzeug|true|0-*|true
choosenLifestyle|Lifestyle|false|1-1|true
nativeLanguage|Sprachfertigkeit|false|1-1|true
generatorSrc|CharacterGenerator|true|0-1|true

## Changes


**attributes**

name | type | cardinality | changeable 
----|----|---|---
date|ShrDate|0-1|true
karmaCost|EInt|0-1|false
changeApplied|EBoolean|0-1|true
dateApplied|ShrDate|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|ManagedCharacter|false|0-1|true

## KarmaGaint

|[Changes] (shr5management-model#changes)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
date|ShrDate|0-1|true
karmaCost|EInt|0-1|false
changeApplied|EBoolean|0-1|true
dateApplied|ShrDate|0-1|true
karma|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|ManagedCharacter|false|0-1|true

## FreeStyle

|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[CharacterGeneratorSystem] (shr5management-model#charactergeneratorsystem)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|SourceBook|false|0-1|true
instructions|GeneratorStateToEStringMapEntry|true|0-*|true
lifestyleToStartMoney|LifestyleToStartMoney|true|0-*|true
characterAdvancements|CharacterAdvancementSystem|false|1-1|true

## PriorityCategorie


**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true


## Shr5System

|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[CharacterGeneratorSystem] (shr5management-model#charactergeneratorsystem)|[PrioritySystem] (shr5management-model#prioritysystem)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
karmaPoints|EInt|0-1|true
karmaToResourceFactor|EInt|1-1|true
karmaToMagicFactor|EInt|1-1|true
numberOfMaxAttributes|EInt|1-1|true
knowlegeSkillFactor|EInt|1-1|true
charismaToConnectionFactor|EInt|1-1|true
maxResourceToKeep|EInt|1-1|true
maxKarmaToResources|EInt|1-1|true
maxKarmaToKeep|EInt|0-1|true
skillMax|EInt|0-1|true
numberOfSpecalism|EInt|0-1|true
karmaToConnectionFactor|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|SourceBook|false|0-1|true
instructions|GeneratorStateToEStringMapEntry|true|0-*|true
lifestyleToStartMoney|LifestyleToStartMoney|true|0-*|true
characterAdvancements|CharacterAdvancementSystem|false|1-1|true
priorities|PriorityCategorie|true|0-*|true

## MetaType

|[PriorityCategorie] (shr5management-model#prioritycategorie)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
specialPoints|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
choosableTypes|Spezies|false|1-1|true

## Attributes

|[PriorityCategorie] (shr5management-model#prioritycategorie)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
attibutePoints|EInt|1-1|true


## Skill

|[PriorityCategorie] (shr5management-model#prioritycategorie)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
skillPoints|EInt|1-1|true
groupPoints|EInt|1-1|true


## Resourcen

|[PriorityCategorie] (shr5management-model#prioritycategorie)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
resource|EInt|1-1|true


## SpecialType

|[PriorityCategorie] (shr5management-model#prioritycategorie)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
skillValue|EInt|0-1|true
skillNumber|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
selectableTypes|EClass|false|1-1|true
selectableSkills|Fertigkeit|false|0-*|true
selectableSkillGroups|FertigkeitsGruppe|false|0-*|true

## Technomancer

|[PriorityCategorie] (shr5management-model#prioritycategorie)|[SpecialType] (shr5management-model#specialtype)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
skillValue|EInt|0-1|true
skillNumber|EInt|0-1|true
resonanz|EInt|0-1|true
complexForms|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
selectableTypes|EClass|false|1-1|true
selectableSkills|Fertigkeit|false|0-*|true
selectableSkillGroups|FertigkeitsGruppe|false|0-*|true

## Spellcaster

|[PriorityCategorie] (shr5management-model#prioritycategorie)|[SpecialType] (shr5management-model#specialtype)|[Adept] (shr5management-model#adept)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
skillValue|EInt|0-1|true
skillNumber|EInt|0-1|true
magic|EInt|0-1|true
spellPoints|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
selectableTypes|EClass|false|1-1|true
selectableSkills|Fertigkeit|false|0-*|true
selectableSkillGroups|FertigkeitsGruppe|false|0-*|true

## Adept

|[PriorityCategorie] (shr5management-model#prioritycategorie)|[SpecialType] (shr5management-model#specialtype)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
skillValue|EInt|0-1|true
skillNumber|EInt|0-1|true
magic|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
selectableTypes|EClass|false|1-1|true
selectableSkills|Fertigkeit|false|0-*|true
selectableSkillGroups|FertigkeitsGruppe|false|0-*|true

## CharacterGenerator


**attributes**

name | type | cardinality | changeable 
----|----|---|---
state|GeneratorState|0-1|true
characterName|EString|0-1|true
currentInstruction|EString|0-1|false

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|ManagedCharacter|false|1-1|true
generator|CharacterGeneratorSystem|false|1-1|true
selectedGroup|CharacterGroup|false|1-1|true

## FreeStyleGenerator

|[CharacterGenerator] (shr5management-model#charactergenerator)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
state|GeneratorState|0-1|true
characterName|EString|0-1|true
currentInstruction|EString|0-1|false

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|ManagedCharacter|false|1-1|true
generator|CharacterGeneratorSystem|false|1-1|true
selectedGroup|CharacterGroup|false|1-1|true
freestyleGenerator|FreeStyle|false|0-1|false
selectedPersona|AbstraktPersona|false|0-1|true
selectedSpecies|Spezies|false|0-1|true
selectedType|EClass|false|0-1|true

## Shr5Generator

|[CharacterGenerator] (shr5management-model#charactergenerator)|[Shr5RuleGenerator] (shr5management-model#shr5rulegenerator)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
state|GeneratorState|0-1|true
characterName|EString|0-1|true
currentInstruction|EString|0-1|false
karmaToResource|EInt|0-1|true
karmaSpend|EInt|0-1|false
attributeSpend|EInt|0-1|false
resourceSpend|EInt|0-1|false
connectionSpend|EInt|0-1|false
skillPointSpend|EInt|0-1|false
specialPointSpend|EInt|0-1|false
groupPointSpend|EInt|0-1|false
knownlegePointSpend|EInt|0-1|false
spellPointSpend|EInt|0-1|false
startKarma|EInt|0-1|true
startResources|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|ManagedCharacter|false|1-1|true
generator|CharacterGeneratorSystem|false|1-1|true
selectedGroup|CharacterGroup|false|1-1|true
shr5Generator|Shr5System|false|0-1|false
resourcen|Resourcen|false|1-1|true
skills|Skill|false|1-1|true
attribute|Attributes|false|1-1|true
metaType|MetaType|false|1-1|true
magic|SpecialType|false|1-1|true

## AttributeChange

|[Changes] (shr5management-model#changes)|[PersonaValueChange] (shr5management-model#personavaluechange)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
date|ShrDate|0-1|true
karmaCost|EInt|0-1|false
changeApplied|EBoolean|0-1|true
dateApplied|ShrDate|0-1|true
from|EInt|1-1|true
to|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|ManagedCharacter|false|0-1|true
attibute|EAttribute|false|0-1|true

## PlayerCharacter

|[ManagedCharacter] (shr5management-model#managedcharacter)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
sex|Sex|1-1|true
streetCred|EInt|0-1|false
notoriety|EInt|0-1|false
notorietyBasic|EInt|0-1|true
publicAwareness|EInt|0-1|true
karmaGaint|EInt|0-1|false
currentKarma|EInt|0-1|false

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
persona|AbstraktPersona|true|1-1|true
changes|Changes|true|0-*|true
chracterSource|CharacterGenerator|false|1-1|true
inventar|AbstraktGegenstand|true|0-*|true
contracts|Vertrag|true|0-*|true
connections|Connection|true|0-*|true
vehicels|Fahrzeug|true|0-*|true
choosenLifestyle|Lifestyle|false|1-1|true
nativeLanguage|Sprachfertigkeit|false|1-1|true
generatorSrc|CharacterGenerator|true|0-1|true

## Mudan

|[PriorityCategorie] (shr5management-model#prioritycategorie)|[SpecialType] (shr5management-model#specialtype)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
skillValue|EInt|0-1|true
skillNumber|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
selectableTypes|EClass|false|1-1|true
selectableSkills|Fertigkeit|false|0-*|true
selectableSkillGroups|FertigkeitsGruppe|false|0-*|true

## CharacterGroup

|[Beschreibbar] (shr5-model#beschreibbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
members|ManagedCharacter|true|0-*|true

## Connection


**attributes**

name | type | cardinality | changeable 
----|----|---|---
influence|EInt|0-1|true
loyality|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|ManagedCharacter|false|1-1|true

## PersonaChange

|[Changes] (shr5management-model#changes)|[PersonaValueChange] (shr5management-model#personavaluechange)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
date|ShrDate|0-1|true
karmaCost|EInt|0-1|false
changeApplied|EBoolean|0-1|true
dateApplied|ShrDate|0-1|true
from|EInt|1-1|true
to|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|ManagedCharacter|false|0-1|true
changeable|Erlernbar|false|1-1|true

## PersonaValueChange

|[Changes] (shr5management-model#changes)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
date|ShrDate|0-1|true
karmaCost|EInt|0-1|false
changeApplied|EBoolean|0-1|true
dateApplied|ShrDate|0-1|true
from|EInt|1-1|true
to|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|ManagedCharacter|false|0-1|true

## GeneratorStateToEStringMapEntry


**attributes**

name | type | cardinality | changeable 
----|----|---|---
key|GeneratorState|1-1|true
value|EString|1-1|true


## Advancement


**attributes**

name | type | cardinality | changeable 
----|----|---|---
karmaFactor|EInt|1-1|true


## IncreaseCharacterPart

|[Advancement] (shr5management-model#advancement)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
karmaFactor|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
type|EClass|false|1-1|true

## LifestyleToStartMoney


**attributes**

name | type | cardinality | changeable 
----|----|---|---
numberOfW|EInt|0-1|true
moneyFactor|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
lifeStyles|Lifestyle|false|0-*|true

## ShrMgmtList

|[Beschreibbar] (shr5-model#beschreibbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
entries|EObject|true|0-*|true

## GruntGroup

|[Beschreibbar] (shr5-model#beschreibbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
professionalRating|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
members|GruntMembers|true|0-*|true
leader|GruntMembers|true|1-1|true

## GruntMembers


**attributes**

name | type | cardinality | changeable 
----|----|---|---
count|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
nsc|NonPlayerCharacter|false|1-1|true

## PlayerManagement

|[Beschreibbar] (shr5-model#beschreibbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
groups|CharacterGroup|true|0-*|true
generators|CharacterGenerator|true|0-*|true
entries|PlayerManagement|true|0-*|true

## GamemasterManagement

|[Beschreibbar] (shr5-model#beschreibbar)|[PlayerManagement] (shr5management-model#playermanagement)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
groups|CharacterGroup|true|0-*|true
generators|CharacterGenerator|true|0-*|true
entries|PlayerManagement|true|0-*|true
grunts|GruntGroup|true|0-*|true

## CharacterAdvancementSystem

|[Beschreibbar] (shr5-model#beschreibbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
characterAdvancements|Advancement|true|0-*|true

## Shr5RuleGenerator

|[CharacterGenerator] (shr5management-model#charactergenerator)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
state|GeneratorState|0-1|true
characterName|EString|0-1|true
currentInstruction|EString|0-1|false

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|ManagedCharacter|false|1-1|true
generator|CharacterGeneratorSystem|false|1-1|true
selectedGroup|CharacterGroup|false|1-1|true
shr5Generator|Shr5System|false|0-1|false

## Shr5KarmaGenerator

|[CharacterGenerator] (shr5management-model#charactergenerator)|[Shr5RuleGenerator] (shr5management-model#shr5rulegenerator)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
state|GeneratorState|0-1|true
characterName|EString|0-1|true
currentInstruction|EString|0-1|false
karmaToResource|EInt|0-1|true
karmaSpend|EInt|0-1|false
resourceSpend|EInt|0-1|false
startKarma|EInt|0-1|true
startResources|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|ManagedCharacter|false|1-1|true
generator|CharacterGeneratorSystem|false|1-1|true
selectedGroup|CharacterGroup|false|1-1|true
shr5Generator|Shr5System|false|0-1|false
metaType|MetaType|false|1-1|true
characterConcept|SpecialType|false|1-1|true


