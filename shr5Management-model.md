# concret classes in the model shr5Management

## all CharacterGeneratorSystem

* [FreeStyle] (shr5management-model#freestyle)
* [Shr5System] (shr5management-model#shr5system)


The Systems used to create characters.

## all Changes

* [KarmaGaint] (shr5management-model#karmagaint)
* [AttributeChange] (shr5management-model#attributechange)
* [PersonaChange] (shr5management-model#personachange)


The change system.

## all PriorityCategorie

* [MetaType] (shr5management-model#metatype)
* [Attributes] (shr5management-model#attributes)
* [Skill] (shr5management-model#skill)
* [Resourcen] (shr5management-model#resourcen)
* [Technomancer] (shr5management-model#technomancer)
* [Spellcaster] (shr5management-model#spellcaster)
* [Adept] (shr5management-model#adept)
* [Mudan] (shr5management-model#mudan)


All the proprity options for building a character.

## all CharacterGenerator

* [FreeStyleGenerator] (shr5management-model#freestylegenerator)
* [Shr5Generator] (shr5management-model#shr5generator)
* [Shr5KarmaGenerator] (shr5management-model#shr5karmagenerator)


The character generators.

# all classes

The complete list of all EClasses in this package.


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
persona|[AbstraktPersona] (shr5-model#abstraktpersona)|true|1-1|true
changes|[Changes] (shr5management-model#changes)|true|0-*|true
chracterSource|[CharacterGenerator] (shr5management-model#charactergenerator)|false|1-1|true
inventar|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)|true|0-*|true
contracts|[Vertrag] (shr5-model#vertrag)|true|0-*|true
connections|[Connection] (shr5management-model#connection)|true|0-*|true
vehicels|[Fahrzeug] (shr5-model#fahrzeug)|true|0-*|true
choosenLifestyle|[Lifestyle] (shr5-model#lifestyle)|false|1-1|true
nativeLanguage|[Sprachfertigkeit] (shr5-model#sprachfertigkeit)|false|1-1|true
generatorSrc|[CharacterGenerator] (shr5management-model#charactergenerator)|true|0-1|true

## CharacterGeneratorSystem



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)| 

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
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
instructions|[GeneratorStateToEStringMapEntry] (shr5management-model#generatorstatetoestringmapentry)|true|0-*|true
lifestyleToStartMoney|[LifestyleToStartMoney] (shr5management-model#lifestyletostartmoney)|true|0-*|true
characterAdvancements|[CharacterAdvancementSystem] (shr5management-model#characteradvancementsystem)|false|1-1|true

## PrioritySystem

The priority system collects a set of generation options.

** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[CharacterGeneratorSystem] (shr5management-model#charactergeneratorsystem)| 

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
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
instructions|[GeneratorStateToEStringMapEntry] (shr5management-model#generatorstatetoestringmapentry)|true|0-*|true
lifestyleToStartMoney|[LifestyleToStartMoney] (shr5management-model#lifestyletostartmoney)|true|0-*|true
characterAdvancements|[CharacterAdvancementSystem] (shr5management-model#characteradvancementsystem)|false|1-1|true
priorities|[PriorityCategorie] (shr5management-model#prioritycategorie)|true|0-*|true

## NonPlayerCharacter



** all super types :**
|[ManagedCharacter] (shr5management-model#managedcharacter)| 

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
persona|[AbstraktPersona] (shr5-model#abstraktpersona)|true|1-1|true
changes|[Changes] (shr5management-model#changes)|true|0-*|true
chracterSource|[CharacterGenerator] (shr5management-model#charactergenerator)|false|1-1|true
inventar|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)|true|0-*|true
contracts|[Vertrag] (shr5-model#vertrag)|true|0-*|true
connections|[Connection] (shr5management-model#connection)|true|0-*|true
vehicels|[Fahrzeug] (shr5-model#fahrzeug)|true|0-*|true
choosenLifestyle|[Lifestyle] (shr5-model#lifestyle)|false|1-1|true
nativeLanguage|[Sprachfertigkeit] (shr5-model#sprachfertigkeit)|false|1-1|true
generatorSrc|[CharacterGenerator] (shr5management-model#charactergenerator)|true|0-1|true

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
character|[ManagedCharacter] (shr5management-model#managedcharacter)|false|0-1|true

## KarmaGaint



** all super types :**
|[Changes] (shr5management-model#changes)| 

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
character|[ManagedCharacter] (shr5management-model#managedcharacter)|false|0-1|true

## FreeStyle



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[CharacterGeneratorSystem] (shr5management-model#charactergeneratorsystem)| 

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
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
instructions|[GeneratorStateToEStringMapEntry] (shr5management-model#generatorstatetoestringmapentry)|true|0-*|true
lifestyleToStartMoney|[LifestyleToStartMoney] (shr5management-model#lifestyletostartmoney)|true|0-*|true
characterAdvancements|[CharacterAdvancementSystem] (shr5management-model#characteradvancementsystem)|false|1-1|true

## PriorityCategorie



**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true


## Shr5System

The shr5System describes the values of the different rule factors. This is the main description of the character generator system for shr5.

** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[CharacterGeneratorSystem] (shr5management-model#charactergeneratorsystem)|[PrioritySystem] (shr5management-model#prioritysystem)| 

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
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
instructions|[GeneratorStateToEStringMapEntry] (shr5management-model#generatorstatetoestringmapentry)|true|0-*|true
lifestyleToStartMoney|[LifestyleToStartMoney] (shr5management-model#lifestyletostartmoney)|true|0-*|true
characterAdvancements|[CharacterAdvancementSystem] (shr5management-model#characteradvancementsystem)|false|1-1|true
priorities|[PriorityCategorie] (shr5management-model#prioritycategorie)|true|0-*|true

## MetaType



** all super types :**
|[PriorityCategorie] (shr5management-model#prioritycategorie)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
specialPoints|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
choosableTypes|[Spezies] (shr5-model#spezies)|false|1-1|true

## Attributes



** all super types :**
|[PriorityCategorie] (shr5management-model#prioritycategorie)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
attibutePoints|EInt|1-1|true


## Skill



** all super types :**
|[PriorityCategorie] (shr5management-model#prioritycategorie)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
skillPoints|EInt|1-1|true
groupPoints|EInt|1-1|true


## Resourcen



** all super types :**
|[PriorityCategorie] (shr5management-model#prioritycategorie)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
categorieName|EString|0-1|true
cost|EInt|0-1|true
resource|EInt|1-1|true


## SpecialType



** all super types :**
|[PriorityCategorie] (shr5management-model#prioritycategorie)| 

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
selectableTypes|[EClass] (ecore-model#eclass)|false|1-1|true
selectableSkills|[Fertigkeit] (shr5-model#fertigkeit)|false|0-*|true
selectableSkillGroups|[FertigkeitsGruppe] (shr5-model#fertigkeitsgruppe)|false|0-*|true

## Technomancer



** all super types :**
|[PriorityCategorie] (shr5management-model#prioritycategorie)|[SpecialType] (shr5management-model#specialtype)| 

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
selectableTypes|[EClass] (ecore-model#eclass)|false|1-1|true
selectableSkills|[Fertigkeit] (shr5-model#fertigkeit)|false|0-*|true
selectableSkillGroups|[FertigkeitsGruppe] (shr5-model#fertigkeitsgruppe)|false|0-*|true

## Spellcaster



** all super types :**
|[PriorityCategorie] (shr5management-model#prioritycategorie)|[SpecialType] (shr5management-model#specialtype)|[Adept] (shr5management-model#adept)| 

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
selectableTypes|[EClass] (ecore-model#eclass)|false|1-1|true
selectableSkills|[Fertigkeit] (shr5-model#fertigkeit)|false|0-*|true
selectableSkillGroups|[FertigkeitsGruppe] (shr5-model#fertigkeitsgruppe)|false|0-*|true

## Adept



** all super types :**
|[PriorityCategorie] (shr5management-model#prioritycategorie)|[SpecialType] (shr5management-model#specialtype)| 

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
selectableTypes|[EClass] (ecore-model#eclass)|false|1-1|true
selectableSkills|[Fertigkeit] (shr5-model#fertigkeit)|false|0-*|true
selectableSkillGroups|[FertigkeitsGruppe] (shr5-model#fertigkeitsgruppe)|false|0-*|true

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
character|[ManagedCharacter] (shr5management-model#managedcharacter)|false|1-1|true
generator|[CharacterGeneratorSystem] (shr5management-model#charactergeneratorsystem)|false|1-1|true
selectedGroup|[CharacterGroup] (shr5management-model#charactergroup)|false|1-1|true

## FreeStyleGenerator



** all super types :**
|[CharacterGenerator] (shr5management-model#charactergenerator)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
state|GeneratorState|0-1|true
characterName|EString|0-1|true
currentInstruction|EString|0-1|false

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|[ManagedCharacter] (shr5management-model#managedcharacter)|false|1-1|true
generator|[CharacterGeneratorSystem] (shr5management-model#charactergeneratorsystem)|false|1-1|true
selectedGroup|[CharacterGroup] (shr5management-model#charactergroup)|false|1-1|true
freestyleGenerator|[FreeStyle] (shr5management-model#freestyle)|false|0-1|false
selectedPersona|[AbstraktPersona] (shr5-model#abstraktpersona)|false|0-1|true
selectedSpecies|[Spezies] (shr5-model#spezies)|false|0-1|true
selectedType|[EClass] (ecore-model#eclass)|false|0-1|true

## Shr5Generator



** all super types :**
|[CharacterGenerator] (shr5management-model#charactergenerator)|[Shr5RuleGenerator] (shr5management-model#shr5rulegenerator)| 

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
character|[ManagedCharacter] (shr5management-model#managedcharacter)|false|1-1|true
generator|[CharacterGeneratorSystem] (shr5management-model#charactergeneratorsystem)|false|1-1|true
selectedGroup|[CharacterGroup] (shr5management-model#charactergroup)|false|1-1|true
shr5Generator|[Shr5System] (shr5management-model#shr5system)|false|0-1|false
resourcen|[Resourcen] (shr5management-model#resourcen)|false|1-1|true
skills|[Skill] (shr5management-model#skill)|false|1-1|true
attribute|[Attributes] (shr5management-model#attributes)|false|1-1|true
metaType|[MetaType] (shr5management-model#metatype)|false|1-1|true
magic|[SpecialType] (shr5management-model#specialtype)|false|1-1|true

## AttributeChange



** all super types :**
|[Changes] (shr5management-model#changes)|[PersonaValueChange] (shr5management-model#personavaluechange)| 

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
character|[ManagedCharacter] (shr5management-model#managedcharacter)|false|0-1|true
attibute|[EAttribute] (ecore-model#eattribute)|false|0-1|true

## PlayerCharacter



** all super types :**
|[ManagedCharacter] (shr5management-model#managedcharacter)| 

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
persona|[AbstraktPersona] (shr5-model#abstraktpersona)|true|1-1|true
changes|[Changes] (shr5management-model#changes)|true|0-*|true
chracterSource|[CharacterGenerator] (shr5management-model#charactergenerator)|false|1-1|true
inventar|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)|true|0-*|true
contracts|[Vertrag] (shr5-model#vertrag)|true|0-*|true
connections|[Connection] (shr5management-model#connection)|true|0-*|true
vehicels|[Fahrzeug] (shr5-model#fahrzeug)|true|0-*|true
choosenLifestyle|[Lifestyle] (shr5-model#lifestyle)|false|1-1|true
nativeLanguage|[Sprachfertigkeit] (shr5-model#sprachfertigkeit)|false|1-1|true
generatorSrc|[CharacterGenerator] (shr5management-model#charactergenerator)|true|0-1|true

## Mudan



** all super types :**
|[PriorityCategorie] (shr5management-model#prioritycategorie)|[SpecialType] (shr5management-model#specialtype)| 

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
selectableTypes|[EClass] (ecore-model#eclass)|false|1-1|true
selectableSkills|[Fertigkeit] (shr5-model#fertigkeit)|false|0-*|true
selectableSkillGroups|[FertigkeitsGruppe] (shr5-model#fertigkeitsgruppe)|false|0-*|true

## CharacterGroup



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
members|[ManagedCharacter] (shr5management-model#managedcharacter)|true|0-*|true

## Connection



**attributes**

name | type | cardinality | changeable 
----|----|---|---
influence|EInt|0-1|true
loyality|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|[ManagedCharacter] (shr5management-model#managedcharacter)|false|1-1|true

## PersonaChange



** all super types :**
|[Changes] (shr5management-model#changes)|[PersonaValueChange] (shr5management-model#personavaluechange)| 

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
character|[ManagedCharacter] (shr5management-model#managedcharacter)|false|0-1|true
changeable|[Erlernbar] (shr5-model#erlernbar)|false|1-1|true

## PersonaValueChange



** all super types :**
|[Changes] (shr5management-model#changes)| 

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
character|[ManagedCharacter] (shr5management-model#managedcharacter)|false|0-1|true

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



** all super types :**
|[Advancement] (shr5management-model#advancement)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
karmaFactor|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
type|[EClass] (ecore-model#eclass)|false|1-1|true

## LifestyleToStartMoney



**attributes**

name | type | cardinality | changeable 
----|----|---|---
numberOfW|EInt|0-1|true
moneyFactor|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
lifeStyles|[Lifestyle] (shr5-model#lifestyle)|false|0-*|true

## ShrMgmtList



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
entries|[EObject] (ecore-model#eobject)|true|0-*|true

## GruntGroup

This is a grunt group.

** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)| 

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
members|[GruntMembers] (shr5management-model#gruntmembers)|true|0-*|true
leader|[GruntMembers] (shr5management-model#gruntmembers)|true|1-1|true

## GruntMembers

This decribes the members of a grunt group.

**attributes**

name | type | cardinality | changeable 
----|----|---|---
count|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
nsc|[NonPlayerCharacter] (shr5management-model#nonplayercharacter)|false|1-1|true

## PlayerManagement



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
groups|[CharacterGroup] (shr5management-model#charactergroup)|true|0-*|true
generators|[CharacterGenerator] (shr5management-model#charactergenerator)|true|0-*|true
entries|[PlayerManagement] (shr5management-model#playermanagement)|true|0-*|true

## GamemasterManagement



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[PlayerManagement] (shr5management-model#playermanagement)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
groups|[CharacterGroup] (shr5management-model#charactergroup)|true|0-*|true
generators|[CharacterGenerator] (shr5management-model#charactergenerator)|true|0-*|true
entries|[PlayerManagement] (shr5management-model#playermanagement)|true|0-*|true
grunts|[GruntGroup] (shr5management-model#gruntgroup)|true|0-*|true

## CharacterAdvancementSystem



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
characterAdvancements|[Advancement] (shr5management-model#advancement)|true|0-*|true

## Shr5RuleGenerator

The shr5 rule generator collects the main rules for all character generation.

** all super types :**
|[CharacterGenerator] (shr5management-model#charactergenerator)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
state|GeneratorState|0-1|true
characterName|EString|0-1|true
currentInstruction|EString|0-1|false

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
character|[ManagedCharacter] (shr5management-model#managedcharacter)|false|1-1|true
generator|[CharacterGeneratorSystem] (shr5management-model#charactergeneratorsystem)|false|1-1|true
selectedGroup|[CharacterGroup] (shr5management-model#charactergroup)|false|1-1|true
shr5Generator|[Shr5System] (shr5management-model#shr5system)|false|0-1|false

## Shr5KarmaGenerator

The karma generator supports only two choises, one for the meta type and another for the persona type. All other changes are direcly handled throu karama.

** all super types :**
|[CharacterGenerator] (shr5management-model#charactergenerator)|[Shr5RuleGenerator] (shr5management-model#shr5rulegenerator)| 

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
character|[ManagedCharacter] (shr5management-model#managedcharacter)|false|1-1|true
generator|[CharacterGeneratorSystem] (shr5management-model#charactergeneratorsystem)|false|1-1|true
selectedGroup|[CharacterGroup] (shr5management-model#charactergroup)|false|1-1|true
shr5Generator|[Shr5System] (shr5management-model#shr5system)|false|0-1|false
metaType|[MetaType] (shr5management-model#metatype)|false|1-1|true
characterConcept|[SpecialType] (shr5management-model#specialtype)|false|1-1|true


