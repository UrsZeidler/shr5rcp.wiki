# concret classes in the model runtime



# all classes

The complete list of all EClasses in this package.

|[ExtendetData](runtime-model#extendetdata)|[Enviorment](runtime-model#enviorment)|[NahkampModifikationen](runtime-model#nahkampmodifikationen)|[ExtendetDataAware](runtime-model#extendetdataaware)|[PhyicalState](runtime-model#phyicalstate)|[RuntimeCharacter](runtime-model#runtimecharacter)|[Team](runtime-model#team)|[AbstractExtendetDataAware](runtime-model#abstractextendetdataaware)|[GruntTeam](runtime-model#gruntteam)|[GruntRuntimeCharacter](runtime-model#gruntruntimecharacter)|[Vehicle](runtime-model#vehicle)|[Drone](runtime-model#drone)|[MatrixDevice](runtime-model#matrixdevice)|[RiggerConsole](runtime-model#riggerconsole)|[Cyberdeck](runtime-model#cyberdeck)| 



## ExtendetData

 kind  |
---|
![ExtendetData](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.runtime.edit/icons/full/obj16/ExtendetData.gif) Concrete|


Is the key of the extendetData Map.



**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
eObject|[EObject](ecore-model#eobject)|false|0-1|true|
eFeature|[EStructuralFeature](ecore-model#estructuralfeature)|false|1-1|true|



[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## Enviorment

 kind  |
---|
![Enviorment](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.runtime.edit/icons/full/obj16/Enviorment.gif) Concrete|




**direct super types :**
|[AbstractExtendetDataAware](runtime-model#abstractextendetdataaware)|

**all super types :**
|[ExtendetDataAware](runtime-model#extendetdataaware)| 




[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## NahkampModifikationen

 kind  |
---|
Interface|


Contains the close combat modification types.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
chracterIsDown|EBoolean|0-1|true|
enemyCloseCombat|EInt|0-1|true|
characterRunning|EBoolean|0-1|true|
characterProne|EBoolean|0-1|true|




[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## ExtendetDataAware

 kind  |
---|
Interface|






**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
extendetData|EMap|1-1|true|



**methods**

name | doc
----|---|---|---|---|---
addToExtendetData|add a value to the extendet data store
getIntegerValue|return an integer value or null
increaseValue|
decreaseValue|
hasValue|
addToList|
addUniqueToList|
getListValue|

[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## PhyicalState

 kind  |
---|
Interface|






**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
physicalDamage|EInt|0-1|true|
mentalDamage|EInt|0-1|true|
zustand|[Zustand](runtime-model#zustand)|0-1|true|The character state, can be ok, dying ... stunned.
overDead|EInt|0-1|false|




[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## RuntimeCharacter

 kind  |
---|
![RuntimeCharacter](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.runtime.edit/icons/full/obj16/RuntimeCharacter.gif) Concrete|




**direct super types :**
|[AbstractExtendetDataAware](runtime-model#abstractextendetdataaware)|[PhyicalState](runtime-model#phyicalstate)|

**all super types :**
|[ExtendetDataAware](runtime-model#extendetdataaware)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
usedEdge|EInt|0-1|true|Counts the edge used.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
character|[ManagedCharacter](shr5management-model#managedcharacter)|false|1-1|true|
rightHand|[AbstraktGegenstand](shr5-model#abstraktgegenstand)|false|0-1|true|The item in the right hand of the character.
leftHand|[AbstraktGegenstand](shr5-model#abstraktgegenstand)|false|0-1|true|The item in the left hand of the character.
inUse|[AbstraktGegenstand](shr5-model#abstraktgegenstand)|false|0-*|true|The items the character carries right know, it is a subset of the characters inventory.
armor|[Kleidung](shr5-model#kleidung)|false|0-1|true|The cloth the character curently uses.


**methods**

name | doc
----|---|---|---|---|---
canUseEdge|Simple method to decide if the character has edge left.

[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## Team

 kind  |
---|
![Team](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.runtime.edit/icons/full/obj16/Team.gif) Concrete|




**direct super types :**
|[Beschreibbar](shr5-model#beschreibbar)|


**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
members|[RuntimeCharacter](runtime-model#runtimecharacter)|true|0-*|true|



[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## AbstractExtendetDataAware

 kind  |
---|
Abstract|	




**direct super types :**
|[ExtendetDataAware](runtime-model#extendetdataaware)|





[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## GruntTeam

 kind  |
---|
![GruntTeam](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.runtime.edit/icons/full/obj16/GruntTeam.gif) Concrete|




**direct super types :**
|[Team](runtime-model#team)|

**all super types :**
|[Beschreibbar](shr5-model#beschreibbar)| 

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
gruntGroup|[GruntGroup](shr5management-model#gruntgroup)|false|1-1|true|Links to a grunt group, for each member a runtime represatation is created.


**methods**

name | doc
----|---|---|---|---|---
buildMembers|

[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## GruntRuntimeCharacter

 kind  |
---|
![GruntRuntimeCharacter](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.runtime.edit/icons/full/obj16/GruntRuntimeCharacter.gif) Concrete|




**direct super types :**
|[RuntimeCharacter](runtime-model#runtimecharacter)|

**all super types :**
|[ExtendetDataAware](runtime-model#extendetdataaware)|[AbstractExtendetDataAware](runtime-model#abstractextendetdataaware)|[PhyicalState](runtime-model#phyicalstate)| 




[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## Vehicle

 kind  |
---|
Abstract|	




**direct super types :**
|[AbstractExtendetDataAware](runtime-model#abstractextendetdataaware)|

**all super types :**
|[ExtendetDataAware](runtime-model#extendetdataaware)| 

**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
vehicleCondition|EInt|0-1|true|
modus|[InterfaceModus](shr5-model#interfacemodus)|0-1|true|
currentSpeed|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
vehicle|[Fahrzeug](shr5-model#fahrzeug)|false|1-1|true|



[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## Drone

 kind  |
---|
![Drone](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.runtime.edit/icons/full/obj16/Drone.gif) Concrete|




**direct super types :**
|[Vehicle](runtime-model#vehicle)|

**all super types :**
|[ExtendetDataAware](runtime-model#extendetdataaware)|[AbstractExtendetDataAware](runtime-model#abstractextendetdataaware)| 




[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## MatrixDevice

 kind  |
---|
![MatrixDevice](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.runtime.edit/icons/full/obj16/MatrixDevice.gif) Concrete|






**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
matrixCondition|EInt|0-1|true|
marks|EInt|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
device|[MatrixDevice](shr5-model#matrixdevice)|false|1-1|true|



[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## RiggerConsole

 kind  |
---|
![RiggerConsole](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.runtime.edit/icons/full/obj16/RiggerConsole.gif) Concrete|




**direct super types :**
|[MatrixDevice](runtime-model#matrixdevice)|





[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

## Cyberdeck

 kind  |
---|
![Cyberdeck](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.runtime.edit/icons/full/obj16/Cyberdeck.gif) Concrete|




**direct super types :**
|[MatrixDevice](runtime-model#matrixdevice)|





[_back to top_](runtime-model#concret-classes-in-the-model-runtime)

# all enums

The complete list of all EEnums in this package.

|[Zustand](runtime-model#zustand)| 


## Zustand



name | literal | value | doc
----|----|---|---
ok|ok|0|
betaeubt|betaeubt|1|
sterbend|sterbend|2|
tot|tot|3|

[_back to top_](runtime-model#concret-classes-in-the-model-runtime)


# all edatatypes

The complete list of all EDataTypes in this package.

| 






