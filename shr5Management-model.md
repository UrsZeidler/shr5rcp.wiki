# concret classes in the model shr5Management

## all CharacterGeneratorSystem

* [FreeStyle](shr5management-model#freestyle)
* [Shr5System](shr5management-model#shr5system)


The Systems used to create characters.

## all Changes

* [KarmaGaint](shr5management-model#karmagaint)
* [AttributeChange](shr5management-model#attributechange)
* [PersonaChange](shr5management-model#personachange)


The change system.

## all PriorityCategorie

* [MetaType](shr5management-model#metatype)
* [Attributes](shr5management-model#attributes)
* [Skill](shr5management-model#skill)
* [Resourcen](shr5management-model#resourcen)
* [Technomancer](shr5management-model#technomancer)
* [Spellcaster](shr5management-model#spellcaster)
* [Adept](shr5management-model#adept)
* [Mudan](shr5management-model#mudan)


All the proprity options for building a character.

## all CharacterGenerator

* [FreeStyleGenerator](shr5management-model#freestylegenerator)
* [Shr5Generator](shr5management-model#shr5generator)
* [Shr5KarmaGenerator](shr5management-model#shr5karmagenerator)


The character generators.

# all classes

The complete list of all EClasses in this package.

|[ManagedCharacter](shr5management-model#managedcharacter)|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|[PrioritySystem](shr5management-model#prioritysystem)|[NonPlayerCharacter](shr5management-model#nonplayercharacter)|[Changes](shr5management-model#changes)|[KarmaGaint](shr5management-model#karmagaint)|[FreeStyle](shr5management-model#freestyle)|[PriorityCategorie](shr5management-model#prioritycategorie)|[Shr5System](shr5management-model#shr5system)|[MetaType](shr5management-model#metatype)|[Attributes](shr5management-model#attributes)|[Skill](shr5management-model#skill)|[Resourcen](shr5management-model#resourcen)|[SpecialType](shr5management-model#specialtype)|[Technomancer](shr5management-model#technomancer)|[Spellcaster](shr5management-model#spellcaster)|[Adept](shr5management-model#adept)|[CharacterGenerator](shr5management-model#charactergenerator)|[FreeStyleGenerator](shr5management-model#freestylegenerator)|[Shr5Generator](shr5management-model#shr5generator)|[AttributeChange](shr5management-model#attributechange)|[PlayerCharacter](shr5management-model#playercharacter)|[Mudan](shr5management-model#mudan)|[CharacterGroup](shr5management-model#charactergroup)|[Connection](shr5management-model#connection)|[PersonaChange](shr5management-model#personachange)|[PersonaValueChange](shr5management-model#personavaluechange)|[GeneratorStateToEStringMapEntry](shr5management-model#generatorstatetoestringmapentry)|[Advancement](shr5management-model#advancement)|[IncreaseCharacterPart](shr5management-model#increasecharacterpart)|[LifestyleToStartMoney](shr5management-model#lifestyletostartmoney)|[ShrMgmtList](shr5management-model#shrmgmtlist)|[GruntGroup](shr5management-model#gruntgroup)|[GruntMembers](shr5management-model#gruntmembers)|[PlayerManagement](shr5management-model#playermanagement)|[GamemasterManagement](shr5management-model#gamemastermanagement)|[CharacterAdvancementSystem](shr5management-model#characteradvancementsystem)|[Shr5RuleGenerator](shr5management-model#shr5rulegenerator)|[Shr5KarmaGenerator](shr5management-model#shr5karmagenerator)| 



## ManagedCharacter

the managed chracter contains the mudan parts of a character.

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
sex|Sex|1-1|true|
streetCred|EInt|0-1|false|
notoriety|EInt|0-1|false|
notorietyBasic|EInt|0-1|true|
publicAwareness|EInt|0-1|true|
karmaGaint|EInt|0-1|false|
currentKarma|EInt|0-1|false|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
persona|[AbstraktPersona](shr5-model#abstraktpersona)|true|1-1|true|
changes|[Changes](shr5management-model#changes)|true|0-*|true|
chracterSource|[CharacterGenerator](shr5management-model#charactergenerator)|false|1-1|true|Refers the generator.
inventar|[AbstraktGegenstand](shr5-model#abstraktgegenstand)|true|0-*|true|
contracts|[Vertrag](shr5-model#vertrag)|true|0-*|true|
connections|[Connection](shr5management-model#connection)|true|0-*|true|
vehicels|[Fahrzeug](shr5-model#fahrzeug)|true|0-*|true|The vehicles the character owns.
choosenLifestyle|[Lifestyle](shr5-model#lifestyle)|false|1-1|true|The primary lifestyle.
nativeLanguage|[Sprachfertigkeit](shr5-model#sprachfertigkeit)|false|1-1|true|One languageSkill is the nativ language.
generatorSrc|[CharacterGenerator](shr5management-model#charactergenerator)|true|0-1|true|When commited contains the generator.



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## CharacterGeneratorSystem

The basic character generator system defines the advacements system.

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[Quelle](shr5-model#quelle)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
beschreibung|EString|0-1|true|
image|EString|0-1|true|
name|EString|1-1|true|
page|EString|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
srcBook|[SourceBook](shr5-model#sourcebook)|false|0-1|true|
instructions|[GeneratorStateToEStringMapEntry](shr5management-model#generatorstatetoestringmapentry)|true|0-*|true|
lifestyleToStartMoney|[LifestyleToStartMoney](shr5management-model#lifestyletostartmoney)|true|0-*|true|
characterAdvancements|[CharacterAdvancementSystem](shr5management-model#characteradvancementsystem)|false|1-1|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## PrioritySystem

The priority system collects a set of generation options.

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[Quelle](shr5-model#quelle)|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
beschreibung|EString|0-1|true|
image|EString|0-1|true|
name|EString|1-1|true|
page|EString|0-1|true|
karmaPoints|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
srcBook|[SourceBook](shr5-model#sourcebook)|false|0-1|true|
instructions|[GeneratorStateToEStringMapEntry](shr5management-model#generatorstatetoestringmapentry)|true|0-*|true|
lifestyleToStartMoney|[LifestyleToStartMoney](shr5management-model#lifestyletostartmoney)|true|0-*|true|
characterAdvancements|[CharacterAdvancementSystem](shr5management-model#characteradvancementsystem)|false|1-1|true|
priorities|[PriorityCategorie](shr5management-model#prioritycategorie)|true|0-*|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## NonPlayerCharacter

Is used to define npcs.

**all super types :**
|[ManagedCharacter](shr5management-model#managedcharacter)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
sex|Sex|1-1|true|
streetCred|EInt|0-1|false|
notoriety|EInt|0-1|false|
notorietyBasic|EInt|0-1|true|
publicAwareness|EInt|0-1|true|
karmaGaint|EInt|0-1|false|
currentKarma|EInt|0-1|false|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
persona|[AbstraktPersona](shr5-model#abstraktpersona)|true|1-1|true|
changes|[Changes](shr5management-model#changes)|true|0-*|true|
chracterSource|[CharacterGenerator](shr5management-model#charactergenerator)|false|1-1|true|Refers the generator.
inventar|[AbstraktGegenstand](shr5-model#abstraktgegenstand)|true|0-*|true|
contracts|[Vertrag](shr5-model#vertrag)|true|0-*|true|
connections|[Connection](shr5management-model#connection)|true|0-*|true|
vehicels|[Fahrzeug](shr5-model#fahrzeug)|true|0-*|true|The vehicles the character owns.
choosenLifestyle|[Lifestyle](shr5-model#lifestyle)|false|1-1|true|The primary lifestyle.
nativeLanguage|[Sprachfertigkeit](shr5-model#sprachfertigkeit)|false|1-1|true|One languageSkill is the nativ language.
generatorSrc|[CharacterGenerator](shr5management-model#charactergenerator)|true|0-1|true|When commited contains the generator.



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Changes

Keeps track of the changes the character does.

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
date|ShrDate|0-1|true|
karmaCost|EInt|0-1|false|
changeApplied|EBoolean|0-1|true|
dateApplied|ShrDate|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|0-1|true|


**methods**

name | doc
----|---|---|---|---|---
applyChanges|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## KarmaGaint

Simply collects the karma gaint by the character.

**all super types :**
|[Changes](shr5management-model#changes)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
date|ShrDate|0-1|true|
karmaCost|EInt|0-1|false|
changeApplied|EBoolean|0-1|true|
dateApplied|ShrDate|0-1|true|
karma|EInt|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|0-1|true|


**methods**

name | doc
----|---|---|---|---|---
applyChanges|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## FreeStyle

The freestyle system has not values, as the generator has no constrains.

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[Quelle](shr5-model#quelle)|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
beschreibung|EString|0-1|true|
image|EString|0-1|true|
name|EString|1-1|true|
page|EString|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
srcBook|[SourceBook](shr5-model#sourcebook)|false|0-1|true|
instructions|[GeneratorStateToEStringMapEntry](shr5management-model#generatorstatetoestringmapentry)|true|0-*|true|
lifestyleToStartMoney|[LifestyleToStartMoney](shr5management-model#lifestyletostartmoney)|true|0-*|true|
characterAdvancements|[CharacterAdvancementSystem](shr5management-model#characteradvancementsystem)|false|1-1|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## PriorityCategorie

This is the basic categories. They can be used to define a priotity or a cost for an option.

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
categorieName|EString|0-1|true|
cost|EInt|0-1|true|




[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Shr5System

The shr5System describes the values of the different rule factors. 
This is the main description of the character generator system for shr5.
This system defenition is also used for the karma generator.

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[Quelle](shr5-model#quelle)|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|[PrioritySystem](shr5management-model#prioritysystem)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
beschreibung|EString|0-1|true|
image|EString|0-1|true|
name|EString|1-1|true|
page|EString|0-1|true|
karmaPoints|EInt|0-1|true|
karmaToResourceFactor|EInt|1-1|true|The number of resources for one karma. Used by Shr5Generator and the Shr5KarmaGenerator.
karmaToMagicFactor|EInt|1-1|true|For mystical adepts the exchange rate between karma to magic points. Used by Shr5Generator
numberOfMaxAttributes|EInt|1-1|true|The number of attributes as hight as the species maximum. Is used by the hasNotMoreMaxAttributes rule.
knowlegeSkillFactor|EInt|1-1|true|The factor for free knowlege skills at the character generation. Used by Shr5Generator.
charismaToConnectionFactor|EInt|1-1|true|The factor to calculate the conntection points for free. Used by Shr5Generator.
maxResourceToKeep|EInt|1-1|true|The number of money can be keept at the commitment of the character. Used by Shr5Generator and the Shr5KarmaGenerator.
maxKarmaToResources|EInt|1-1|true|The maximum of karma that can be transformed in mones. Used by Shr5Generator and the Shr5KarmaGenerator.
maxKarmaToKeep|EInt|0-1|true|The maximum of karma can be keep at committing the character. Used by Shr5Generator and the Shr5KarmaGenerator.
skillMax|EInt|0-1|true|The max value a skill can have. Is used by the rule hasNoSkillsOverMax.
numberOfSpecalism|EInt|0-1|true|The number of specalicies a character can have. Is used by the hasNotMoreSpecalism rule.
karmaToConnectionFactor|EInt|0-1|true|The factor of Karma for a connection point. Used by the Shr5KarmaGenerator.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
srcBook|[SourceBook](shr5-model#sourcebook)|false|0-1|true|
instructions|[GeneratorStateToEStringMapEntry](shr5management-model#generatorstatetoestringmapentry)|true|0-*|true|
lifestyleToStartMoney|[LifestyleToStartMoney](shr5management-model#lifestyletostartmoney)|true|0-*|true|
characterAdvancements|[CharacterAdvancementSystem](shr5management-model#characteradvancementsystem)|false|1-1|true|
priorities|[PriorityCategorie](shr5management-model#prioritycategorie)|true|0-*|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## MetaType

The generator system option for  a species.

**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
categorieName|EString|0-1|true|
cost|EInt|0-1|true|
specialPoints|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
choosableTypes|[Spezies](shr5-model#spezies)|false|1-1|true|Refers the species to be the option.


**methods**

name | doc
----|---|---|---|---|---
calcSpecialPointsSpend|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Attributes



**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
categorieName|EString|0-1|true|
cost|EInt|0-1|true|
attibutePoints|EInt|1-1|true|



**methods**

name | doc
----|---|---|---|---|---
calcAttributesSpend|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Skill



**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
categorieName|EString|0-1|true|
cost|EInt|0-1|true|
skillPoints|EInt|1-1|true|
groupPoints|EInt|1-1|true|



**methods**

name | doc
----|---|---|---|---|---
calcSkillSpend|
calcGroupSpend|
calcKnowledgeSkillSpend|
calcKnowledgeSkillPoints|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Resourcen



**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
categorieName|EString|0-1|true|
cost|EInt|0-1|true|
resource|EInt|1-1|true|



**methods**

name | doc
----|---|---|---|---|---
calcResourceSpend|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## SpecialType



**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
categorieName|EString|0-1|true|
cost|EInt|0-1|true|
skillValue|EInt|0-1|true|
skillNumber|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
selectableTypes|[EClass](ecore-model#eclass)|false|1-1|true|
selectableSkills|[Fertigkeit](shr5-model#fertigkeit)|false|0-*|true|
selectableSkillGroups|[FertigkeitsGruppe](shr5-model#fertigkeitsgruppe)|false|0-*|true|


**methods**

name | doc
----|---|---|---|---|---
calcSkillsSpend|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Technomancer

The generator system option for a Technomanager.

**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)|[SpecialType](shr5management-model#specialtype)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
categorieName|EString|0-1|true|
cost|EInt|0-1|true|
skillValue|EInt|0-1|true|
skillNumber|EInt|0-1|true|
resonanz|EInt|0-1|true|
complexForms|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
selectableTypes|[EClass](ecore-model#eclass)|false|1-1|true|
selectableSkills|[Fertigkeit](shr5-model#fertigkeit)|false|0-*|true|
selectableSkillGroups|[FertigkeitsGruppe](shr5-model#fertigkeitsgruppe)|false|0-*|true|


**methods**

name | doc
----|---|---|---|---|---
calcSkillsSpend|
calcComplexFormsSpend|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Spellcaster

The generator system option for a spellcaster like magivcan or mystc adept.

**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)|[SpecialType](shr5management-model#specialtype)|[Adept](shr5management-model#adept)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
categorieName|EString|0-1|true|
cost|EInt|0-1|true|
skillValue|EInt|0-1|true|
skillNumber|EInt|0-1|true|
magic|EInt|0-1|true|
spellPoints|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
selectableTypes|[EClass](ecore-model#eclass)|false|1-1|true|
selectableSkills|[Fertigkeit](shr5-model#fertigkeit)|false|0-*|true|
selectableSkillGroups|[FertigkeitsGruppe](shr5-model#fertigkeitsgruppe)|false|0-*|true|


**methods**

name | doc
----|---|---|---|---|---
calcSkillsSpend|
calcPowerPointsSpend|
calcSpellPointsSpend|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Adept

The generator system option for a ki adept.

**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)|[SpecialType](shr5management-model#specialtype)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
categorieName|EString|0-1|true|
cost|EInt|0-1|true|
skillValue|EInt|0-1|true|
skillNumber|EInt|0-1|true|
magic|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
selectableTypes|[EClass](ecore-model#eclass)|false|1-1|true|
selectableSkills|[Fertigkeit](shr5-model#fertigkeit)|false|0-*|true|
selectableSkillGroups|[FertigkeitsGruppe](shr5-model#fertigkeitsgruppe)|false|0-*|true|


**methods**

name | doc
----|---|---|---|---|---
calcSkillsSpend|
calcPowerPointsSpend|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## CharacterGenerator

This is the basic character generator.

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
state|GeneratorState|0-1|true|
characterName|EString|1-1|true|
currentInstruction|EString|0-1|false|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|1-1|true|
generator|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|false|1-1|true|The generator system usesed to build the character.
selectedGroup|[CharacterGroup](shr5management-model#charactergroup)|false|1-1|true|The group the character will be stored in.



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## FreeStyleGenerator



**all super types :**
|[CharacterGenerator](shr5management-model#charactergenerator)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
state|GeneratorState|0-1|true|
characterName|EString|1-1|true|
currentInstruction|EString|0-1|false|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|1-1|true|
generator|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|false|1-1|true|The generator system usesed to build the character.
selectedGroup|[CharacterGroup](shr5management-model#charactergroup)|false|1-1|true|The group the character will be stored in.
freestyleGenerator|[FreeStyle](shr5management-model#freestyle)|false|0-1|false|
selectedPersona|[AbstraktPersona](shr5-model#abstraktpersona)|false|0-1|true|
selectedSpecies|[Spezies](shr5-model#spezies)|false|0-1|true|
selectedType|[EClass](ecore-model#eclass)|false|0-1|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Shr5Generator

This is the core rule generator.

**all super types :**
|[CharacterGenerator](shr5management-model#charactergenerator)|[Shr5RuleGenerator](shr5management-model#shr5rulegenerator)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
state|GeneratorState|0-1|true|
characterName|EString|1-1|true|
currentInstruction|EString|0-1|false|
karmaToResource|EInt|0-1|true|
karmaSpend|EInt|0-1|false|
attributeSpend|EInt|0-1|false|
resourceSpend|EInt|0-1|false|
connectionSpend|EInt|0-1|false|
skillPointSpend|EInt|0-1|false|
specialPointSpend|EInt|0-1|false|
groupPointSpend|EInt|0-1|false|
knownlegePointSpend|EInt|0-1|false|
spellPointSpend|EInt|0-1|false|
startKarma|EInt|0-1|true|
startResources|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|1-1|true|
generator|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|false|1-1|true|The generator system usesed to build the character.
selectedGroup|[CharacterGroup](shr5management-model#charactergroup)|false|1-1|true|The group the character will be stored in.
shr5Generator|[Shr5System](shr5management-model#shr5system)|false|0-1|false|The shr5Generator connects to the system.
resourcen|[Resourcen](shr5management-model#resourcen)|false|1-1|true|
skills|[Skill](shr5management-model#skill)|false|1-1|true|
attribute|[Attributes](shr5management-model#attributes)|false|1-1|true|
metaType|[MetaType](shr5management-model#metatype)|false|1-1|true|
magic|[SpecialType](shr5management-model#specialtype)|false|1-1|true|


**methods**

name | doc
----|---|---|---|---|---
hasSpendAllPoints|The basic rule indicating not all is satified.
hasNotMoreMaxAttributes|Not more that shr5System.numberOfMaxAttributes with a vaule higer the default max.
hasNoSkillsOverMax|No skills over the shr5System.skillMax.
hasNotMoreSpecalism|Not more that shr5System.numberSpecalism for one skill.
hasNoAttributesOverSpeciesAtt|No attribute over the defined species max value. There could be an exception defined by a modificator with the species max attributes.
hasCategoryOnlyOnce|Check if the categies are correct.
hasNotMoreMaxAttributes|
hasSpendAllAttributesPoints|Checks if all attribute points are spend.
hasSpendAllSkillPoints|
hasSpendAllSpecialPoints|
hasSpendAllSpecialTypePoints|
hasSpendAllConnectionPoints|
hasSpendAllResourcePoints|
hasSpendAllMagicSkillsPoints|
hasSpendAllMagicPoints|
hasSpendAllGroupPoints|
hasSpendAllKnowlegeSkillPoints|
hasSpendAllKarmaPoints|
hasSpendAllSpellPoints|
hasSpendAllPowerPoints|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## AttributeChange

This change defines an attribute change.

**all super types :**
|[Changes](shr5management-model#changes)|[PersonaValueChange](shr5management-model#personavaluechange)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
date|ShrDate|0-1|true|
karmaCost|EInt|0-1|false|
changeApplied|EBoolean|0-1|true|
dateApplied|ShrDate|0-1|true|
from|EInt|1-1|true|
to|EInt|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|0-1|true|
attibute|[EAttribute](ecore-model#eattribute)|false|0-1|true|


**methods**

name | doc
----|---|---|---|---|---
applyChanges|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## PlayerCharacter



**all super types :**
|[ManagedCharacter](shr5management-model#managedcharacter)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
sex|Sex|1-1|true|
streetCred|EInt|0-1|false|
notoriety|EInt|0-1|false|
notorietyBasic|EInt|0-1|true|
publicAwareness|EInt|0-1|true|
karmaGaint|EInt|0-1|false|
currentKarma|EInt|0-1|false|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
persona|[AbstraktPersona](shr5-model#abstraktpersona)|true|1-1|true|
changes|[Changes](shr5management-model#changes)|true|0-*|true|
chracterSource|[CharacterGenerator](shr5management-model#charactergenerator)|false|1-1|true|Refers the generator.
inventar|[AbstraktGegenstand](shr5-model#abstraktgegenstand)|true|0-*|true|
contracts|[Vertrag](shr5-model#vertrag)|true|0-*|true|
connections|[Connection](shr5management-model#connection)|true|0-*|true|
vehicels|[Fahrzeug](shr5-model#fahrzeug)|true|0-*|true|The vehicles the character owns.
choosenLifestyle|[Lifestyle](shr5-model#lifestyle)|false|1-1|true|The primary lifestyle.
nativeLanguage|[Sprachfertigkeit](shr5-model#sprachfertigkeit)|false|1-1|true|One languageSkill is the nativ language.
generatorSrc|[CharacterGenerator](shr5management-model#charactergenerator)|true|0-1|true|When commited contains the generator.



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Mudan

The generator system option for a simple mudan character.

**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)|[SpecialType](shr5management-model#specialtype)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
categorieName|EString|0-1|true|
cost|EInt|0-1|true|
skillValue|EInt|0-1|true|
skillNumber|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
selectableTypes|[EClass](ecore-model#eclass)|false|1-1|true|
selectableSkills|[Fertigkeit](shr5-model#fertigkeit)|false|0-*|true|
selectableSkillGroups|[FertigkeitsGruppe](shr5-model#fertigkeitsgruppe)|false|0-*|true|


**methods**

name | doc
----|---|---|---|---|---
calcSkillsSpend|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## CharacterGroup

The character group us used to contains the characters.

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
beschreibung|EString|0-1|true|
image|EString|0-1|true|
name|EString|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
members|[ManagedCharacter](shr5management-model#managedcharacter)|true|0-*|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Connection

A connection refers to a managed character and has the loy and influence value.

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
influence|EInt|0-1|true|
loyality|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|1-1|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## PersonaChange



**all super types :**
|[Changes](shr5management-model#changes)|[PersonaValueChange](shr5management-model#personavaluechange)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
date|ShrDate|0-1|true|
karmaCost|EInt|0-1|false|
changeApplied|EBoolean|0-1|true|
dateApplied|ShrDate|0-1|true|
from|EInt|1-1|true|
to|EInt|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|0-1|true|
changeable|[Erlernbar](shr5-model#erlernbar)|false|1-1|true|


**methods**

name | doc
----|---|---|---|---|---
applyChanges|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## PersonaValueChange



**all super types :**
|[Changes](shr5management-model#changes)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
date|ShrDate|0-1|true|
karmaCost|EInt|0-1|false|
changeApplied|EBoolean|0-1|true|
dateApplied|ShrDate|0-1|true|
from|EInt|1-1|true|
to|EInt|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|0-1|true|


**methods**

name | doc
----|---|---|---|---|---
applyChanges|

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## GeneratorStateToEStringMapEntry



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
key|GeneratorState|1-1|true|
value|EString|1-1|true|




[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Advancement



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
karmaFactor|EInt|1-1|true|




[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## IncreaseCharacterPart



**all super types :**
|[Advancement](shr5management-model#advancement)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
karmaFactor|EInt|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
type|[EClass](ecore-model#eclass)|false|1-1|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## LifestyleToStartMoney



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
numberOfW|EInt|0-1|true|
moneyFactor|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
lifeStyles|[Lifestyle](shr5-model#lifestyle)|false|0-*|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## ShrMgmtList



**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
beschreibung|EString|0-1|true|
image|EString|0-1|true|
name|EString|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
entries|[EObject](ecore-model#eobject)|true|0-*|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## GruntGroup

This is a grunt group.

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
beschreibung|EString|0-1|true|
image|EString|0-1|true|
name|EString|1-1|true|
professionalRating|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
members|[GruntMembers](shr5management-model#gruntmembers)|true|0-*|true|
leader|[GruntMembers](shr5management-model#gruntmembers)|true|1-1|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## GruntMembers

This decribes the members of a grunt group. So this defines a group of simular characters.

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
count|EInt|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
nsc|[NonPlayerCharacter](shr5management-model#nonplayercharacter)|false|1-1|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## PlayerManagement

The player management comtaints character groups and generators.

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
beschreibung|EString|0-1|true|
image|EString|0-1|true|
name|EString|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
groups|[CharacterGroup](shr5management-model#charactergroup)|true|0-*|true|
generators|[CharacterGenerator](shr5management-model#charactergenerator)|true|0-*|true|
entries|[PlayerManagement](shr5management-model#playermanagement)|true|0-*|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## GamemasterManagement

The gemmaster manager contains more stuff only interessting for gamemaster.

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[PlayerManagement](shr5management-model#playermanagement)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
beschreibung|EString|0-1|true|
image|EString|0-1|true|
name|EString|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
groups|[CharacterGroup](shr5management-model#charactergroup)|true|0-*|true|
generators|[CharacterGenerator](shr5management-model#charactergenerator)|true|0-*|true|
entries|[PlayerManagement](shr5management-model#playermanagement)|true|0-*|true|
grunts|[GruntGroup](shr5management-model#gruntgroup)|true|0-*|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## CharacterAdvancementSystem



**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
beschreibung|EString|0-1|true|
image|EString|0-1|true|
name|EString|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
characterAdvancements|[Advancement](shr5management-model#advancement)|true|0-*|true|



[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Shr5RuleGenerator

The shr5 rule generator collects the main rules for all character generation.

**all super types :**
|[CharacterGenerator](shr5management-model#charactergenerator)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
state|GeneratorState|0-1|true|
characterName|EString|1-1|true|
currentInstruction|EString|0-1|false|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|1-1|true|
generator|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|false|1-1|true|The generator system usesed to build the character.
selectedGroup|[CharacterGroup](shr5management-model#charactergroup)|false|1-1|true|The group the character will be stored in.
shr5Generator|[Shr5System](shr5management-model#shr5system)|false|0-1|false|The shr5Generator connects to the system.


**methods**

name | doc
----|---|---|---|---|---
hasSpendAllPoints|The basic rule indicating not all is satified.
hasNotMoreMaxAttributes|Not more that shr5System.numberOfMaxAttributes with a vaule higer the default max.
hasNoSkillsOverMax|No skills over the shr5System.skillMax.
hasNotMoreSpecalism|Not more that shr5System.numberSpecalism for one skill.
hasNoAttributesOverSpeciesAtt|No attribute over the defined species max value. There could be an exception defined by a modificator with the species max attributes.

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))

## Shr5KarmaGenerator

The karma generator supports only two choises, one for the meta type and another for the persona type. All other changes are direcly handled throu karama.

**all super types :**
|[CharacterGenerator](shr5management-model#charactergenerator)|[Shr5RuleGenerator](shr5management-model#shr5rulegenerator)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
state|GeneratorState|0-1|true|
characterName|EString|1-1|true|
currentInstruction|EString|0-1|false|
karmaToResource|EInt|0-1|true|
karmaSpend|EInt|0-1|false|
resourceSpend|EInt|0-1|false|
startKarma|EInt|0-1|true|
startResources|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|1-1|true|
generator|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|false|1-1|true|The generator system usesed to build the character.
selectedGroup|[CharacterGroup](shr5management-model#charactergroup)|false|1-1|true|The group the character will be stored in.
shr5Generator|[Shr5System](shr5management-model#shr5system)|false|0-1|false|The shr5Generator connects to the system.
metaType|[MetaType](shr5management-model#metatype)|false|1-1|true|The selected species.
characterConcept|[SpecialType](shr5management-model#specialtype)|false|1-1|true|The character concept.


**methods**

name | doc
----|---|---|---|---|---
hasSpendAllPoints|The basic rule indicating not all is satified.
hasNotMoreMaxAttributes|Not more that shr5System.numberOfMaxAttributes with a vaule higer the default max.
hasNoSkillsOverMax|No skills over the shr5System.skillMax.
hasNotMoreSpecalism|Not more that shr5System.numberSpecalism for one skill.
hasNoAttributesOverSpeciesAtt|No attribute over the defined species max value. There could be an exception defined by a modificator with the species max attributes.
hasSpendAllKarmaPoints|Checks if all karma points are spended.

[_back to top_]((ecore-model#concret-classes-in-the-model-ecore))


