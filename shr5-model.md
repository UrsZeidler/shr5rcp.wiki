# concret classes in the model shr5

## all AbstraktPersona

* [MudanPersona] (shr5-model#mudanpersona)
* [KiAdept] (shr5-model#kiadept)
* [Magier] (shr5-model#magier)
* [MysticAdept] (shr5-model#mysticadept)
* [AspektMagier] (shr5-model#aspektmagier)
* [Technomancer] (shr5-model#technomancer)


These are all the character types you can create.

## all Erlernbar

* [PersonaFertigkeit] (shr5-model#personafertigkeit)
* [PersonaFertigkeitsGruppe] (shr5-model#personafertigkeitsgruppe)
* [KiKraft] (shr5-model#kikraft)
* [PersonaEigenschaft] (shr5-model#personaeigenschaft)
* [PersonaZauber] (shr5-model#personazauber)
* [Initation] (shr5-model#initation)
* [PersonaKomplexForm] (shr5-model#personakomplexform)


All the things a character can learn.

## all GeldWert

* [Gegenstand] (shr5-model#gegenstand)
* [Nahkampfwaffe] (shr5-model#nahkampfwaffe)
* [Feuerwaffe] (shr5-model#feuerwaffe)
* [Wurfwaffe] (shr5-model#wurfwaffe)
* [Projektilwaffe] (shr5-model#projektilwaffe)
* [Cyberware] (shr5-model#cyberware)
* [BioWare] (shr5-model#bioware)
* [Kleidung] (shr5-model#kleidung)
* [Bodenfahrzeug] (shr5-model#bodenfahrzeug)
* [PassagierFahrzeug] (shr5-model#passagierfahrzeug)
* [Drohne] (shr5-model#drohne)
* [FahrzeugModifikation] (shr5-model#fahrzeugmodifikation)
* [Vertrag] (shr5-model#vertrag)
* [Lifestyle] (shr5-model#lifestyle)
* [Sin] (shr5-model#sin)
* [Lizenz] (shr5-model#lizenz)
* [Credstick] (shr5-model#credstick)
* [Munition] (shr5-model#munition)


All you can buy.

## all AbstraktModifikatoren

* [Cyberware] (shr5-model#cyberware)
* [BioWare] (shr5-model#bioware)
* [KiKraft] (shr5-model#kikraft)
* [FernkampfwaffeModifikator] (shr5-model#fernkampfwaffemodifikator)
* [PersonaEigenschaft] (shr5-model#personaeigenschaft)
* [Schutzgeist] (shr5-model#schutzgeist)
* [CritterKraft] (shr5-model#critterkraft)
* [Echo] (shr5-model#echo)


All the things that can modify the character.


# all classes

The complete list of all EClasses in this package.


## Beschreibbar



**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true


## Quelle



**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## SourceBook



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
startShrTime|ShrDate|0-1|true
endShrTime|ShrDate|0-1|true


## AbstraktPersona



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[KoerperlicheAttribute] (shr5-model#koerperlicheattribute)|[SpezielleAttribute] (shr5-model#spezielleattribute)|[GeistigeAttribute] (shr5-model#geistigeattribute)|[ChrakterLimits] (shr5-model#chrakterlimits)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
konstitution|EInt|0-1|false
geschicklichkeit|EInt|0-1|false
reaktion|EInt|0-1|false
staerke|EInt|0-1|false
initative|EInt|1-1|false
initativWuerfel|EInt|1-1|false
ausweichen|EInt|1-1|false
essenz|EInt|1-1|false
edgeBasis|EInt|0-1|true
edge|EInt|0-1|false
charisma|EInt|0-1|false
willenskraft|EInt|0-1|false
intuition|EInt|0-1|false
logik|EInt|0-1|false
koerperlich|EInt|1-1|false
geistig|EInt|1-1|false
sozial|EInt|1-1|false
konstitutionBasis|EInt|0-1|true
geschicklichkeitBasis|EInt|0-1|true
reaktionBasis|EInt|0-1|true
staerkeBasis|EInt|0-1|true
charismaBasis|EInt|0-1|true
willenskraftBasis|EInt|0-1|true
intuitionBasis|EInt|0-1|true
logikBasis|EInt|0-1|true
modManager|ModificationManager|1-1|false

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeiten|[PersonaFertigkeit] (shr5-model#personafertigkeit)|true|0-*|true
fertigkeitsGruppen|[PersonaFertigkeitsGruppe] (shr5-model#personafertigkeitsgruppe)|true|0-*|true
spezies|[Spezies] (shr5-model#spezies)|false|1-1|true

## Gegenstand



** all super types :**
|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Anwendbar] (shr5-model#anwendbar)|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
kategorie|EString|0-1|true
stufe|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true

## GeldWert



**attributes**

name | type | cardinality | changeable 
----|----|---|---
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true


## Reichweite



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
min|EInt|1-1|true
kurz|EInt|1-1|true
mittel|EInt|1-1|true
weit|EInt|1-1|true
extrem|EInt|1-1|true


## AttributModifikatorWert

die Modifikation

**attributes**

name | type | cardinality | changeable 
----|----|---|---
wert|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
attribut|[EAttribute] (ecore-model#eattribute)|false|0-1|true
modifiziertes|[Modifizierbar] (shr5-model#modifizierbar)|false|0-1|true

## Modifizierbar




**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true

## KoerperlicheAttribute



**attributes**

name | type | cardinality | changeable 
----|----|---|---
konstitution|EInt|0-1|false
geschicklichkeit|EInt|0-1|false
reaktion|EInt|0-1|false
staerke|EInt|0-1|false


## SpezielleAttribute



**attributes**

name | type | cardinality | changeable 
----|----|---|---
initative|EInt|1-1|false
initativWuerfel|EInt|1-1|false
ausweichen|EInt|1-1|false
essenz|EInt|1-1|false
edgeBasis|EInt|0-1|true
edge|EInt|0-1|false


## AbstraktGegenstand



** all super types :**
|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Anwendbar] (shr5-model#anwendbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true

## AbstaktFernKampfwaffe



** all super types :**
|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Anwendbar] (shr5-model#anwendbar)|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)|[AbstaktWaffe] (shr5-model#abstaktwaffe)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
schadenscode|EString|0-1|true
schadesTyp|SchadensTyp|0-1|true
praezision|EInt|0-1|true
durchschlagsKraft|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true
reichweite|[Reichweite] (shr5-model#reichweite)|false|1-1|true

## AbstaktWaffe



** all super types :**
|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Anwendbar] (shr5-model#anwendbar)|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
schadenscode|EString|0-1|true
schadesTyp|SchadensTyp|0-1|true
praezision|EInt|0-1|true
durchschlagsKraft|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true

## Nahkampfwaffe



** all super types :**
|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Anwendbar] (shr5-model#anwendbar)|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)|[AbstaktWaffe] (shr5-model#abstaktwaffe)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
schadenscode|EString|0-1|true
schadesTyp|SchadensTyp|0-1|true
praezision|EInt|0-1|true
durchschlagsKraft|EInt|0-1|true
reichweite|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true

## Feuerwaffe



** all super types :**
|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Anwendbar] (shr5-model#anwendbar)|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)|[AbstaktWaffe] (shr5-model#abstaktwaffe)|[AbstaktFernKampfwaffe] (shr5-model#abstaktfernkampfwaffe)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
schadenscode|EString|0-1|true
schadesTyp|SchadensTyp|0-1|true
praezision|EInt|0-1|true
durchschlagsKraft|EInt|0-1|true
munitionstyp|MagazinTyp|0-1|true
modie|FeuerModus|0-*|true
kapazitaet|EInt|0-1|true
erweiterung|FeuwerwaffenErweiterung|0-*|true
rueckstoss|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true
reichweite|[Reichweite] (shr5-model#reichweite)|false|1-1|true
einbau|[FernkampfwaffeModifikator] (shr5-model#fernkampfwaffemodifikator)|true|0-*|true
magazin|[Munition] (shr5-model#munition)|false|0-*|true

## Wurfwaffe



** all super types :**
|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Anwendbar] (shr5-model#anwendbar)|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)|[AbstaktWaffe] (shr5-model#abstaktwaffe)|[AbstaktFernKampfwaffe] (shr5-model#abstaktfernkampfwaffe)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
schadenscode|EString|0-1|true
schadesTyp|SchadensTyp|0-1|true
praezision|EInt|0-1|true
durchschlagsKraft|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true
reichweite|[Reichweite] (shr5-model#reichweite)|false|1-1|true

## ShrList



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

## Projektilwaffe



** all super types :**
|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Anwendbar] (shr5-model#anwendbar)|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)|[AbstaktWaffe] (shr5-model#abstaktwaffe)|[AbstaktFernKampfwaffe] (shr5-model#abstaktfernkampfwaffe)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
schadenscode|EString|0-1|true
schadesTyp|SchadensTyp|0-1|true
praezision|EInt|0-1|true
durchschlagsKraft|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true
reichweite|[Reichweite] (shr5-model#reichweite)|false|1-1|true

## FertigkeitsGruppe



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
fertigkeiten|[Fertigkeit] (shr5-model#fertigkeit)|true|0-*|true

## Fertigkeit



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
kategorie|EString|0-1|true
ausweichen|EBoolean|0-1|true
spezialisierungen|EString|0-*|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
attribut|[EAttribute] (ecore-model#eattribute)|false|0-1|true

## PersonaFertigkeit



** all super types :**
|[Erlernbar] (shr5-model#erlernbar)|[Steigerbar] (shr5-model#steigerbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|0-1|true
spezialisierungen|EString|0-*|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true

## PersonaFertigkeitsGruppe



** all super types :**
|[Erlernbar] (shr5-model#erlernbar)|[Steigerbar] (shr5-model#steigerbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
gruppe|[FertigkeitsGruppe] (shr5-model#fertigkeitsgruppe)|false|0-1|true

## Cyberware



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)|[AbstraktModifikatoren] (shr5-model#abstraktmodifikatoren)|[Koerpermods] (shr5-model#koerpermods)|[GeldWert] (shr5-model#geldwert)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
persona|[AbstraktPersona] (shr5-model#abstraktpersona)|false|0-1|true
einbau|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)|true|0-*|true

## BioWare



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)|[AbstraktModifikatoren] (shr5-model#abstraktmodifikatoren)|[Koerpermods] (shr5-model#koerpermods)|[GeldWert] (shr5-model#geldwert)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
persona|[AbstraktPersona] (shr5-model#abstraktpersona)|false|0-1|true

## Koerpermods



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)|[AbstraktModifikatoren] (shr5-model#abstraktmodifikatoren)| 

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
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## AbstraktModifikatoren



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)| 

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
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## GeistigeAttribute



**attributes**

name | type | cardinality | changeable 
----|----|---|---
charisma|EInt|0-1|false
willenskraft|EInt|0-1|false
intuition|EInt|0-1|false
logik|EInt|0-1|false


## MudanPersona



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[KoerperlicheAttribute] (shr5-model#koerperlicheattribute)|[SpezielleAttribute] (shr5-model#spezielleattribute)|[GeistigeAttribute] (shr5-model#geistigeattribute)|[ChrakterLimits] (shr5-model#chrakterlimits)|[AbstraktPersona] (shr5-model#abstraktpersona)|[Panzerung] (shr5-model#panzerung)|[PersonaZustand] (shr5-model#personazustand)|[KoerperPersona] (shr5-model#koerperpersona)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
konstitution|EInt|0-1|false
geschicklichkeit|EInt|0-1|false
reaktion|EInt|0-1|false
staerke|EInt|0-1|false
initative|EInt|1-1|false
initativWuerfel|EInt|1-1|false
ausweichen|EInt|1-1|false
essenz|EInt|1-1|false
edgeBasis|EInt|0-1|true
edge|EInt|0-1|false
charisma|EInt|0-1|false
willenskraft|EInt|0-1|false
intuition|EInt|0-1|false
logik|EInt|0-1|false
koerperlich|EInt|1-1|false
geistig|EInt|1-1|false
sozial|EInt|1-1|false
konstitutionBasis|EInt|0-1|true
geschicklichkeitBasis|EInt|0-1|true
reaktionBasis|EInt|0-1|true
staerkeBasis|EInt|0-1|true
charismaBasis|EInt|0-1|true
willenskraftBasis|EInt|0-1|true
intuitionBasis|EInt|0-1|true
logikBasis|EInt|0-1|true
modManager|ModificationManager|1-1|false
panzer|EInt|0-1|false
zustandKoerperlichMax|EInt|0-1|false
zustandGeistigMax|EInt|0-1|false
zustandGrenze|EInt|0-1|false
zustandKoerperlich|EInt|0-1|true
zustandGeistig|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeiten|[PersonaFertigkeit] (shr5-model#personafertigkeit)|true|0-*|true
fertigkeitsGruppen|[PersonaFertigkeitsGruppe] (shr5-model#personafertigkeitsgruppe)|true|0-*|true
spezies|[Spezies] (shr5-model#spezies)|false|1-1|true
koerperMods|[Koerpermods] (shr5-model#koerpermods)|true|0-*|true
eigenschaften|[PersonaEigenschaft] (shr5-model#personaeigenschaft)|true|0-*|true

## KoerperPersona



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[KoerperlicheAttribute] (shr5-model#koerperlicheattribute)|[SpezielleAttribute] (shr5-model#spezielleattribute)|[GeistigeAttribute] (shr5-model#geistigeattribute)|[ChrakterLimits] (shr5-model#chrakterlimits)|[AbstraktPersona] (shr5-model#abstraktpersona)|[Panzerung] (shr5-model#panzerung)|[PersonaZustand] (shr5-model#personazustand)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
konstitution|EInt|0-1|false
geschicklichkeit|EInt|0-1|false
reaktion|EInt|0-1|false
staerke|EInt|0-1|false
initative|EInt|1-1|false
initativWuerfel|EInt|1-1|false
ausweichen|EInt|1-1|false
essenz|EInt|1-1|false
edgeBasis|EInt|0-1|true
edge|EInt|0-1|false
charisma|EInt|0-1|false
willenskraft|EInt|0-1|false
intuition|EInt|0-1|false
logik|EInt|0-1|false
koerperlich|EInt|1-1|false
geistig|EInt|1-1|false
sozial|EInt|1-1|false
konstitutionBasis|EInt|0-1|true
geschicklichkeitBasis|EInt|0-1|true
reaktionBasis|EInt|0-1|true
staerkeBasis|EInt|0-1|true
charismaBasis|EInt|0-1|true
willenskraftBasis|EInt|0-1|true
intuitionBasis|EInt|0-1|true
logikBasis|EInt|0-1|true
modManager|ModificationManager|1-1|false
panzer|EInt|0-1|false
zustandKoerperlichMax|EInt|0-1|false
zustandGeistigMax|EInt|0-1|false
zustandGrenze|EInt|0-1|false
zustandKoerperlich|EInt|0-1|true
zustandGeistig|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeiten|[PersonaFertigkeit] (shr5-model#personafertigkeit)|true|0-*|true
fertigkeitsGruppen|[PersonaFertigkeitsGruppe] (shr5-model#personafertigkeitsgruppe)|true|0-*|true
spezies|[Spezies] (shr5-model#spezies)|false|1-1|true
koerperMods|[Koerpermods] (shr5-model#koerpermods)|true|0-*|true
eigenschaften|[PersonaEigenschaft] (shr5-model#personaeigenschaft)|true|0-*|true

## MagischeMods



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)|[AbstraktModifikatoren] (shr5-model#abstraktmodifikatoren)| 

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
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## KiKraft



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)|[AbstraktModifikatoren] (shr5-model#abstraktmodifikatoren)|[MagischeMods] (shr5-model#magischemods)|[Erlernbar] (shr5-model#erlernbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
kraftpunkte|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## MagischePersona



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[KoerperlicheAttribute] (shr5-model#koerperlicheattribute)|[SpezielleAttribute] (shr5-model#spezielleattribute)|[GeistigeAttribute] (shr5-model#geistigeattribute)|[ChrakterLimits] (shr5-model#chrakterlimits)|[AbstraktPersona] (shr5-model#abstraktpersona)|[Panzerung] (shr5-model#panzerung)|[PersonaZustand] (shr5-model#personazustand)|[KoerperPersona] (shr5-model#koerperpersona)|[BaseMagischePersona] (shr5-model#basemagischepersona)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
konstitution|EInt|0-1|false
geschicklichkeit|EInt|0-1|false
reaktion|EInt|0-1|false
staerke|EInt|0-1|false
initative|EInt|1-1|false
initativWuerfel|EInt|1-1|false
ausweichen|EInt|1-1|false
essenz|EInt|1-1|false
edgeBasis|EInt|0-1|true
edge|EInt|0-1|false
charisma|EInt|0-1|false
willenskraft|EInt|0-1|false
intuition|EInt|0-1|false
logik|EInt|0-1|false
koerperlich|EInt|1-1|false
geistig|EInt|1-1|false
sozial|EInt|1-1|false
konstitutionBasis|EInt|0-1|true
geschicklichkeitBasis|EInt|0-1|true
reaktionBasis|EInt|0-1|true
staerkeBasis|EInt|0-1|true
charismaBasis|EInt|0-1|true
willenskraftBasis|EInt|0-1|true
intuitionBasis|EInt|0-1|true
logikBasis|EInt|0-1|true
modManager|ModificationManager|1-1|false
panzer|EInt|0-1|false
zustandKoerperlichMax|EInt|0-1|false
zustandGeistigMax|EInt|0-1|false
zustandGrenze|EInt|0-1|false
zustandKoerperlich|EInt|0-1|true
zustandGeistig|EInt|0-1|true
magie|EInt|1-1|false
magieBasis|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeiten|[PersonaFertigkeit] (shr5-model#personafertigkeit)|true|0-*|true
fertigkeitsGruppen|[PersonaFertigkeitsGruppe] (shr5-model#personafertigkeitsgruppe)|true|0-*|true
spezies|[Spezies] (shr5-model#spezies)|false|1-1|true
koerperMods|[Koerpermods] (shr5-model#koerpermods)|true|0-*|true
eigenschaften|[PersonaEigenschaft] (shr5-model#personaeigenschaft)|true|0-*|true
initationen|[Initation] (shr5-model#initation)|true|0-*|true
mentor|[Schutzgeist] (shr5-model#schutzgeist)|false|0-1|true

## BaseMagischePersona



**attributes**

name | type | cardinality | changeable 
----|----|---|---
magie|EInt|1-1|false
magieBasis|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
initationen|[Initation] (shr5-model#initation)|true|0-*|true

## FernkampfwaffenModifikatoren



**attributes**

name | type | cardinality | changeable 
----|----|---|---
smartgun|SmartgunType|0-1|true
rueckstoss|EInt|0-1|true
lasterPointer|EBoolean|0-1|true
schalldaempfer|EBoolean|0-1|true
vergroesserung|EInt|0-1|true


## Sichtverhaeltnisse



**attributes**

name | type | cardinality | changeable 
----|----|---|---
restlichtverstaerkung|ModifikatorType|0-1|true
infrarot|ModifikatorType|0-1|true
ultrasound|ModifikatorType|0-1|true


## Spezies



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
konstitutionMin|EInt|0-1|true
geschicklichkeitMin|EInt|0-1|true
reaktionMin|EInt|0-1|true
staerkeMin|EInt|0-1|true
charismaMin|EInt|0-1|true
willenskraftMin|EInt|0-1|true
intuitionMin|EInt|0-1|true
logikMin|EInt|0-1|true
edgeMin|EInt|0-1|true
magieMin|EInt|0-1|true
resonanzMin|EInt|0-1|true
essenzMin|EInt|0-1|true
konstitutionMax|EInt|0-1|true
geschicklichkeitMax|EInt|0-1|true
reaktionMax|EInt|0-1|true
staerkeMax|EInt|0-1|true
charismaMax|EInt|0-1|true
willenskraftMax|EInt|0-1|true
intuitionMax|EInt|0-1|true
logikMax|EInt|0-1|true
edgeMax|EInt|0-1|true
magieMax|EInt|0-1|true
resonanzMax|EInt|0-1|true
essenzMax|EInt|0-1|true
laufen|EInt|0-1|true
rennen|EInt|0-1|true
sprinten|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
angriff|[Nahkampfwaffe] (shr5-model#nahkampfwaffe)|true|1-1|true

## GegenstandStufen



**attributes**

name | type | cardinality | changeable 
----|----|---|---
computer|EInt|0-1|true
elektronik|EInt|0-1|true
tracing|EInt|0-1|true
antiTracing|EInt|0-1|true
protection|EInt|0-1|true
antiProtection|EInt|0-1|true


## KiAdept



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[KoerperlicheAttribute] (shr5-model#koerperlicheattribute)|[SpezielleAttribute] (shr5-model#spezielleattribute)|[GeistigeAttribute] (shr5-model#geistigeattribute)|[ChrakterLimits] (shr5-model#chrakterlimits)|[AbstraktPersona] (shr5-model#abstraktpersona)|[Panzerung] (shr5-model#panzerung)|[PersonaZustand] (shr5-model#personazustand)|[KoerperPersona] (shr5-model#koerperpersona)|[BaseMagischePersona] (shr5-model#basemagischepersona)|[MagischePersona] (shr5-model#magischepersona)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
konstitution|EInt|0-1|false
geschicklichkeit|EInt|0-1|false
reaktion|EInt|0-1|false
staerke|EInt|0-1|false
initative|EInt|1-1|false
initativWuerfel|EInt|1-1|false
ausweichen|EInt|1-1|false
essenz|EInt|1-1|false
edgeBasis|EInt|0-1|true
edge|EInt|0-1|false
charisma|EInt|0-1|false
willenskraft|EInt|0-1|false
intuition|EInt|0-1|false
logik|EInt|0-1|false
koerperlich|EInt|1-1|false
geistig|EInt|1-1|false
sozial|EInt|1-1|false
konstitutionBasis|EInt|0-1|true
geschicklichkeitBasis|EInt|0-1|true
reaktionBasis|EInt|0-1|true
staerkeBasis|EInt|0-1|true
charismaBasis|EInt|0-1|true
willenskraftBasis|EInt|0-1|true
intuitionBasis|EInt|0-1|true
logikBasis|EInt|0-1|true
modManager|ModificationManager|1-1|false
panzer|EInt|0-1|false
zustandKoerperlichMax|EInt|0-1|false
zustandGeistigMax|EInt|0-1|false
zustandGrenze|EInt|0-1|false
zustandKoerperlich|EInt|0-1|true
zustandGeistig|EInt|0-1|true
magie|EInt|1-1|false
magieBasis|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeiten|[PersonaFertigkeit] (shr5-model#personafertigkeit)|true|0-*|true
fertigkeitsGruppen|[PersonaFertigkeitsGruppe] (shr5-model#personafertigkeitsgruppe)|true|0-*|true
spezies|[Spezies] (shr5-model#spezies)|false|1-1|true
koerperMods|[Koerpermods] (shr5-model#koerpermods)|true|0-*|true
eigenschaften|[PersonaEigenschaft] (shr5-model#personaeigenschaft)|true|0-*|true
initationen|[Initation] (shr5-model#initation)|true|0-*|true
mentor|[Schutzgeist] (shr5-model#schutzgeist)|false|0-1|true
kikraft|[KiKraft] (shr5-model#kikraft)|true|0-*|true

## Kleidung



** all super types :**
|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Anwendbar] (shr5-model#anwendbar)|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
ruestung|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true

## FernkampfwaffeModifikator



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)|[AbstraktModifikatoren] (shr5-model#abstraktmodifikatoren)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
ep|FeuwerwaffenErweiterung|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## Anwendbar




**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true

## PersonaEigenschaft



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)|[AbstraktModifikatoren] (shr5-model#abstraktmodifikatoren)|[Erlernbar] (shr5-model#erlernbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
karmaKosten|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## ProbenModifikatoren



**attributes**

name | type | cardinality | changeable 
----|----|---|---
schadenswiederstand|EInt|0-1|true
heilung|EInt|0-1|true


## Magier



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[KoerperlicheAttribute] (shr5-model#koerperlicheattribute)|[SpezielleAttribute] (shr5-model#spezielleattribute)|[GeistigeAttribute] (shr5-model#geistigeattribute)|[ChrakterLimits] (shr5-model#chrakterlimits)|[AbstraktPersona] (shr5-model#abstraktpersona)|[Panzerung] (shr5-model#panzerung)|[PersonaZustand] (shr5-model#personazustand)|[KoerperPersona] (shr5-model#koerperpersona)|[BaseMagischePersona] (shr5-model#basemagischepersona)|[MagischePersona] (shr5-model#magischepersona)|[Zauberer] (shr5-model#zauberer)|[AstraleProjektion] (shr5-model#astraleprojektion)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
konstitution|EInt|0-1|false
geschicklichkeit|EInt|0-1|false
reaktion|EInt|0-1|false
staerke|EInt|0-1|false
initative|EInt|1-1|false
initativWuerfel|EInt|1-1|false
ausweichen|EInt|1-1|false
essenz|EInt|1-1|false
edgeBasis|EInt|0-1|true
edge|EInt|0-1|false
charisma|EInt|0-1|false
willenskraft|EInt|0-1|false
intuition|EInt|0-1|false
logik|EInt|0-1|false
koerperlich|EInt|1-1|false
geistig|EInt|1-1|false
sozial|EInt|1-1|false
konstitutionBasis|EInt|0-1|true
geschicklichkeitBasis|EInt|0-1|true
reaktionBasis|EInt|0-1|true
staerkeBasis|EInt|0-1|true
charismaBasis|EInt|0-1|true
willenskraftBasis|EInt|0-1|true
intuitionBasis|EInt|0-1|true
logikBasis|EInt|0-1|true
modManager|ModificationManager|1-1|false
panzer|EInt|0-1|false
zustandKoerperlichMax|EInt|0-1|false
zustandGeistigMax|EInt|0-1|false
zustandGrenze|EInt|0-1|false
zustandKoerperlich|EInt|0-1|true
zustandGeistig|EInt|0-1|true
magie|EInt|1-1|false
magieBasis|EInt|1-1|true
enzug|EInt|0-1|false
tradition|MagischeTradition|0-1|true
astralesLimit|EInt|0-1|false
astraleKonstitution|EInt|0-1|false
astraleGeschicklichkeit|EInt|0-1|false
astraleReaktion|EInt|0-1|false
astraleStaerke|EInt|0-1|false
astraleInitative|EInt|0-1|false
astraleInitativWuerfel|EInt|0-1|false
astralePanzerung|EInt|0-1|false

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeiten|[PersonaFertigkeit] (shr5-model#personafertigkeit)|true|0-*|true
fertigkeitsGruppen|[PersonaFertigkeitsGruppe] (shr5-model#personafertigkeitsgruppe)|true|0-*|true
spezies|[Spezies] (shr5-model#spezies)|false|1-1|true
koerperMods|[Koerpermods] (shr5-model#koerpermods)|true|0-*|true
eigenschaften|[PersonaEigenschaft] (shr5-model#personaeigenschaft)|true|0-*|true
initationen|[Initation] (shr5-model#initation)|true|0-*|true
mentor|[Schutzgeist] (shr5-model#schutzgeist)|false|0-1|true
zauber|[PersonaZauber] (shr5-model#personazauber)|true|0-*|true

## Zauberer



**attributes**

name | type | cardinality | changeable 
----|----|---|---
enzug|EInt|0-1|false
tradition|MagischeTradition|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
zauber|[PersonaZauber] (shr5-model#personazauber)|true|0-*|true

## MysticAdept



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[KoerperlicheAttribute] (shr5-model#koerperlicheattribute)|[SpezielleAttribute] (shr5-model#spezielleattribute)|[GeistigeAttribute] (shr5-model#geistigeattribute)|[ChrakterLimits] (shr5-model#chrakterlimits)|[AbstraktPersona] (shr5-model#abstraktpersona)|[Panzerung] (shr5-model#panzerung)|[PersonaZustand] (shr5-model#personazustand)|[KoerperPersona] (shr5-model#koerperpersona)|[BaseMagischePersona] (shr5-model#basemagischepersona)|[MagischePersona] (shr5-model#magischepersona)|[KiAdept] (shr5-model#kiadept)|[Zauberer] (shr5-model#zauberer)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
konstitution|EInt|0-1|false
geschicklichkeit|EInt|0-1|false
reaktion|EInt|0-1|false
staerke|EInt|0-1|false
initative|EInt|1-1|false
initativWuerfel|EInt|1-1|false
ausweichen|EInt|1-1|false
essenz|EInt|1-1|false
edgeBasis|EInt|0-1|true
edge|EInt|0-1|false
charisma|EInt|0-1|false
willenskraft|EInt|0-1|false
intuition|EInt|0-1|false
logik|EInt|0-1|false
koerperlich|EInt|1-1|false
geistig|EInt|1-1|false
sozial|EInt|1-1|false
konstitutionBasis|EInt|0-1|true
geschicklichkeitBasis|EInt|0-1|true
reaktionBasis|EInt|0-1|true
staerkeBasis|EInt|0-1|true
charismaBasis|EInt|0-1|true
willenskraftBasis|EInt|0-1|true
intuitionBasis|EInt|0-1|true
logikBasis|EInt|0-1|true
modManager|ModificationManager|1-1|false
panzer|EInt|0-1|false
zustandKoerperlichMax|EInt|0-1|false
zustandGeistigMax|EInt|0-1|false
zustandGrenze|EInt|0-1|false
zustandKoerperlich|EInt|0-1|true
zustandGeistig|EInt|0-1|true
magie|EInt|1-1|false
magieBasis|EInt|1-1|true
enzug|EInt|0-1|false
tradition|MagischeTradition|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeiten|[PersonaFertigkeit] (shr5-model#personafertigkeit)|true|0-*|true
fertigkeitsGruppen|[PersonaFertigkeitsGruppe] (shr5-model#personafertigkeitsgruppe)|true|0-*|true
spezies|[Spezies] (shr5-model#spezies)|false|1-1|true
koerperMods|[Koerpermods] (shr5-model#koerpermods)|true|0-*|true
eigenschaften|[PersonaEigenschaft] (shr5-model#personaeigenschaft)|true|0-*|true
initationen|[Initation] (shr5-model#initation)|true|0-*|true
mentor|[Schutzgeist] (shr5-model#schutzgeist)|false|0-1|true
kikraft|[KiKraft] (shr5-model#kikraft)|true|0-*|true
zauber|[PersonaZauber] (shr5-model#personazauber)|true|0-*|true

## PersonaZauber



** all super types :**
|[Erlernbar] (shr5-model#erlernbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
formel|[Zauber] (shr5-model#zauber)|false|1-1|true

## Zauber



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
art|ZauberArt|0-1|true
reichweite|ZauberReichweite|0-1|true
schaden|EString|0-1|true
dauer|ZauberDauer|0-1|true
entzug|EString|1-1|true
kategorie|EString|1-1|true
merkmale|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## ChrakterLimits



**attributes**

name | type | cardinality | changeable 
----|----|---|---
koerperlich|EInt|1-1|false
geistig|EInt|1-1|false
sozial|EInt|1-1|false


## Panzerung



**attributes**

name | type | cardinality | changeable 
----|----|---|---
panzer|EInt|0-1|false


## AspektMagier



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[KoerperlicheAttribute] (shr5-model#koerperlicheattribute)|[SpezielleAttribute] (shr5-model#spezielleattribute)|[GeistigeAttribute] (shr5-model#geistigeattribute)|[ChrakterLimits] (shr5-model#chrakterlimits)|[AbstraktPersona] (shr5-model#abstraktpersona)|[Panzerung] (shr5-model#panzerung)|[PersonaZustand] (shr5-model#personazustand)|[KoerperPersona] (shr5-model#koerperpersona)|[BaseMagischePersona] (shr5-model#basemagischepersona)|[MagischePersona] (shr5-model#magischepersona)|[Zauberer] (shr5-model#zauberer)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
konstitution|EInt|0-1|false
geschicklichkeit|EInt|0-1|false
reaktion|EInt|0-1|false
staerke|EInt|0-1|false
initative|EInt|1-1|false
initativWuerfel|EInt|1-1|false
ausweichen|EInt|1-1|false
essenz|EInt|1-1|false
edgeBasis|EInt|0-1|true
edge|EInt|0-1|false
charisma|EInt|0-1|false
willenskraft|EInt|0-1|false
intuition|EInt|0-1|false
logik|EInt|0-1|false
koerperlich|EInt|1-1|false
geistig|EInt|1-1|false
sozial|EInt|1-1|false
konstitutionBasis|EInt|0-1|true
geschicklichkeitBasis|EInt|0-1|true
reaktionBasis|EInt|0-1|true
staerkeBasis|EInt|0-1|true
charismaBasis|EInt|0-1|true
willenskraftBasis|EInt|0-1|true
intuitionBasis|EInt|0-1|true
logikBasis|EInt|0-1|true
modManager|ModificationManager|1-1|false
panzer|EInt|0-1|false
zustandKoerperlichMax|EInt|0-1|false
zustandGeistigMax|EInt|0-1|false
zustandGrenze|EInt|0-1|false
zustandKoerperlich|EInt|0-1|true
zustandGeistig|EInt|0-1|true
magie|EInt|1-1|false
magieBasis|EInt|1-1|true
enzug|EInt|0-1|false
tradition|MagischeTradition|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeiten|[PersonaFertigkeit] (shr5-model#personafertigkeit)|true|0-*|true
fertigkeitsGruppen|[PersonaFertigkeitsGruppe] (shr5-model#personafertigkeitsgruppe)|true|0-*|true
spezies|[Spezies] (shr5-model#spezies)|false|1-1|true
koerperMods|[Koerpermods] (shr5-model#koerpermods)|true|0-*|true
eigenschaften|[PersonaEigenschaft] (shr5-model#personaeigenschaft)|true|0-*|true
initationen|[Initation] (shr5-model#initation)|true|0-*|true
mentor|[Schutzgeist] (shr5-model#schutzgeist)|false|0-1|true
zauber|[PersonaZauber] (shr5-model#personazauber)|true|0-*|true
aspekt|[FertigkeitsGruppe] (shr5-model#fertigkeitsgruppe)|false|1-1|true

## AstraleProjektion



**attributes**

name | type | cardinality | changeable 
----|----|---|---
astralesLimit|EInt|0-1|false
astraleKonstitution|EInt|0-1|false
astraleGeschicklichkeit|EInt|0-1|false
astraleReaktion|EInt|0-1|false
astraleStaerke|EInt|0-1|false
astraleInitative|EInt|0-1|false
astraleInitativWuerfel|EInt|0-1|false
astralePanzerung|EInt|0-1|false


## Schutzgeist



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)|[AbstraktModifikatoren] (shr5-model#abstraktmodifikatoren)|[MagischeMods] (shr5-model#magischemods)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
vorteile|EString|0-1|true
nachteile|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## Initation



** all super types :**
|[Erlernbar] (shr5-model#erlernbar)|[Steigerbar] (shr5-model#steigerbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
erlernt|[MetaMagie] (shr5-model#metamagie)|false|0-1|true

## MetaMagie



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

## CritterKraft



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)|[AbstraktModifikatoren] (shr5-model#abstraktmodifikatoren)|[MagischeMods] (shr5-model#magischemods)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
art|ZauberArt|0-1|true
handlung|CritterHandlung|0-1|true
reichweite|CritterReichweite|0-1|true
dauer|CritterDauer|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## Fahrzeug



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Anwendbar] (shr5-model#anwendbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
handling|EInt|0-1|true
geschwindigkeit|EInt|0-1|true
beschleunigung|EInt|0-1|true
rumpf|EInt|0-1|true
pilot|EInt|0-1|true
sensor|EInt|0-1|true
fahrzeugTyp|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true
modifizierungen|[FahrzeugModifikation] (shr5-model#fahrzeugmodifikation)|true|0-*|true

## Bodenfahrzeug



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Anwendbar] (shr5-model#anwendbar)|[Fahrzeug] (shr5-model#fahrzeug)|[PassagierFahrzeug] (shr5-model#passagierfahrzeug)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
handling|EInt|0-1|true
geschwindigkeit|EInt|0-1|true
beschleunigung|EInt|0-1|true
rumpf|EInt|0-1|true
pilot|EInt|0-1|true
sensor|EInt|0-1|true
fahrzeugTyp|EString|0-1|true
sitze|EInt|0-1|true
handlingGelaende|EInt|0-1|true
geschwindigkeitGelaende|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true
modifizierungen|[FahrzeugModifikation] (shr5-model#fahrzeugmodifikation)|true|0-*|true

## PassagierFahrzeug



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Anwendbar] (shr5-model#anwendbar)|[Fahrzeug] (shr5-model#fahrzeug)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
handling|EInt|0-1|true
geschwindigkeit|EInt|0-1|true
beschleunigung|EInt|0-1|true
rumpf|EInt|0-1|true
pilot|EInt|0-1|true
sensor|EInt|0-1|true
fahrzeugTyp|EString|0-1|true
sitze|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true
modifizierungen|[FahrzeugModifikation] (shr5-model#fahrzeugmodifikation)|true|0-*|true

## Drohne



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Anwendbar] (shr5-model#anwendbar)|[Fahrzeug] (shr5-model#fahrzeug)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
handling|EInt|0-1|true
geschwindigkeit|EInt|0-1|true
beschleunigung|EInt|0-1|true
rumpf|EInt|0-1|true
pilot|EInt|0-1|true
sensor|EInt|0-1|true
fahrzeugTyp|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true
modifizierungen|[FahrzeugModifikation] (shr5-model#fahrzeugmodifikation)|true|0-*|true

## FahrzeugModifikation



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
funktion|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)|true|0-*|true

## Technomancer



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[KoerperlicheAttribute] (shr5-model#koerperlicheattribute)|[SpezielleAttribute] (shr5-model#spezielleattribute)|[GeistigeAttribute] (shr5-model#geistigeattribute)|[ChrakterLimits] (shr5-model#chrakterlimits)|[AbstraktPersona] (shr5-model#abstraktpersona)|[Panzerung] (shr5-model#panzerung)|[PersonaZustand] (shr5-model#personazustand)|[KoerperPersona] (shr5-model#koerperpersona)|[ResonanzPersona] (shr5-model#resonanzpersona)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
konstitution|EInt|0-1|false
geschicklichkeit|EInt|0-1|false
reaktion|EInt|0-1|false
staerke|EInt|0-1|false
initative|EInt|1-1|false
initativWuerfel|EInt|1-1|false
ausweichen|EInt|1-1|false
essenz|EInt|1-1|false
edgeBasis|EInt|0-1|true
edge|EInt|0-1|false
charisma|EInt|0-1|false
willenskraft|EInt|0-1|false
intuition|EInt|0-1|false
logik|EInt|0-1|false
koerperlich|EInt|1-1|false
geistig|EInt|1-1|false
sozial|EInt|1-1|false
konstitutionBasis|EInt|0-1|true
geschicklichkeitBasis|EInt|0-1|true
reaktionBasis|EInt|0-1|true
staerkeBasis|EInt|0-1|true
charismaBasis|EInt|0-1|true
willenskraftBasis|EInt|0-1|true
intuitionBasis|EInt|0-1|true
logikBasis|EInt|0-1|true
modManager|ModificationManager|1-1|false
panzer|EInt|0-1|false
zustandKoerperlichMax|EInt|0-1|false
zustandGeistigMax|EInt|0-1|false
zustandGrenze|EInt|0-1|false
zustandKoerperlich|EInt|0-1|true
zustandGeistig|EInt|0-1|true
resonanz|EInt|0-1|false
geraetestufe|EInt|0-1|false
angriff|EInt|0-1|false
schleicher|EInt|0-1|false
datenverarbeitung|EInt|0-1|false
firewall|EInt|0-1|false
resonanzBasis|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeiten|[PersonaFertigkeit] (shr5-model#personafertigkeit)|true|0-*|true
fertigkeitsGruppen|[PersonaFertigkeitsGruppe] (shr5-model#personafertigkeitsgruppe)|true|0-*|true
spezies|[Spezies] (shr5-model#spezies)|false|1-1|true
koerperMods|[Koerpermods] (shr5-model#koerpermods)|true|0-*|true
eigenschaften|[PersonaEigenschaft] (shr5-model#personaeigenschaft)|true|0-*|true
complexForms|[PersonaKomplexForm] (shr5-model#personakomplexform)|true|0-*|true
echos|[Echo] (shr5-model#echo)|true|0-*|true

## ResonanzPersona



**attributes**

name | type | cardinality | changeable 
----|----|---|---
resonanz|EInt|0-1|false
geraetestufe|EInt|0-1|false
angriff|EInt|0-1|false
schleicher|EInt|0-1|false
datenverarbeitung|EInt|0-1|false
firewall|EInt|0-1|false
resonanzBasis|EInt|0-1|true


## KomplexeForm



** all super types :**
|[Quelle] (shr5-model#quelle)|[Beschreibbar] (shr5-model#beschreibbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
ziel|ResonanzZiel|0-1|true
dauer|ZauberDauer|0-1|true
schwund|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## PersonaKomplexForm



** all super types :**
|[Erlernbar] (shr5-model#erlernbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
form|[KomplexeForm] (shr5-model#komplexeform)|false|1-1|true

## Sprite



** all super types :**
|[ResonanzPersona] (shr5-model#resonanzpersona)|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
resonanz|EInt|0-1|false
geraetestufe|EInt|0-1|false
angriff|EInt|0-1|false
schleicher|EInt|0-1|false
datenverarbeitung|EInt|0-1|false
firewall|EInt|0-1|false
resonanzBasis|EInt|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
stufe|EInt|0-1|true
angriffMod|EInt|0-1|true
schleicherMod|EInt|0-1|true
datenverarbeitungMod|EInt|0-1|true
firewallMod|EInt|0-1|true
initativeMod|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## Echo



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)|[AbstraktModifikatoren] (shr5-model#abstraktmodifikatoren)| 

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
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## Vertrag



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## Lifestyle



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Vertrag] (shr5-model#vertrag)|[IntervallVertrag] (shr5-model#intervallvertrag)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
faelligkeitsIntervall|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## Wissensfertigkeit



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[Fertigkeit] (shr5-model#fertigkeit)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
kategorie|EString|0-1|true
ausweichen|EBoolean|0-1|true
spezialisierungen|EString|0-*|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
attribut|[EAttribute] (ecore-model#eattribute)|false|0-1|true

## Sprachfertigkeit



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[Fertigkeit] (shr5-model#fertigkeit)|[Wissensfertigkeit] (shr5-model#wissensfertigkeit)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
kategorie|EString|0-1|true
ausweichen|EBoolean|0-1|true
spezialisierungen|EString|0-*|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
attribut|[EAttribute] (ecore-model#eattribute)|false|0-1|true

## PersonaZustand



**attributes**

name | type | cardinality | changeable 
----|----|---|---
zustandKoerperlichMax|EInt|0-1|false
zustandGeistigMax|EInt|0-1|false
zustandGrenze|EInt|0-1|false


## Critter



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Quelle] (shr5-model#quelle)|[Spezies] (shr5-model#spezies)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
konstitutionMin|EInt|0-1|true
geschicklichkeitMin|EInt|0-1|true
reaktionMin|EInt|0-1|true
staerkeMin|EInt|0-1|true
charismaMin|EInt|0-1|true
willenskraftMin|EInt|0-1|true
intuitionMin|EInt|0-1|true
logikMin|EInt|0-1|true
edgeMin|EInt|0-1|true
magieMin|EInt|0-1|true
resonanzMin|EInt|0-1|true
essenzMin|EInt|0-1|true
konstitutionMax|EInt|0-1|true
geschicklichkeitMax|EInt|0-1|true
reaktionMax|EInt|0-1|true
staerkeMax|EInt|0-1|true
charismaMax|EInt|0-1|true
willenskraftMax|EInt|0-1|true
intuitionMax|EInt|0-1|true
logikMax|EInt|0-1|true
edgeMax|EInt|0-1|true
magieMax|EInt|0-1|true
resonanzMax|EInt|0-1|true
essenzMax|EInt|0-1|true
laufen|EInt|0-1|true
rennen|EInt|0-1|true
sprinten|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
angriff|[Nahkampfwaffe] (shr5-model#nahkampfwaffe)|true|1-1|true
kraefte|[CritterKraft] (shr5-model#critterkraft)|true|0-*|true

## IntervallVertrag



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Vertrag] (shr5-model#vertrag)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
faelligkeitsIntervall|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## Sin



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Vertrag] (shr5-model#vertrag)|[Fakeable] (shr5-model#fakeable)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
stufe|EInt|0-1|true
gefaelscht|EBoolean|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## Lizenz



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Vertrag] (shr5-model#vertrag)|[Fakeable] (shr5-model#fakeable)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
stufe|EInt|0-1|true
gefaelscht|EBoolean|0-1|true
lizenGegenstand|EString|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
lizenzTraeger|[Sin] (shr5-model#sin)|false|1-1|true

## Fakeable



** all super types :**
|[Beschreibbar] (shr5-model#beschreibbar)|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Vertrag] (shr5-model#vertrag)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
stufe|EInt|0-1|true
gefaelscht|EBoolean|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true

## Steigerbar



** all super types :**
|[Erlernbar] (shr5-model#erlernbar)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|0-1|true


## Erlernbar

A Tagging interface for all elements part of character advacements.



## Credstick



** all super types :**
|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Anwendbar] (shr5-model#anwendbar)|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
currenValue|EInt|0-1|true
maxValue|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true

## Menge

This interface is used to define items coming in great numbers like amunition and others.

**attributes**

name | type | cardinality | changeable 
----|----|---|---
anzahl|EInt|0-1|true
proAnzahl|EInt|0-1|true


## Munition



** all super types :**
|[Quelle] (shr5-model#quelle)|[GeldWert] (shr5-model#geldwert)|[Beschreibbar] (shr5-model#beschreibbar)|[Modifizierbar] (shr5-model#modifizierbar)|[Anwendbar] (shr5-model#anwendbar)|[AbstraktGegenstand] (shr5-model#abstraktgegenstand)|[Menge] (shr5-model#menge)| 

**attributes**

name | type | cardinality | changeable 
----|----|---|---
page|EString|0-1|true
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
anzahl|EInt|0-1|true
proAnzahl|EInt|0-1|true
damageType|SchadensTyp|0-1|true
damageMod|EInt|0-1|true
armorMod|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
srcBook|[SourceBook] (shr5-model#sourcebook)|false|0-1|true
mods|[AttributModifikatorWert] (shr5-model#attributmodifikatorwert)|true|0-*|true
fertigkeit|[Fertigkeit] (shr5-model#fertigkeit)|false|0-1|true
type|[Reichweite] (shr5-model#reichweite)|false|1-1|true


