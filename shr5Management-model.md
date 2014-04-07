# concret classes in the model shr5Management

## all CharacterGeneratorSystem

* [FreeStyle] (shr5Management-model#FreeStyle)
* [Shr5System] (shr5Management-model#Shr5System)


## all Changes

* [KarmaGaint] (shr5Management-model#KarmaGaint)
* [AttributeChange] (shr5Management-model#AttributeChange)
* [PersonaChange] (shr5Management-model#PersonaChange)


## all PriorityCategorie

* [MetaType] (shr5Management-model#MetaType)
* [Attributes] (shr5Management-model#Attributes)
* [Skill] (shr5Management-model#Skill)
* [Resourcen] (shr5Management-model#Resourcen)
* [Technomancer] (shr5Management-model#Technomancer)
* [Spellcaster] (shr5Management-model#Spellcaster)
* [Adept] (shr5Management-model#Adept)
* [Mudan] (shr5Management-model#Mudan)


## all CharacterGenerator

* [FreeStyleGenerator] (shr5Management-model#FreeStyleGenerator)
* [Shr5Generator] (shr5Management-model#Shr5Generator)
* [Shr5KarmaGenerator] (shr5Management-model#Shr5KarmaGenerator)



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

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)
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

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[CharacterGeneratorSystem] (shr5Management-model#CharacterGeneratorSystem)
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

|[ManagedCharacter] (shr5Management-model#ManagedCharacter)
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

|[Changes] (shr5Management-model#Changes)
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

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[CharacterGeneratorSystem] (shr5Management-model#CharacterGeneratorSystem)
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

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[CharacterGeneratorSystem] (shr5Management-model#CharacterGeneratorSystem)|[PrioritySystem] (shr5Management-model#PrioritySystem)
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

|[PriorityCategorie] (shr5Management-model#PriorityCategorie)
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

|[PriorityCategorie] (shr5Management-model#PriorityCategorie)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
attibutePoints|EInt|1-1|true


## Skill

|[PriorityCategorie] (shr5Management-model#PriorityCategorie)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
skillPoints|EInt|1-1|true
groupPoints|EInt|1-1|true


## Resourcen

|[PriorityCategorie] (shr5Management-model#PriorityCategorie)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
resource|EInt|1-1|true


## SpecialType

|[PriorityCategorie] (shr5Management-model#PriorityCategorie)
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

|[PriorityCategorie] (shr5Management-model#PriorityCategorie)|[SpecialType] (shr5Management-model#SpecialType)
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

|[PriorityCategorie] (shr5Management-model#PriorityCategorie)|[SpecialType] (shr5Management-model#SpecialType)|[Adept] (shr5Management-model#Adept)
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

|[PriorityCategorie] (shr5Management-model#PriorityCategorie)|[SpecialType] (shr5Management-model#SpecialType)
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

|[CharacterGenerator] (shr5Management-model#CharacterGenerator)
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

|[CharacterGenerator] (shr5Management-model#CharacterGenerator)|[Shr5RuleGenerator] (shr5Management-model#Shr5RuleGenerator)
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

|[Changes] (shr5Management-model#Changes)|[PersonaValueChange] (shr5Management-model#PersonaValueChange)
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

|[ManagedCharacter] (shr5Management-model#ManagedCharacter)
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

|[PriorityCategorie] (shr5Management-model#PriorityCategorie)|[SpecialType] (shr5Management-model#SpecialType)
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

|[Beschreibbar] (shr5-model#Beschreibbar)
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

|[Changes] (shr5Management-model#Changes)|[PersonaValueChange] (shr5Management-model#PersonaValueChange)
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

|[Changes] (shr5Management-model#Changes)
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

|[Advancement] (shr5Management-model#Advancement)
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

|[Beschreibbar] (shr5-model#Beschreibbar)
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

|[Beschreibbar] (shr5-model#Beschreibbar)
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

|[Beschreibbar] (shr5-model#Beschreibbar)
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

|[Beschreibbar] (shr5-model#Beschreibbar)|[PlayerManagement] (shr5Management-model#PlayerManagement)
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

|[Beschreibbar] (shr5-model#Beschreibbar)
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

|[CharacterGenerator] (shr5Management-model#CharacterGenerator)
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

|[CharacterGenerator] (shr5Management-model#CharacterGenerator)|[Shr5RuleGenerator] (shr5Management-model#Shr5RuleGenerator)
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


