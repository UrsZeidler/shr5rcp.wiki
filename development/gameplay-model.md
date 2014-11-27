# concret classes in the model gameplay


## all Probe

* [DamageTest](gameplay-model#damagetest)
* [SkillTestCmd](gameplay-model#skilltestcmd)
* [OpposedSkillTestCmd](gameplay-model#opposedskilltestcmd)
* [ExtendetSkillTestCmd](gameplay-model#extendetskilltestcmd)
* [DefensTestCmd](gameplay-model#defenstestcmd)
* [SuccesTestCmd](gameplay-model#succestestcmd)
* [MeeleAttackCmd](gameplay-model#meeleattackcmd)
* [RangedAttackCmd](gameplay-model#rangedattackcmd)


These are all the Probes.


# all classes

The complete list of all EClasses in this package.

|[ExecutionStack](gameplay-model#executionstack)|[DamageTest](gameplay-model#damagetest)|[Command](gameplay-model#command)|[SubjectCommand](gameplay-model#subjectcommand)|[SkillTestCmd](gameplay-model#skilltestcmd)|[OpposedSkillTestCmd](gameplay-model#opposedskilltestcmd)|[Initative](gameplay-model#initative)|[ExecutionProtocol](gameplay-model#executionprotocol)|[Probe](gameplay-model#probe)|[ProbeCommand](gameplay-model#probecommand)|[PhaseCmd](gameplay-model#phasecmd)|[CombatTurn](gameplay-model#combatturn)|[SuccesTest](gameplay-model#succestest)|[ExtendetSkillTestCmd](gameplay-model#extendetskilltestcmd)|[DefensTestCmd](gameplay-model#defenstestcmd)|[SuccesTestCmd](gameplay-model#succestestcmd)|[InitativePass](gameplay-model#initativepass)|[CommandWrapper](gameplay-model#commandwrapper)|[ComplexAction](gameplay-model#complexaction)|[SimpleAction](gameplay-model#simpleaction)|[SimpleActions](gameplay-model#simpleactions)|[FreeAction](gameplay-model#freeaction)|[InterruptAction](gameplay-model#interruptaction)|[SetFeatureCommand](gameplay-model#setfeaturecommand)|[MeeleAttackCmd](gameplay-model#meeleattackcmd)|[RangedAttackCmd](gameplay-model#rangedattackcmd)|[Intervall](gameplay-model#intervall)|[ProbeMod](gameplay-model#probemod)| 



## ExecutionStack

 kind  |
---|
![ExecutionStack](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/ExecutionStack.gif) Concrete|


The execution stack holds the current command and the execution protokoll.



**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
currentCommand|[Command](gameplay-model#command)|false|0-1|true|
protocol|[ExecutionProtocol](gameplay-model#executionprotocol)|true|1-1|true|


**methods**

name | doc
----|---|---|---|---|---
redo|Will execute the current command if there is any.

[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## DamageTest

 kind  |
---|
![DamageTest](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/DamageTest.gif) Concrete|


This is the damage test.

**direct super types :**
|[ProbeCommand](gameplay-model#probecommand)|

**all super types :**
|[Command](gameplay-model#command)|[SubjectCommand](gameplay-model#subjectcommand)|[Probe](gameplay-model#probe)|[SuccesTest](gameplay-model#succestest)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
damage|EString|1-1|true|This is the damage the subject has to test agaist.
dv|EInt|1-1|true|This is the armor piercing of the attack.
effectiveDamage|EString|0-1|true|This is thedamage the subject suffers.




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## Command

 kind  |
---|
Interface|


The basic command interface.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
executed|EBoolean|1-1|true|If the command is executed the flag is set to true.
date|[ShrDate](shr5-model#shrdate)|0-1|true|The game date the command is executed.
cmdCallback|[CommandCallback](gameplay-model#commandcallback)|0-1|true|A callback interface for configuring the command.
executing|EBoolean|1-1|true|This flag is true as long the command is executed.
canExecute|EBoolean|1-1|false|A flag indication if the command is propper configured.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
subCommands|[Command](gameplay-model#command)|true|0-*|true|


**methods**

name | doc
----|---|---|---|---|---
redo|The action method. Executes  it self and the sub commands.
undo|

[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## SubjectCommand

 kind  |
---|
Abstract|	


THis is the base for command involving subjects.

**direct super types :**
|[Command](gameplay-model#command)|


**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
subject|[RuntimeCharacter](runtime-model#runtimecharacter)|false|1-1|true|



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## SkillTestCmd

 kind  |
---|
![SkillTestCmd](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/SkillTestCmd.gif) Concrete|


A skill test.

**direct super types :**
|[ProbeCommand](gameplay-model#probecommand)|

**all super types :**
|[Command](gameplay-model#command)|[SubjectCommand](gameplay-model#subjectcommand)|[Probe](gameplay-model#probe)|[SuccesTest](gameplay-model#succestest)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
skill|[Fertigkeit](shr5-model#fertigkeit)|false|1-1|true|The skill beeing tested.



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## OpposedSkillTestCmd

 kind  |
---|
![OpposedSkillTestCmd](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/OpposedSkillTestCmd.gif) Concrete|


An oppesd test where the object can use the same or another skill.

**direct super types :**
|[SkillTestCmd](gameplay-model#skilltestcmd)|

**all super types :**
|[Command](gameplay-model#command)|[SubjectCommand](gameplay-model#subjectcommand)|[Probe](gameplay-model#probe)|[SuccesTest](gameplay-model#succestest)|[ProbeCommand](gameplay-model#probecommand)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
object|[RuntimeCharacter](runtime-model#runtimecharacter)|false|0-1|true|
objectSkill|[Fertigkeit](shr5-model#fertigkeit)|false|0-1|true|



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## Initative

 kind  |
---|
![Initative](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/Initative.gif) Concrete|


This is the initive roll.

**direct super types :**
|[SubjectCommand](gameplay-model#subjectcommand)|

**all super types :**
|[Command](gameplay-model#command)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
ini|EInt|0-1|true|
actualIni|EInt|0-1|true|
sizeInitative|EBoolean|0-1|true|Si



**methods**

name | doc
----|---|---|---|---|---
nextPass|

[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## ExecutionProtocol

 kind  |
---|
![ExecutionProtocol](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/ExecutionProtocol.gif) Concrete|






**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
commands|[Command](gameplay-model#command)|true|0-*|true|



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## Probe

 kind  |
---|
Interface|


The basic probe.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
probe|EInt|0-*|false|THe dice thrown.
successes|EInt|1-1|true|The successes.
glitches|EInt|1-1|true|
limit|EInt|0-1|true|The maximum hits counting for the probe.
probeState|[ProbeState](gameplay-model#probestate)|1-1|false|
skipTest|EBoolean|1-1|true|Skips the probe and uses the vaules raw.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
probeMods|[ProbeMod](gameplay-model#probemod)|true|0-*|true|Collects the probe modifactions.



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## ProbeCommand

 kind  |
---|
Abstract|	


A probe as command.

**direct super types :**
|[SubjectCommand](gameplay-model#subjectcommand)|[SuccesTest](gameplay-model#succestest)|

**all super types :**
|[Command](gameplay-model#command)|[Probe](gameplay-model#probe)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
mods|EInt|0-1|true|The dicepool modifer.




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## PhaseCmd

 kind  |
---|
Interface|






**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
phase|EInt|0-1|true|




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## CombatTurn

 kind  |
---|
![CombatTurn](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/CombatTurn.gif) Concrete|


One combat turn.

**direct super types :**
|[Command](gameplay-model#command)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
sequence|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
combatants|[RuntimeCharacter](runtime-model#runtimecharacter)|false|0-*|true|
actionPhases|[InitativePass](gameplay-model#initativepass)|true|0-*|true|
currentTurn|[InitativePass](gameplay-model#initativepass)|false|0-1|true|


**methods**

name | doc
----|---|---|---|---|---
doTurn|

[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## SuccesTest

 kind  |
---|
Interface|


This is a succes test having a threshold.

**direct super types :**
|[Probe](gameplay-model#probe)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
thresholds|EInt|0-1|true|The number of hit needed to pass the test.
netHits|EInt|0-1|true|The number of hits remains after the threshold.
testState|[SuccesTestState](gameplay-model#succesteststate)|0-1|false|




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## ExtendetSkillTestCmd

 kind  |
---|
![ExtendetSkillTestCmd](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/ExtendetSkillTestCmd.gif) Concrete|




**direct super types :**
|[SkillTestCmd](gameplay-model#skilltestcmd)|

**all super types :**
|[Command](gameplay-model#command)|[SubjectCommand](gameplay-model#subjectcommand)|[Probe](gameplay-model#probe)|[SuccesTest](gameplay-model#succestest)|[ProbeCommand](gameplay-model#probecommand)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
startDate|[ShrDate](shr5-model#shrdate)|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
intervall|[Intervall](gameplay-model#intervall)|true|1-1|true|



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## DefensTestCmd

 kind  |
---|
![DefensTestCmd](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/DefensTestCmd.gif) Concrete|


The defense test.

**direct super types :**
|[ProbeCommand](gameplay-model#probecommand)|

**all super types :**
|[Command](gameplay-model#command)|[SubjectCommand](gameplay-model#subjectcommand)|[Probe](gameplay-model#probe)|[SuccesTest](gameplay-model#succestest)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
attackersHits|EInt|0-1|true|The hits to defend against.




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## SuccesTestCmd

 kind  |
---|
![SuccesTestCmd](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/SuccesTestCmd.gif) Concrete|


A basic succes test.

**direct super types :**
|[ProbeCommand](gameplay-model#probecommand)|

**all super types :**
|[Command](gameplay-model#command)|[SubjectCommand](gameplay-model#subjectcommand)|[Probe](gameplay-model#probe)|[SuccesTest](gameplay-model#succestest)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
dicePool|EInt|0-1|true|The dice pool.




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## InitativePass

 kind  |
---|
![InitativePass](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/InitativePass.gif) Concrete|




**direct super types :**
|[SubjectCommand](gameplay-model#subjectcommand)|[PhaseCmd](gameplay-model#phasecmd)|

**all super types :**
|[Command](gameplay-model#command)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
turn|EInt|0-1|true|
sizeInitative|EBoolean|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
action|[CommandWrapper](gameplay-model#commandwrapper)|true|1-1|true|
freeAction|[FreeAction](gameplay-model#freeaction)|true|0-1|true|
interruptAction|[InterruptAction](gameplay-model#interruptaction)|true|0-1|true|



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## CommandWrapper

 kind  |
---|
Abstract|	




**direct super types :**
|[SubjectCommand](gameplay-model#subjectcommand)|

**all super types :**
|[Command](gameplay-model#command)| 




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## ComplexAction

 kind  |
---|
![ComplexAction](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/ComplexAction.gif) Concrete|




**direct super types :**
|[CommandWrapper](gameplay-model#commandwrapper)|

**all super types :**
|[Command](gameplay-model#command)|[SubjectCommand](gameplay-model#subjectcommand)| 




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## SimpleAction

 kind  |
---|
![SimpleAction](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/SimpleAction.gif) Concrete|




**direct super types :**
|[SubjectCommand](gameplay-model#subjectcommand)|

**all super types :**
|[Command](gameplay-model#command)| 




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## SimpleActions

 kind  |
---|
![SimpleActions](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/SimpleActions.gif) Concrete|




**direct super types :**
|[CommandWrapper](gameplay-model#commandwrapper)|

**all super types :**
|[Command](gameplay-model#command)|[SubjectCommand](gameplay-model#subjectcommand)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
action1|[SimpleAction](gameplay-model#simpleaction)|true|1-1|true|
action2|[SimpleAction](gameplay-model#simpleaction)|true|1-1|true|



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## FreeAction

 kind  |
---|
![FreeAction](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/FreeAction.gif) Concrete|




**direct super types :**
|[SubjectCommand](gameplay-model#subjectcommand)|

**all super types :**
|[Command](gameplay-model#command)| 




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## InterruptAction

 kind  |
---|
![InterruptAction](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/InterruptAction.gif) Concrete|




**direct super types :**
|[SubjectCommand](gameplay-model#subjectcommand)|

**all super types :**
|[Command](gameplay-model#command)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
iniCost|EInt|0-1|true|
interruptType|[InterruptType](gameplay-model#interrupttype)|0-1|true|




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## SetFeatureCommand

 kind  |
---|
![SetFeatureCommand](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/SetFeatureCommand.gif) Concrete|


The the value to the ebject in the feature.

**direct super types :**
|[Command](gameplay-model#command)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
value|EJavaObject|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
object|[EObject](ecore-model#eobject)|false|0-1|true|
feature|[EStructuralFeature](ecore-model#estructuralfeature)|false|0-1|true|



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## MeeleAttackCmd

 kind  |
---|
![MeeleAttackCmd](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/MeeleAttackCmd.gif) Concrete|


The meele attack.

**direct super types :**
|[OpposedSkillTestCmd](gameplay-model#opposedskilltestcmd)|

**all super types :**
|[Command](gameplay-model#command)|[SubjectCommand](gameplay-model#subjectcommand)|[Probe](gameplay-model#probe)|[SuccesTest](gameplay-model#succestest)|[ProbeCommand](gameplay-model#probecommand)|[SkillTestCmd](gameplay-model#skilltestcmd)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
weapon|[Nahkampfwaffe](shr5-model#nahkampfwaffe)|false|1-1|true|



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## RangedAttackCmd

 kind  |
---|
![RangedAttackCmd](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/RangedAttackCmd.gif) Concrete|


The ranged attack.

**direct super types :**
|[OpposedSkillTestCmd](gameplay-model#opposedskilltestcmd)|

**all super types :**
|[Command](gameplay-model#command)|[SubjectCommand](gameplay-model#subjectcommand)|[Probe](gameplay-model#probe)|[SuccesTest](gameplay-model#succestest)|[ProbeCommand](gameplay-model#probecommand)|[SkillTestCmd](gameplay-model#skilltestcmd)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
modus|[FeuerModus](shr5-model#feuermodus)|0-1|true|
range|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
weapon|[AbstaktFernKampfwaffe](shr5-model#abstaktfernkampfwaffe)|false|0-1|true|



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## Intervall

 kind  |
---|
![Intervall](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/Intervall.gif) Concrete|






**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
quantities|EInt|1-1|true|
units|[TimeUnits](gameplay-model#timeunits)|1-1|true|




[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## ProbeMod

 kind  |
---|
![ProbeMod](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.gameplay.model.edit/icons/full/obj16/ProbeMod.gif) Concrete|


Defines a single probe modificator.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
value|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
type|[ExtendetData](runtime-model#extendetdata)|true|1-1|true|Defines the type of te modificator.



[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

# all enums

The complete list of all EEnums in this package.

|[TimeUnits](gameplay-model#timeunits)|[InterruptType](gameplay-model#interrupttype)|[ProbeState](gameplay-model#probestate)|[SuccesTestState](gameplay-model#succesteststate)| 


## TimeUnits



name | literal | value | doc
----|----|---|---
sec|sec|0|
min|min|1|
hour|hour|2|
day|day|3|
week|week|4|
month|month|5|
year|year|6|

[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## InterruptType



name | literal | value | doc
----|----|---|---
block|block|0|
dodge|dodge|1|
hit_the_dirt|hit_the_dirt|2|
intercept|intercept|3|
parry|parry|4|
full_defense|full_defense|5|

[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## ProbeState



name | literal | value | doc
----|----|---|---
noGlitch|noGlitch|0|
glitch|glitch|1|
criticalGlitch|criticalGlitch|2|

[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)

## SuccesTestState



name | literal | value | doc
----|----|---|---
succes|succes|0|
failure|failure|1|

[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)


# all edatatypes

The complete list of all EDataTypes in this package.

|[CommandCallback](gameplay-model#commandcallback)| 


## CommandCallback



instanceTypeName | instanceClassName | serializable | doc
----|----|---|---
de.urszeidler.eclipse.shr5.gameplay.util.CommandCallback|de.urszeidler.eclipse.shr5.gameplay.util.CommandCallback|false|

[_back to top_](gameplay-model#concret-classes-in-the-model-gameplay)





