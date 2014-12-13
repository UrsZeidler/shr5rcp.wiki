# concret classes in the model scripting



# all classes

The complete list of all EClasses in this package.

|[Script](scripting-model#script)|[Placement](scripting-model#placement)|[TimeFrame](scripting-model#timeframe)|[ScriptHistory](scripting-model#scripthistory)|[Scripts](scripting-model#scripts)| 



## Script

 kind  |
---|
![Script](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.scripting.edit/icons/full/obj16/Script.gif) Concrete|


The script is made of a set of placements.
It contains all needed to play an adventure.

**direct super types :**
|[Beschreibbar](shr5-model#beschreibbar)|


**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
placements|[Placement](scripting-model#placement)|true|0-*|true|
allTeams|[Team](runtime-model#team)|true|0-*|true|The teams of the complete script.
player|[Team](runtime-model#team)|true|0-1|true|
management|[GamemasterManagement](shr5management-model#gamemastermanagement)|true|1-1|true|Here the characters only in the scrip exist, can be stored.
entry|[Placement](scripting-model#placement)|false|1-1|true|
history|[ScriptHistory](scripting-model#scripthistory)|true|0-1|true|The basic history when playing the script.



[_back to top_](scripting-model#concret-classes-in-the-model-scripting)

## Placement

 kind  |
---|
![Placement](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.scripting.edit/icons/full/obj16/Placement.gif) Concrete|


A placement is a setting or scene.
Here can a combat happen.

**direct super types :**
|[Beschreibbar](shr5-model#beschreibbar)|[TimeFrame](scripting-model#timeframe)|


**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
background|EString|0-1|true|
inTheirFace|EString|0-1|true|
debugging|EString|0-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
nextPlacements|[Placement](scripting-model#placement)|false|0-*|true|
teams|[Team](runtime-model#team)|false|0-*|true|The teams in the placement.
script|[Script](scripting-model#script)|false|0-1|true|
enviorment|[Enviorment](runtime-model#enviorment)|true|1-1|true|



[_back to top_](scripting-model#concret-classes-in-the-model-scripting)

## TimeFrame

 kind  |
---|
Interface|






**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
startDate|[ShrDate](shr5-model#shrdate)|0-1|true|
endDate|[ShrDate](shr5-model#shrdate)|0-1|true|
actualDate|[ShrDate](shr5-model#shrdate)|0-1|true|




[_back to top_](scripting-model#concret-classes-in-the-model-scripting)

## ScriptHistory

 kind  |
---|
![ScriptHistory](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.scripting.edit/icons/full/obj16/ScriptHistory.gif) Concrete|


Contains the current state.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
currentDate|[ShrDate](shr5-model#shrdate)|0-1|true|The current date.
writtenProtokol|EString|0-*|true|The protocoll.

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
commandStack|[ExecutionStack](gameplay-model#executionstack)|true|0-1|true|
currentPlacement|[Placement](scripting-model#placement)|false|0-1|true|



[_back to top_](scripting-model#concret-classes-in-the-model-scripting)

## Scripts

 kind  |
---|
![Scripts](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.scripting.edit/icons/full/obj16/Scripts.gif) Concrete|


A container for the scripts.



**attributes**

name | type | cardinality | changeable | doc
----|----|---|---|---
name|EString|1-1|true|

**references**

name | type | containment | cardinality | changeable | doc
----|---|---|---|---|---
stories|[Script](scripting-model#script)|true|0-*|true|



[_back to top_](scripting-model#concret-classes-in-the-model-scripting)

# all enums

The complete list of all EEnums in this package.

| 



# all edatatypes

The complete list of all EDataTypes in this package.

| 






