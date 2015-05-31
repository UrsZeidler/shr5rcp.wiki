# concret classes in the model shr5Management

## all CharacterGeneratorSystem

* [FreeStyle](shr5management-model#freestyle)
* [Shr5System](shr5management-model#shr5system)
* [LifeModulesSystem](shr5management-model#lifemodulessystem)


The Systems used to create characters.

## all Changes

* [KarmaGaint](shr5management-model#karmagaint)
* [AttributeChange](shr5management-model#attributechange)
* [PersonaChange](shr5management-model#personachange)
* [PersonaMartialArtChange](shr5management-model#personamartialartchange)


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
* [SumToTenGenerator](shr5management-model#sumtotengenerator)
* [LifeModulesGenerator](shr5management-model#lifemodulesgenerator)
* [Shr5KarmaGenerator](shr5management-model#shr5karmagenerator)


The character generators.

# all classes

The complete list of all EClasses in this package.

|[ManagedCharacter](shr5management-model#managedcharacter)|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|[PrioritySystem](shr5management-model#prioritysystem)|[NonPlayerCharacter](shr5management-model#nonplayercharacter)|[Changes](shr5management-model#changes)|[KarmaGaint](shr5management-model#karmagaint)|[FreeStyle](shr5management-model#freestyle)|[PriorityCategorie](shr5management-model#prioritycategorie)|[Shr5System](shr5management-model#shr5system)|[MetaType](shr5management-model#metatype)|[Attributes](shr5management-model#attributes)|[Skill](shr5management-model#skill)|[Resourcen](shr5management-model#resourcen)|[SpecialType](shr5management-model#specialtype)|[Technomancer](shr5management-model#technomancer)|[Spellcaster](shr5management-model#spellcaster)|[Adept](shr5management-model#adept)|[CharacterGenerator](shr5management-model#charactergenerator)|[FreeStyleGenerator](shr5management-model#freestylegenerator)|[Shr5Generator](shr5management-model#shr5generator)|[AttributeChange](shr5management-model#attributechange)|[PlayerCharacter](shr5management-model#playercharacter)|[Mudan](shr5management-model#mudan)|[CharacterGroup](shr5management-model#charactergroup)|[Connection](shr5management-model#connection)|[PersonaChange](shr5management-model#personachange)|[PersonaValueChange](shr5management-model#personavaluechange)|[GeneratorStateToEStringMapEntry](shr5management-model#generatorstatetoestringmapentry)|[Advancement](shr5management-model#advancement)|[IncreaseCharacterPart](shr5management-model#increasecharacterpart)|[LifestyleToStartMoney](shr5management-model#lifestyletostartmoney)|[GruntGroup](shr5management-model#gruntgroup)|[GruntMembers](shr5management-model#gruntmembers)|[PlayerManagement](shr5management-model#playermanagement)|[GamemasterManagement](shr5management-model#gamemastermanagement)|[CharacterAdvancementSystem](shr5management-model#characteradvancementsystem)|[Shr5RuleGenerator](shr5management-model#shr5rulegenerator)|[KarmaGenerator](shr5management-model#karmagenerator)|[QuellenConstrain](shr5management-model#quellenconstrain)|[Pack](shr5management-model#pack)|[CharacterDiary](shr5management-model#characterdiary)|[DiaryEntry](shr5management-model#diaryentry)|[ContractPayment](shr5management-model#contractpayment)|[CharacterChange](shr5management-model#characterchange)|[SumToTenGenerator](shr5management-model#sumtotengenerator)|[LifeModulesGenerator](shr5management-model#lifemodulesgenerator)|[LifeModulesSystem](shr5management-model#lifemodulessystem)|[LifeModule](shr5management-model#lifemodule)|[ModuleChange](shr5management-model#modulechange)|[ModuleSkillChange](shr5management-model#moduleskillchange)|[ModuleTeachableChange](shr5management-model#moduleteachablechange)|[ModuleAttributeChange](shr5management-model#moduleattributechange)|[ModuleFeatureChange](shr5management-model#modulefeaturechange)|[ModuleSkillGroupChange](shr5management-model#moduleskillgroupchange)|[ModuleTypeChange](shr5management-model#moduletypechange)|[Shr5KarmaGenerator](shr5management-model#shr5karmagenerator)|[TrainingRate](shr5management-model#trainingrate)|[RangeTableEntry](shr5management-model#rangetableentry)|[RangeTable](shr5management-model#rangetable)|[TrainingsTime](shr5management-model#trainingstime)|[PersonaMartialArtChange](shr5management-model#personamartialartchange)|[TrainingRange](shr5management-model#trainingrange)| 



## ManagedCharacter

 kind  |
---|
Abstract|	


the managed chracter contains the mudan parts of a character.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
sex|[Sex](shr5management-model#sex)|1-1|true|
streetCred|EInt|0-1|false|
notoriety|EInt|0-1|false|
notorietyBasic|EInt|0-1|true|
publicAwareness|EInt|0-1|true|
karmaGaint|EInt|0-1|false|The karma the characters has currenly at his disposal.
currentKarma|EInt|0-1|false|The complete karma the character has gained over the time.
height|EInt|0-1|true|The height in cm.
dateofbirth|[ShrDate](shr5-model#shrdate)|0-1|true|The date of the birth.
weight|EInt|0-1|true|The weight in kg.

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



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## CharacterGeneratorSystem

 kind  |
---|
Abstract|	


The basic character generator system defines the advacements system.

**direct super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[Quelle](shr5-model#quelle)|

**all super types :**
|[Identifiable](shr5-model#identifiable)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
instructions|[GeneratorStateToEStringMapEntry](shr5management-model#generatorstatetoestringmapentry)|true|0-*|true|
lifestyleToStartMoney|[LifestyleToStartMoney](shr5management-model#lifestyletostartmoney)|true|0-*|true|
characterAdvancements|[CharacterAdvancementSystem](shr5management-model#characteradvancementsystem)|false|1-1|true|
additionalConstrains|[QuellenConstrain](shr5management-model#quellenconstrain)|true|0-*|true|A system can define additional constrains for elements.



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## PrioritySystem

 kind  |
---|
Abstract|	


The priority system collects a set of generation options.

**direct super types :**
|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[Identifiable](shr5-model#identifiable)|[Quelle](shr5-model#quelle)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
karmaPoints|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
priorities|[PriorityCategorie](shr5management-model#prioritycategorie)|true|0-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## NonPlayerCharacter

 kind  |
---|
![NonPlayerCharacter](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/NonPlayerCharacter.gif) Concrete|


Is used to define npcs.

**direct super types :**
|[ManagedCharacter](shr5management-model#managedcharacter)|





[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Changes

 kind  |
---|
Abstract|	


Keeps track of the changes the character does.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
date|[ShrDate](shr5-model#shrdate)|0-1|true|
karmaCost|EInt|0-1|false|
changeApplied|EBoolean|0-1|true|
dateApplied|[ShrDate](shr5-model#shrdate)|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|0-1|true|


**methods**

name | doc
----|---|---|---|---|---
applyChanges|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## KarmaGaint

 kind  |
---|
![KarmaGaint](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/KarmaGaint.gif) Concrete|


Simply collects the karma gaint by the character.

**direct super types :**
|[Changes](shr5management-model#changes)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
karma|EInt|1-1|true|




[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## FreeStyle

 kind  |
---|
![FreeStyle](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/FreeStyle.gif) Concrete|


The freestyle system has not values, as the generator has no constrains.

**direct super types :**
|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[Identifiable](shr5-model#identifiable)|[Quelle](shr5-model#quelle)| 




[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## PriorityCategorie

 kind  |
---|
Abstract|	


This is the basic categories. They can be used to define a priotity or a cost for an option.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
categorieName|EString|0-1|true|
cost|EInt|0-1|true|




[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Shr5System

 kind  |
---|
![Shr5System](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Shr5System.gif) Concrete|


The shr5System describes the values of the different rule factors. 
This is the main description of the character generator system for shr5.
This system defenition is also used for the karma generator.

**direct super types :**
|[PrioritySystem](shr5management-model#prioritysystem)|

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[Identifiable](shr5-model#identifiable)|[Quelle](shr5-model#quelle)|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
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
boundSprititServiceCost|EInt|0-1|true|THis is the cost for a service of a bound spirit at chracter creation.
maxConnectionRating|EInt|0-1|true|
freeMartialArtTechniques|EInt|0-1|true|The number of techniques the character gets without karma costs.
maxMartialArtStyles|EInt|0-1|true|The max style a character can choose at creatation.
sumToTenValue|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
applicableGenerators|[EClass](ecore-model#eclass)|false|0-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## MetaType

 kind  |
---|
![MetaType](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/MetaType.gif) Concrete|


The generator system option for  a species.

**direct super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
specialPoints|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
choosableTypes|[Spezies](shr5-model#spezies)|false|1-1|true|Refers the species to be the option.


**methods**

name | doc
----|---|---|---|---|---
calcSpecialPointsSpend|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Attributes

 kind  |
---|
![Attributes](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Attributes.gif) Concrete|




**direct super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
attibutePoints|EInt|1-1|true|



**methods**

name | doc
----|---|---|---|---|---
calcAttributesSpend|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Skill

 kind  |
---|
![Skill](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Skill.gif) Concrete|




**direct super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
skillPoints|EInt|1-1|true|
groupPoints|EInt|1-1|true|



**methods**

name | doc
----|---|---|---|---|---
calcSkillSpend|
calcGroupSpend|
calcKnowledgeSkillSpend|
calcKnowledgeSkillPoints|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Resourcen

 kind  |
---|
![Resourcen](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Resourcen.gif) Concrete|




**direct super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
resource|EInt|1-1|true|



**methods**

name | doc
----|---|---|---|---|---
calcResourceSpend|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## SpecialType

 kind  |
---|
Abstract|	




**direct super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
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

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Technomancer

 kind  |
---|
![Technomancer](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Technomancer.gif) Concrete|


The generator system option for a Technomanager.

**direct super types :**
|[SpecialType](shr5management-model#specialtype)|

**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
resonanz|EInt|0-1|true|
complexForms|EInt|0-1|true|



**methods**

name | doc
----|---|---|---|---|---
calcComplexFormsSpend|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Spellcaster

 kind  |
---|
![Spellcaster](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Spellcaster.gif) Concrete|


The generator system option for a spellcaster like magivcan or mystc adept.

**direct super types :**
|[Adept](shr5management-model#adept)|

**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)|[SpecialType](shr5management-model#specialtype)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
spellPoints|EInt|0-1|true|



**methods**

name | doc
----|---|---|---|---|---
calcSpellPointsSpend|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Adept

 kind  |
---|
![Adept](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Adept.gif) Concrete|


The generator system option for a ki adept.

**direct super types :**
|[SpecialType](shr5management-model#specialtype)|

**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
magic|EInt|0-1|true|



**methods**

name | doc
----|---|---|---|---|---
calcPowerPointsSpend|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## CharacterGenerator

 kind  |
---|
Abstract|	


This is the basic character generator.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
state|[GeneratorState](shr5management-model#generatorstate)|0-1|true|
characterName|EString|1-1|true|
currentInstruction|EString|0-1|false|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|1-1|true|
generator|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|false|1-1|true|The generator system usesed to build the character.
selectedGroup|[CharacterGroup](shr5management-model#charactergroup)|false|1-1|true|The group the character will be stored in.



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## FreeStyleGenerator

 kind  |
---|
![FreeStyleGenerator](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/FreeStyleGenerator.gif) Concrete|




**direct super types :**
|[CharacterGenerator](shr5management-model#charactergenerator)|


**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
freestyleGenerator|[FreeStyle](shr5management-model#freestyle)|false|0-1|false|
selectedPersona|[AbstraktPersona](shr5-model#abstraktpersona)|false|0-1|true|
selectedSpecies|[Spezies](shr5-model#spezies)|false|0-1|true|
selectedType|[EClass](ecore-model#eclass)|false|0-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Shr5Generator

 kind  |
---|
![Shr5Generator](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Shr5Generator.gif) Concrete|


This is the core rule generator.

**direct super types :**
|[Shr5RuleGenerator](shr5management-model#shr5rulegenerator)|

**all super types :**
|[CharacterGenerator](shr5management-model#charactergenerator)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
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
resourcen|[Resourcen](shr5management-model#resourcen)|false|1-1|true|
skills|[Skill](shr5management-model#skill)|false|1-1|true|
attribute|[Attributes](shr5management-model#attributes)|false|1-1|true|
metaType|[MetaType](shr5management-model#metatype)|false|1-1|true|
magic|[SpecialType](shr5management-model#specialtype)|false|1-1|true|


**methods**

name | doc
----|---|---|---|---|---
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

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## AttributeChange

 kind  |
---|
![AttributeChange](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/AttributeChange.gif) Concrete|


This change defines an attribute change.

**direct super types :**
|[PersonaValueChange](shr5management-model#personavaluechange)|

**all super types :**
|[Changes](shr5management-model#changes)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
attibute|[EAttribute](ecore-model#eattribute)|false|0-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## PlayerCharacter

 kind  |
---|
![PlayerCharacter](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/PlayerCharacter.gif) Concrete|




**direct super types :**
|[ManagedCharacter](shr5management-model#managedcharacter)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
age|EInt|0-1|false|When the diary is used, the age is calculated by the character date.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
diary|[CharacterDiary](shr5management-model#characterdiary)|true|1-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Mudan

 kind  |
---|
![Mudan](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Mudan.gif) Concrete|


The generator system option for a simple mudan character.

**direct super types :**
|[SpecialType](shr5management-model#specialtype)|

**all super types :**
|[PriorityCategorie](shr5management-model#prioritycategorie)| 




[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## CharacterGroup

 kind  |
---|
![CharacterGroup](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/CharacterGroup.gif) Concrete|


The character group us used to contains the characters.

**direct super types :**
|[Beschreibbar](shr5-model#beschreibbar)|


**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
members|[ManagedCharacter](shr5management-model#managedcharacter)|true|0-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Connection

 kind  |
---|
![Connection](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Connection.gif) Concrete|


A connection refers to a managed character and has the loy and influence value.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
influence|EInt|0-1|true|
loyality|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|1-1|true|The linked character.



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## PersonaChange

 kind  |
---|
![PersonaChange](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/PersonaChange.gif) Concrete|




**direct super types :**
|[PersonaValueChange](shr5management-model#personavaluechange)|

**all super types :**
|[Changes](shr5management-model#changes)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
changeable|[Erlernbar](shr5-model#erlernbar)|false|1-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## PersonaValueChange

 kind  |
---|
Abstract|	




**direct super types :**
|[Changes](shr5management-model#changes)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
from|EInt|1-1|true|
to|EInt|1-1|true|




[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## GeneratorStateToEStringMapEntry

 kind  |
---|
![GeneratorStateToEStringMapEntry](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/GeneratorStateToEStringMapEntry.gif) Concrete|






**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
key|[GeneratorState](shr5management-model#generatorstate)|1-1|true|
value|EString|1-1|true|




[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Advancement

 kind  |
---|
Abstract|	






**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
karmaFactor|EInt|1-1|true|




[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## IncreaseCharacterPart

 kind  |
---|
![IncreaseCharacterPart](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/IncreaseCharacterPart.gif) Concrete|


The type is defined by the eclass of the persona part and need to be a Erlernbar or an attribute.

**direct super types :**
|[Advancement](shr5management-model#advancement)|[RangeTable](shr5management-model#rangetable)|


**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
type|[EClass](ecore-model#eclass)|false|1-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## LifestyleToStartMoney

 kind  |
---|
![LifestyleToStartMoney](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/LifestyleToStartMoney.gif) Concrete|






**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
numberOfW|EInt|0-1|true|The number of d6 to define the start money.
moneyFactor|EInt|0-1|true|The factor for the start money.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
lifeStyles|[Lifestyle](shr5-model#lifestyle)|false|0-*|true|A list of lifestyles this lifestyle to money description applies to.



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## GruntGroup

 kind  |
---|
![GruntGroup](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/GruntGroup.gif) Concrete|


This is a grunt group.

**direct super types :**
|[Beschreibbar](shr5-model#beschreibbar)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
professionalRating|EInt|0-1|true|The professional rating of this grunt group.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
members|[GruntMembers](shr5management-model#gruntmembers)|true|0-*|true|
leader|[GruntMembers](shr5management-model#gruntmembers)|true|1-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## GruntMembers

 kind  |
---|
![GruntMembers](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/GruntMembers.gif) Concrete|


This decribes the members of a grunt group. So this defines a group of simular characters.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
count|EInt|1-1|true|The number of npcs.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
nsc|[NonPlayerCharacter](shr5management-model#nonplayercharacter)|false|1-1|true|The npc of the grunt members.



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## PlayerManagement

 kind  |
---|
![PlayerManagement](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/PlayerManagement.gif) Concrete|


The player management comtaints character groups and generators.

**direct super types :**
|[Beschreibbar](shr5-model#beschreibbar)|


**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
groups|[CharacterGroup](shr5management-model#charactergroup)|true|0-*|true|
generators|[CharacterGenerator](shr5management-model#charactergenerator)|true|0-*|true|
entries|[PlayerManagement](shr5management-model#playermanagement)|true|0-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## GamemasterManagement

 kind  |
---|
![GamemasterManagement](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/GamemasterManagement.gif) Concrete|


The gemmaster manager contains more stuff only interessting for gamemaster.

**direct super types :**
|[PlayerManagement](shr5management-model#playermanagement)|

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
grunts|[GruntGroup](shr5management-model#gruntgroup)|true|0-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## CharacterAdvancementSystem

 kind  |
---|
![CharacterAdvancementSystem](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/CharacterAdvancementSystem.gif) Concrete|




**direct super types :**
|[Beschreibbar](shr5-model#beschreibbar)|


**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
characterAdvancements|[Advancement](shr5management-model#advancement)|true|0-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Shr5RuleGenerator

 kind  |
---|
Abstract|	


The shr5 rule generator collects the main rules for all character generation.

**direct super types :**
|[CharacterGenerator](shr5management-model#charactergenerator)|


**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
allowedSources|[SourceBook](shr5-model#sourcebook)|false|0-*|true|A list of sources which are allowed when building a character.


**methods**

name | doc
----|---|---|---|---|---
hasSpendAllPoints|The basic rule indicating not all is satified.
hasNotMoreMaxAttributes|Not more that shr5System.numberOfMaxAttributes with a vaule higer the default max.
hasNoSkillsOverMax|No skills over the shr5System.skillMax.
hasNotMoreSpecalism|Not more that shr5System.numberSpecalism for one skill.
hasNoAttributesOverSpeciesAtt|No attribute over the defined species max value. There could be an exception defined by a modificator with the species max attributes.
hasNoConstrainVoilation|No attribute over the defined species max value. There could be an exception defined by a modificator with the species max attributes.
hasLifestyleChoosen|No attribute over the defined species max value. There could be an exception defined by a modificator with the species max attributes.
hasOnlyAllowedSources|No attribute over the defined species max value. There could be an exception defined by a modificator with the species max attributes.
hasKiPowerOverLimit|Check for the kipowers, not more as magic.
hasBasicViolations|Check for change the type or the species, wich is possible.

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## KarmaGenerator

 kind  |
---|
Abstract|	


The karma generator supports only two choises, one for the meta type and another for the persona type. All other changes are direcly handled throu karama.

**direct super types :**
|[Shr5RuleGenerator](shr5management-model#shr5rulegenerator)|

**all super types :**
|[CharacterGenerator](shr5management-model#charactergenerator)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
karmaToResource|EInt|0-1|true|
karmaSpend|EInt|0-1|false|
resourceSpend|EInt|0-1|false|
startKarma|EInt|0-1|true|
startResources|EInt|0-1|true|
choiseKarmaCost|EInt|0-1|false|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
metaType|[MetaType](shr5management-model#metatype)|false|1-1|true|The selected species.
characterConcept|[SpecialType](shr5management-model#specialtype)|false|1-1|true|The character concept.


**methods**

name | doc
----|---|---|---|---|---
hasSpendAllKarmaPoints|Checks if all karma points are spended.
hasSpendAllResources|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## QuellenConstrain

 kind  |
---|
![QuellenConstrain](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/QuellenConstrain.gif) Concrete|


Defines a constrain for the source element by holding a list of other elements and an constrain type.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
constrainType|[QuellenConstrainType](shr5management-model#quellenconstraintype)|0-1|true|The kind of constrain, like not Together ...

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
source|[Quelle](shr5-model#quelle)|false|1-1|true|The source object for this constraint.
targets|[Quelle](shr5-model#quelle)|false|0-*|true|A list of objects applying the constrain.



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Pack

 kind  |
---|
![Pack](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Pack.gif) Concrete|


A pack is used in the generation process, to speed up somes choises. It contains a set of things.

**direct super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[Quelle](shr5-model#quelle)|[GeldWert](shr5-model#geldwert)|

**all super types :**
|[Identifiable](shr5-model#identifiable)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
items|[Quelle](shr5-model#quelle)|true|0-*|true|The list of items this pack contains.



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## CharacterDiary

 kind  |
---|
![CharacterDiary](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/CharacterDiary.gif) Concrete|


Holds the data of the diary and the current time.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
characterDate|[ShrDate](shr5-model#shrdate)|0-1|true|The current date for the character, should be at lest the last entry of the diary. it is used for caculation of the contract payments.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
entries|[DiaryEntry](shr5management-model#diaryentry)|true|0-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## DiaryEntry

 kind  |
---|
![DiaryEntry](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/DiaryEntry.gif) Concrete|


Can hold a message and a date.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
date|[ShrDate](shr5-model#shrdate)|0-1|true|
message|EString|0-1|true|




[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## ContractPayment

 kind  |
---|
![ContractPayment](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/ContractPayment.gif) Concrete|




**direct super types :**
|[DiaryEntry](shr5management-model#diaryentry)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
payed|EBoolean|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
contractToPay|[Vertrag](shr5-model#vertrag)|false|1-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## CharacterChange

 kind  |
---|
![CharacterChange](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/CharacterChange.gif) Concrete|




**direct super types :**
|[DiaryEntry](shr5management-model#diaryentry)|


**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
change|[Changes](shr5management-model#changes)|false|1-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## SumToTenGenerator

 kind  |
---|
![SumToTenGenerator](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/SumToTenGenerator.gif) Concrete|




**direct super types :**
|[Shr5Generator](shr5management-model#shr5generator)|

**all super types :**
|[CharacterGenerator](shr5management-model#charactergenerator)|[Shr5RuleGenerator](shr5management-model#shr5rulegenerator)| 



**methods**

name | doc
----|---|---|---|---|---
hasSumToTen|Check if the categies are correct.

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## LifeModulesGenerator

 kind  |
---|
![LifeModulesGenerator](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/LifeModulesGenerator.gif) Concrete|




**direct super types :**
|[KarmaGenerator](shr5management-model#karmagenerator)|

**all super types :**
|[CharacterGenerator](shr5management-model#charactergenerator)|[Shr5RuleGenerator](shr5management-model#shr5rulegenerator)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
moduleKarmaCost|EInt|0-1|false|
startingAge|EInt|0-1|false|The calculated age the character is starting with.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
nationality|[LifeModule](shr5management-model#lifemodule)|false|1-1|true|The selected nationality module, it is requiered.
formativeYears|[LifeModule](shr5management-model#lifemodule)|false|1-1|true|The selected formative years module, it is requiered.
teenYears|[LifeModule](shr5management-model#lifemodule)|false|1-1|true|The selected teen years module, it is requiered.
furtherEducation|[LifeModule](shr5management-model#lifemodule)|false|0-1|true|
realLife|[LifeModule](shr5management-model#lifemodule)|false|1-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## LifeModulesSystem

 kind  |
---|
![LifeModulesSystem](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/LifeModulesSystem.gif) Concrete|




**direct super types :**
|[Shr5System](shr5management-model#shr5system)|

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[Identifiable](shr5-model#identifiable)|[Quelle](shr5-model#quelle)|[CharacterGeneratorSystem](shr5management-model#charactergeneratorsystem)|[PrioritySystem](shr5management-model#prioritysystem)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
knowlegeSkillMax|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
modules|[LifeModule](shr5management-model#lifemodule)|true|0-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## LifeModule

 kind  |
---|
![LifeModule](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/LifeModule.gif) Concrete|




**direct super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[Quelle](shr5-model#quelle)|

**all super types :**
|[Identifiable](shr5-model#identifiable)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
karmaCost|EInt|1-1|true|
moduleType|[LifeModuleType](shr5management-model#lifemoduletype)|0-1|true|
time|EInt|0-1|true|The time in years, can be zero.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
characterChanges|[ModuleChange](shr5management-model#modulechange)|true|0-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## ModuleChange

 kind  |
---|
Abstract|	









[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## ModuleSkillChange

 kind  |
---|
![ModuleSkillChange](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/ModuleSkillChange.gif) Concrete|




**direct super types :**
|[ModuleTypeChange](shr5management-model#moduletypechange)|

**all super types :**
|[ModuleChange](shr5management-model#modulechange)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
skill|[Fertigkeit](shr5-model#fertigkeit)|false|0-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## ModuleTeachableChange

 kind  |
---|
![ModuleTeachableChange](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/ModuleTeachableChange.gif) Concrete|


Will be used for the quallities, specalism ...

**direct super types :**
|[ModuleTypeChange](shr5management-model#moduletypechange)|

**all super types :**
|[ModuleChange](shr5management-model#modulechange)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
teachable|[Erlernbar](shr5-model#erlernbar)|false|0-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## ModuleAttributeChange

 kind  |
---|
![ModuleAttributeChange](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/ModuleAttributeChange.gif) Concrete|


Define an attribute change.

**direct super types :**
|[ModuleTypeChange](shr5management-model#moduletypechange)|

**all super types :**
|[ModuleChange](shr5management-model#modulechange)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
attribute|[EAttribute](ecore-model#eattribute)|false|1-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## ModuleFeatureChange

 kind  |
---|
![ModuleFeatureChange](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/ModuleFeatureChange.gif) Concrete|


Set a feature like native language to the given value.

**direct super types :**
|[ModuleChange](shr5management-model#modulechange)|


**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
feature|[EReference](ecore-model#ereference)|false|0-1|true|
value|[EObject](ecore-model#eobject)|false|0-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## ModuleSkillGroupChange

 kind  |
---|
![ModuleSkillGroupChange](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/ModuleSkillGroupChange.gif) Concrete|




**direct super types :**
|[ModuleTypeChange](shr5management-model#moduletypechange)|

**all super types :**
|[ModuleChange](shr5management-model#modulechange)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
skillGroup|[FertigkeitsGruppe](shr5-model#fertigkeitsgruppe)|false|0-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## ModuleTypeChange

 kind  |
---|
Abstract|	




**direct super types :**
|[ModuleChange](shr5management-model#modulechange)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
grade|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
selected|[EObject](ecore-model#eobject)|false|0-1|true|
selectOne|[EObject](ecore-model#eobject)|false|0-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Shr5KarmaGenerator

 kind  |
---|
![Shr5KarmaGenerator](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/Shr5KarmaGenerator.gif) Concrete|




**direct super types :**
|[KarmaGenerator](shr5management-model#karmagenerator)|

**all super types :**
|[CharacterGenerator](shr5management-model#charactergenerator)|[Shr5RuleGenerator](shr5management-model#shr5rulegenerator)| 




[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## TrainingRate

 kind  |
---|
![TrainingRate](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/TrainingRate.gif) Concrete|




**direct super types :**
|[RangeTableEntry](shr5management-model#rangetableentry)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
factor|EInt|0-1|true|
timeUnit|[TimeUnits](shr5-model#timeunits)|0-1|true|




[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## RangeTableEntry

 kind  |
---|
Interface|


Represents an entrie in a ranged table. A ranged is based on an value



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
from|EInt|0-1|true|
to|EInt|0-1|true|




[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## RangeTable

 kind  |
---|
Interface|


Repesents a table from ranged entries, the entries must extend the RangeTabelEntry contract.
One entrie may be effective for a defined value.



**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
rangeTableEntries|[RangeTableEntry](shr5management-model#rangetableentry)|true|0-*|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## TrainingsTime

 kind  |
---|
![TrainingsTime](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/TrainingsTime.gif) Concrete|




**direct super types :**
|[CharacterChange](shr5management-model#characterchange)|

**all super types :**
|[DiaryEntry](shr5management-model#diaryentry)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
daysTrained|EInt|0-1|false|
daysRemains|EInt|0-1|false|
trainingComplete|EBoolean|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
training|[TrainingRange](shr5management-model#trainingrange)|true|0-*|true|


**methods**

name | doc
----|---|---|---|---|---
hasValidRange|The basic rule indicating not all is satified.

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## PersonaMartialArtChange

 kind  |
---|
![PersonaMartialArtChange](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/PersonaMartialArtChange.gif) Concrete|


A persona martialart change manage the gain of a style or a technique.
For a style select the skill as changeabel and the style, for a technique the technique and the stlye.

**direct super types :**
|[PersonaChange](shr5management-model#personachange)|

**all super types :**
|[Changes](shr5management-model#changes)|[PersonaValueChange](shr5management-model#personavaluechange)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
style|[MartialartStyle](shr5-model#martialartstyle)|false|0-1|true|When the changeable skill is not null the style is learned as spec for the selected skill.
technique|[MartialartTechnique](shr5-model#martialarttechnique)|false|0-1|true|When the skill is not set the technique will be added to the selected style, when not it repesents the first technique learned.



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## TrainingRange

 kind  |
---|
![TrainingRange](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.management.model.edit/icons/full/obj16/TrainingRange.gif) Concrete|






**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
start|[ShrDate](shr5-model#shrdate)|0-1|true|
end|[ShrDate](shr5-model#shrdate)|0-1|true|
daysTrained|EInt|0-1|false|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
trainingTime|[TrainingsTime](shr5management-model#trainingstime)|false|0-1|true|



[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

# all enums

The complete list of all EEnums in this package.

|[GeneratorState](shr5management-model#generatorstate)|[Sex](shr5management-model#sex)|[QuellenConstrainType](shr5management-model#quellenconstraintype)|[LifeModuleType](shr5management-model#lifemoduletype)| 


## GeneratorState



name | literal | value | doc
----|----|---|---
new|new|0|
readyForCreation|readyForCreation|1|
commited|commited|3|
personaCreated|personaCreated|2|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## Sex



name | literal | value | doc
----|----|---|---
female|female|0|
male|male|1|
undefinde|undefinde|2|
none|none|3|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## QuellenConstrainType

Defines the mode of the constrain.

name | literal | value | doc
----|----|---|---
notTogether|notTogether|0|No element refers in targets are allow to be in the character togther with the source.
needOneOf|needOneOf|1|One or ore element refers in targets need  to be in the character togther with the source.

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)

## LifeModuleType



name | literal | value | doc
----|----|---|---
nationality|nationality|0|
formativeYears|formativeYears|0|
teenYears|teenYears|0|
furtherEducation|furtherEducation|0|
realLife|realLife|0|

[_back to top_](shr5management-model#concret-classes-in-the-model-shr5management)


# all edatatypes

The complete list of all EDataTypes in this package.

| 






