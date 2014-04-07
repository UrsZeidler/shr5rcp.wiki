# concret classes in the model shr5

## all AbstraktPersona

* [MudanPersona] (shr5-model#MudanPersona)
* [KiAdept] (shr5-model#KiAdept)
* [Magier] (shr5-model#Magier)
* [MysticAdept] (shr5-model#MysticAdept)
* [AspektMagier] (shr5-model#AspektMagier)
* [Technomancer] (shr5-model#Technomancer)


## all Erlernbar

* [PersonaFertigkeit] (shr5-model#PersonaFertigkeit)
* [PersonaFertigkeitsGruppe] (shr5-model#PersonaFertigkeitsGruppe)
* [KiKraft] (shr5-model#KiKraft)
* [PersonaEigenschaft] (shr5-model#PersonaEigenschaft)
* [PersonaZauber] (shr5-model#PersonaZauber)
* [Initation] (shr5-model#Initation)
* [PersonaKomplexForm] (shr5-model#PersonaKomplexForm)


## all AbstraktModifikatoren

* [Cyberware] (shr5-model#Cyberware)
* [BioWare] (shr5-model#BioWare)
* [KiKraft] (shr5-model#KiKraft)
* [FernkampfwaffeModifikator] (shr5-model#FernkampfwaffeModifikator)
* [PersonaEigenschaft] (shr5-model#PersonaEigenschaft)
* [Schutzgeist] (shr5-model#Schutzgeist)
* [CritterKraft] (shr5-model#CritterKraft)
* [Echo] (shr5-model#Echo)


## all GeldWert

* [Gegenstand] (shr5-model#Gegenstand)
* [Nahkampfwaffe] (shr5-model#Nahkampfwaffe)
* [Feuerwaffe] (shr5-model#Feuerwaffe)
* [Wurfwaffe] (shr5-model#Wurfwaffe)
* [Projektilwaffe] (shr5-model#Projektilwaffe)
* [Cyberware] (shr5-model#Cyberware)
* [BioWare] (shr5-model#BioWare)
* [Kleidung] (shr5-model#Kleidung)
* [Bodenfahrzeug] (shr5-model#Bodenfahrzeug)
* [PassagierFahrzeug] (shr5-model#PassagierFahrzeug)
* [Drohne] (shr5-model#Drohne)
* [FahrzeugModifikation] (shr5-model#FahrzeugModifikation)
* [Vertrag] (shr5-model#Vertrag)
* [Lifestyle] (shr5-model#Lifestyle)
* [Sin] (shr5-model#Sin)
* [Lizenz] (shr5-model#Lizenz)
* [Credstick] (shr5-model#Credstick)
* [Munition] (shr5-model#Munition)



# all classes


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
srcBook|SourceBook|false|0-1|true

## SourceBook

|[Beschreibbar] (shr5-model#Beschreibbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
beschreibung|EString|0-1|true
image|EString|0-1|true
name|EString|1-1|true
startShrTime|ShrDate|0-1|true
endShrTime|ShrDate|0-1|true


## AbstraktPersona

|[Beschreibbar] (shr5-model#Beschreibbar)|[KoerperlicheAttribute] (shr5-model#KoerperlicheAttribute)|[SpezielleAttribute] (shr5-model#SpezielleAttribute)|[GeistigeAttribute] (shr5-model#GeistigeAttribute)|[ChrakterLimits] (shr5-model#ChrakterLimits)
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
fertigkeiten|PersonaFertigkeit|true|0-*|true
fertigkeitsGruppen|PersonaFertigkeitsGruppe|true|0-*|true
spezies|Spezies|false|1-1|true

## Gegenstand

|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Anwendbar] (shr5-model#Anwendbar)|[AbstraktGegenstand] (shr5-model#AbstraktGegenstand)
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
srcBook|SourceBook|false|0-1|true
mods|AttributModifikatorWert|true|0-*|true
fertigkeit|Fertigkeit|false|0-1|true

## GeldWert


**attributes**

name | type | cardinality | changeable 
----|----|---|---
wert|EBigDecimal|0-1|true
verfuegbarkeit|EString|0-1|true


## Reichweite

|[Beschreibbar] (shr5-model#Beschreibbar)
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


**attributes**

name | type | cardinality | changeable 
----|----|---|---
wert|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
attribut|EAttribute|false|0-1|true
modifiziertes|Modifizierbar|false|0-1|true

## Modifizierbar



**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
mods|AttributModifikatorWert|true|0-*|true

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

|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Anwendbar] (shr5-model#Anwendbar)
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
srcBook|SourceBook|false|0-1|true
mods|AttributModifikatorWert|true|0-*|true
fertigkeit|Fertigkeit|false|0-1|true

## AbstaktFernKampfwaffe

|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Anwendbar] (shr5-model#Anwendbar)|[AbstraktGegenstand] (shr5-model#AbstraktGegenstand)|[AbstaktWaffe] (shr5-model#AbstaktWaffe)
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
srcBook|SourceBook|false|0-1|true
mods|AttributModifikatorWert|true|0-*|true
fertigkeit|Fertigkeit|false|0-1|true
reichweite|Reichweite|false|1-1|true

## AbstaktWaffe

|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Anwendbar] (shr5-model#Anwendbar)|[AbstraktGegenstand] (shr5-model#AbstraktGegenstand)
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
srcBook|SourceBook|false|0-1|true
mods|AttributModifikatorWert|true|0-*|true
fertigkeit|Fertigkeit|false|0-1|true

## Nahkampfwaffe

|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Anwendbar] (shr5-model#Anwendbar)|[AbstraktGegenstand] (shr5-model#AbstraktGegenstand)|[AbstaktWaffe] (shr5-model#AbstaktWaffe)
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
srcBook|SourceBook|false|0-1|true
mods|AttributModifikatorWert|true|0-*|true
fertigkeit|Fertigkeit|false|0-1|true

## Feuerwaffe

|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Anwendbar] (shr5-model#Anwendbar)|[AbstraktGegenstand] (shr5-model#AbstraktGegenstand)|[AbstaktWaffe] (shr5-model#AbstaktWaffe)|[AbstaktFernKampfwaffe] (shr5-model#AbstaktFernKampfwaffe)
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
srcBook|SourceBook|false|0-1|true
mods|AttributModifikatorWert|true|0-*|true
fertigkeit|Fertigkeit|false|0-1|true
reichweite|Reichweite|false|1-1|true
einbau|FernkampfwaffeModifikator|true|0-*|true
magazin|Munition|false|0-*|true

## Wurfwaffe

|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Anwendbar] (shr5-model#Anwendbar)|[AbstraktGegenstand] (shr5-model#AbstraktGegenstand)|[AbstaktWaffe] (shr5-model#AbstaktWaffe)|[AbstaktFernKampfwaffe] (shr5-model#AbstaktFernKampfwaffe)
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
srcBook|SourceBook|false|0-1|true
mods|AttributModifikatorWert|true|0-*|true
fertigkeit|Fertigkeit|false|0-1|true
reichweite|Reichweite|false|1-1|true

## ShrList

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

## Projektilwaffe

|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Anwendbar] (shr5-model#Anwendbar)|[AbstraktGegenstand] (shr5-model#AbstraktGegenstand)|[AbstaktWaffe] (shr5-model#AbstaktWaffe)|[AbstaktFernKampfwaffe] (shr5-model#AbstaktFernKampfwaffe)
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
srcBook|SourceBook|false|0-1|true
mods|AttributModifikatorWert|true|0-*|true
fertigkeit|Fertigkeit|false|0-1|true
reichweite|Reichweite|false|1-1|true

## FertigkeitsGruppe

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
fertigkeiten|Fertigkeit|true|0-*|true

## Fertigkeit

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)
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
srcBook|SourceBook|false|0-1|true
attribut|EAttribute|false|0-1|true

## PersonaFertigkeit

|[Erlernbar] (shr5-model#Erlernbar)|[Steigerbar] (shr5-model#Steigerbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|0-1|true
spezialisierungen|EString|0-*|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeit|Fertigkeit|false|0-1|true

## PersonaFertigkeitsGruppe

|[Erlernbar] (shr5-model#Erlernbar)|[Steigerbar] (shr5-model#Steigerbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
gruppe|FertigkeitsGruppe|false|0-1|true

## Cyberware

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)|[AbstraktModifikatoren] (shr5-model#AbstraktModifikatoren)|[Koerpermods] (shr5-model#Koerpermods)|[GeldWert] (shr5-model#GeldWert)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true
persona|AbstraktPersona|false|0-1|true
einbau|AbstraktGegenstand|true|0-*|true

## BioWare

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)|[AbstraktModifikatoren] (shr5-model#AbstraktModifikatoren)|[Koerpermods] (shr5-model#Koerpermods)|[GeldWert] (shr5-model#GeldWert)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true
persona|AbstraktPersona|false|0-1|true

## Koerpermods

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)|[AbstraktModifikatoren] (shr5-model#AbstraktModifikatoren)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true

## AbstraktModifikatoren

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true

## GeistigeAttribute


**attributes**

name | type | cardinality | changeable 
----|----|---|---
charisma|EInt|0-1|false
willenskraft|EInt|0-1|false
intuition|EInt|0-1|false
logik|EInt|0-1|false


## MudanPersona

|[Beschreibbar] (shr5-model#Beschreibbar)|[KoerperlicheAttribute] (shr5-model#KoerperlicheAttribute)|[SpezielleAttribute] (shr5-model#SpezielleAttribute)|[GeistigeAttribute] (shr5-model#GeistigeAttribute)|[ChrakterLimits] (shr5-model#ChrakterLimits)|[AbstraktPersona] (shr5-model#AbstraktPersona)|[Panzerung] (shr5-model#Panzerung)|[PersonaZustand] (shr5-model#PersonaZustand)|[KoerperPersona] (shr5-model#KoerperPersona)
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
fertigkeiten|PersonaFertigkeit|true|0-*|true
fertigkeitsGruppen|PersonaFertigkeitsGruppe|true|0-*|true
spezies|Spezies|false|1-1|true
koerperMods|Koerpermods|true|0-*|true
eigenschaften|PersonaEigenschaft|true|0-*|true

## KoerperPersona

|[Beschreibbar] (shr5-model#Beschreibbar)|[KoerperlicheAttribute] (shr5-model#KoerperlicheAttribute)|[SpezielleAttribute] (shr5-model#SpezielleAttribute)|[GeistigeAttribute] (shr5-model#GeistigeAttribute)|[ChrakterLimits] (shr5-model#ChrakterLimits)|[AbstraktPersona] (shr5-model#AbstraktPersona)|[Panzerung] (shr5-model#Panzerung)|[PersonaZustand] (shr5-model#PersonaZustand)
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
fertigkeiten|PersonaFertigkeit|true|0-*|true
fertigkeitsGruppen|PersonaFertigkeitsGruppe|true|0-*|true
spezies|Spezies|false|1-1|true
koerperMods|Koerpermods|true|0-*|true
eigenschaften|PersonaEigenschaft|true|0-*|true

## MagischeMods

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)|[AbstraktModifikatoren] (shr5-model#AbstraktModifikatoren)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true

## KiKraft

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)|[AbstraktModifikatoren] (shr5-model#AbstraktModifikatoren)|[MagischeMods] (shr5-model#MagischeMods)|[Erlernbar] (shr5-model#Erlernbar)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true

## MagischePersona

|[Beschreibbar] (shr5-model#Beschreibbar)|[KoerperlicheAttribute] (shr5-model#KoerperlicheAttribute)|[SpezielleAttribute] (shr5-model#SpezielleAttribute)|[GeistigeAttribute] (shr5-model#GeistigeAttribute)|[ChrakterLimits] (shr5-model#ChrakterLimits)|[AbstraktPersona] (shr5-model#AbstraktPersona)|[Panzerung] (shr5-model#Panzerung)|[PersonaZustand] (shr5-model#PersonaZustand)|[KoerperPersona] (shr5-model#KoerperPersona)|[BaseMagischePersona] (shr5-model#BaseMagischePersona)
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
fertigkeiten|PersonaFertigkeit|true|0-*|true
fertigkeitsGruppen|PersonaFertigkeitsGruppe|true|0-*|true
spezies|Spezies|false|1-1|true
koerperMods|Koerpermods|true|0-*|true
eigenschaften|PersonaEigenschaft|true|0-*|true
initationen|Initation|true|0-*|true
mentor|Schutzgeist|false|0-1|true

## BaseMagischePersona


**attributes**

name | type | cardinality | changeable 
----|----|---|---
magie|EInt|1-1|false
magieBasis|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
initationen|Initation|true|0-*|true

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

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true
angriff|Nahkampfwaffe|true|1-1|true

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

|[Beschreibbar] (shr5-model#Beschreibbar)|[KoerperlicheAttribute] (shr5-model#KoerperlicheAttribute)|[SpezielleAttribute] (shr5-model#SpezielleAttribute)|[GeistigeAttribute] (shr5-model#GeistigeAttribute)|[ChrakterLimits] (shr5-model#ChrakterLimits)|[AbstraktPersona] (shr5-model#AbstraktPersona)|[Panzerung] (shr5-model#Panzerung)|[PersonaZustand] (shr5-model#PersonaZustand)|[KoerperPersona] (shr5-model#KoerperPersona)|[BaseMagischePersona] (shr5-model#BaseMagischePersona)|[MagischePersona] (shr5-model#MagischePersona)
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
fertigkeiten|PersonaFertigkeit|true|0-*|true
fertigkeitsGruppen|PersonaFertigkeitsGruppe|true|0-*|true
spezies|Spezies|false|1-1|true
koerperMods|Koerpermods|true|0-*|true
eigenschaften|PersonaEigenschaft|true|0-*|true
initationen|Initation|true|0-*|true
mentor|Schutzgeist|false|0-1|true
kikraft|KiKraft|true|0-*|true

## Kleidung

|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Anwendbar] (shr5-model#Anwendbar)|[AbstraktGegenstand] (shr5-model#AbstraktGegenstand)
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
srcBook|SourceBook|false|0-1|true
mods|AttributModifikatorWert|true|0-*|true
fertigkeit|Fertigkeit|false|0-1|true

## FernkampfwaffeModifikator

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)|[AbstraktModifikatoren] (shr5-model#AbstraktModifikatoren)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true

## Anwendbar



**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
fertigkeit|Fertigkeit|false|0-1|true

## PersonaEigenschaft

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)|[AbstraktModifikatoren] (shr5-model#AbstraktModifikatoren)|[Erlernbar] (shr5-model#Erlernbar)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true

## ProbenModifikatoren


**attributes**

name | type | cardinality | changeable 
----|----|---|---
schadenswiederstand|EInt|0-1|true
heilung|EInt|0-1|true


## Magier

|[Beschreibbar] (shr5-model#Beschreibbar)|[KoerperlicheAttribute] (shr5-model#KoerperlicheAttribute)|[SpezielleAttribute] (shr5-model#SpezielleAttribute)|[GeistigeAttribute] (shr5-model#GeistigeAttribute)|[ChrakterLimits] (shr5-model#ChrakterLimits)|[AbstraktPersona] (shr5-model#AbstraktPersona)|[Panzerung] (shr5-model#Panzerung)|[PersonaZustand] (shr5-model#PersonaZustand)|[KoerperPersona] (shr5-model#KoerperPersona)|[BaseMagischePersona] (shr5-model#BaseMagischePersona)|[MagischePersona] (shr5-model#MagischePersona)|[Zauberer] (shr5-model#Zauberer)|[AstraleProjektion] (shr5-model#AstraleProjektion)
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
fertigkeiten|PersonaFertigkeit|true|0-*|true
fertigkeitsGruppen|PersonaFertigkeitsGruppe|true|0-*|true
spezies|Spezies|false|1-1|true
koerperMods|Koerpermods|true|0-*|true
eigenschaften|PersonaEigenschaft|true|0-*|true
initationen|Initation|true|0-*|true
mentor|Schutzgeist|false|0-1|true
zauber|PersonaZauber|true|0-*|true

## Zauberer


**attributes**

name | type | cardinality | changeable 
----|----|---|---
enzug|EInt|0-1|false
tradition|MagischeTradition|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
zauber|PersonaZauber|true|0-*|true

## MysticAdept

|[Beschreibbar] (shr5-model#Beschreibbar)|[KoerperlicheAttribute] (shr5-model#KoerperlicheAttribute)|[SpezielleAttribute] (shr5-model#SpezielleAttribute)|[GeistigeAttribute] (shr5-model#GeistigeAttribute)|[ChrakterLimits] (shr5-model#ChrakterLimits)|[AbstraktPersona] (shr5-model#AbstraktPersona)|[Panzerung] (shr5-model#Panzerung)|[PersonaZustand] (shr5-model#PersonaZustand)|[KoerperPersona] (shr5-model#KoerperPersona)|[BaseMagischePersona] (shr5-model#BaseMagischePersona)|[MagischePersona] (shr5-model#MagischePersona)|[KiAdept] (shr5-model#KiAdept)|[Zauberer] (shr5-model#Zauberer)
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
fertigkeiten|PersonaFertigkeit|true|0-*|true
fertigkeitsGruppen|PersonaFertigkeitsGruppe|true|0-*|true
spezies|Spezies|false|1-1|true
koerperMods|Koerpermods|true|0-*|true
eigenschaften|PersonaEigenschaft|true|0-*|true
initationen|Initation|true|0-*|true
mentor|Schutzgeist|false|0-1|true
kikraft|KiKraft|true|0-*|true
zauber|PersonaZauber|true|0-*|true

## PersonaZauber

|[Erlernbar] (shr5-model#Erlernbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
formel|Zauber|false|1-1|true

## Zauber

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)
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
srcBook|SourceBook|false|0-1|true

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

|[Beschreibbar] (shr5-model#Beschreibbar)|[KoerperlicheAttribute] (shr5-model#KoerperlicheAttribute)|[SpezielleAttribute] (shr5-model#SpezielleAttribute)|[GeistigeAttribute] (shr5-model#GeistigeAttribute)|[ChrakterLimits] (shr5-model#ChrakterLimits)|[AbstraktPersona] (shr5-model#AbstraktPersona)|[Panzerung] (shr5-model#Panzerung)|[PersonaZustand] (shr5-model#PersonaZustand)|[KoerperPersona] (shr5-model#KoerperPersona)|[BaseMagischePersona] (shr5-model#BaseMagischePersona)|[MagischePersona] (shr5-model#MagischePersona)|[Zauberer] (shr5-model#Zauberer)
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
fertigkeiten|PersonaFertigkeit|true|0-*|true
fertigkeitsGruppen|PersonaFertigkeitsGruppe|true|0-*|true
spezies|Spezies|false|1-1|true
koerperMods|Koerpermods|true|0-*|true
eigenschaften|PersonaEigenschaft|true|0-*|true
initationen|Initation|true|0-*|true
mentor|Schutzgeist|false|0-1|true
zauber|PersonaZauber|true|0-*|true
aspekt|FertigkeitsGruppe|false|1-1|true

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

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)|[AbstraktModifikatoren] (shr5-model#AbstraktModifikatoren)|[MagischeMods] (shr5-model#MagischeMods)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true

## Initation

|[Erlernbar] (shr5-model#Erlernbar)|[Steigerbar] (shr5-model#Steigerbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|0-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
erlernt|MetaMagie|false|0-1|true

## MetaMagie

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

## CritterKraft

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)|[AbstraktModifikatoren] (shr5-model#AbstraktModifikatoren)|[MagischeMods] (shr5-model#MagischeMods)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true

## Fahrzeug

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Anwendbar] (shr5-model#Anwendbar)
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
srcBook|SourceBook|false|0-1|true
fertigkeit|Fertigkeit|false|0-1|true
modifizierungen|FahrzeugModifikation|true|0-*|true

## Bodenfahrzeug

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Anwendbar] (shr5-model#Anwendbar)|[Fahrzeug] (shr5-model#Fahrzeug)|[PassagierFahrzeug] (shr5-model#PassagierFahrzeug)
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
srcBook|SourceBook|false|0-1|true
fertigkeit|Fertigkeit|false|0-1|true
modifizierungen|FahrzeugModifikation|true|0-*|true

## PassagierFahrzeug

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Anwendbar] (shr5-model#Anwendbar)|[Fahrzeug] (shr5-model#Fahrzeug)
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
srcBook|SourceBook|false|0-1|true
fertigkeit|Fertigkeit|false|0-1|true
modifizierungen|FahrzeugModifikation|true|0-*|true

## Drohne

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Anwendbar] (shr5-model#Anwendbar)|[Fahrzeug] (shr5-model#Fahrzeug)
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
srcBook|SourceBook|false|0-1|true
fertigkeit|Fertigkeit|false|0-1|true
modifizierungen|FahrzeugModifikation|true|0-*|true

## FahrzeugModifikation

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)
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
srcBook|SourceBook|false|0-1|true
funktion|AbstraktGegenstand|true|0-*|true

## Technomancer

|[Beschreibbar] (shr5-model#Beschreibbar)|[KoerperlicheAttribute] (shr5-model#KoerperlicheAttribute)|[SpezielleAttribute] (shr5-model#SpezielleAttribute)|[GeistigeAttribute] (shr5-model#GeistigeAttribute)|[ChrakterLimits] (shr5-model#ChrakterLimits)|[AbstraktPersona] (shr5-model#AbstraktPersona)|[Panzerung] (shr5-model#Panzerung)|[PersonaZustand] (shr5-model#PersonaZustand)|[KoerperPersona] (shr5-model#KoerperPersona)|[ResonanzPersona] (shr5-model#ResonanzPersona)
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
fertigkeiten|PersonaFertigkeit|true|0-*|true
fertigkeitsGruppen|PersonaFertigkeitsGruppe|true|0-*|true
spezies|Spezies|false|1-1|true
koerperMods|Koerpermods|true|0-*|true
eigenschaften|PersonaEigenschaft|true|0-*|true
complexForms|PersonaKomplexForm|true|0-*|true
echos|Echo|true|0-*|true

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

|[Quelle] (shr5-model#Quelle)|[Beschreibbar] (shr5-model#Beschreibbar)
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
srcBook|SourceBook|false|0-1|true

## PersonaKomplexForm

|[Erlernbar] (shr5-model#Erlernbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|1-1|true

**references**

name | type | containment | cardinality | changeable
----|---|---|---|---
form|KomplexeForm|false|1-1|true

## Sprite

|[ResonanzPersona] (shr5-model#ResonanzPersona)|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)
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
srcBook|SourceBook|false|0-1|true

## Echo

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)|[AbstraktModifikatoren] (shr5-model#AbstraktModifikatoren)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true

## Vertrag

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)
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
srcBook|SourceBook|false|0-1|true

## Lifestyle

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Vertrag] (shr5-model#Vertrag)|[IntervallVertrag] (shr5-model#IntervallVertrag)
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
srcBook|SourceBook|false|0-1|true

## Wissensfertigkeit

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[Fertigkeit] (shr5-model#Fertigkeit)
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
srcBook|SourceBook|false|0-1|true
attribut|EAttribute|false|0-1|true

## Sprachfertigkeit

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[Fertigkeit] (shr5-model#Fertigkeit)|[Wissensfertigkeit] (shr5-model#Wissensfertigkeit)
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
srcBook|SourceBook|false|0-1|true
attribut|EAttribute|false|0-1|true

## PersonaZustand


**attributes**

name | type | cardinality | changeable 
----|----|---|---
zustandKoerperlichMax|EInt|0-1|false
zustandGeistigMax|EInt|0-1|false
zustandGrenze|EInt|0-1|false


## Critter

|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Quelle] (shr5-model#Quelle)|[Spezies] (shr5-model#Spezies)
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
mods|AttributModifikatorWert|true|0-*|true
srcBook|SourceBook|false|0-1|true
angriff|Nahkampfwaffe|true|1-1|true
kraefte|CritterKraft|true|0-*|true

## IntervallVertrag

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Vertrag] (shr5-model#Vertrag)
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
srcBook|SourceBook|false|0-1|true

## Sin

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Vertrag] (shr5-model#Vertrag)|[Fakeable] (shr5-model#Fakeable)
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
srcBook|SourceBook|false|0-1|true

## Lizenz

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Vertrag] (shr5-model#Vertrag)|[Fakeable] (shr5-model#Fakeable)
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
srcBook|SourceBook|false|0-1|true
lizenzTraeger|Sin|false|1-1|true

## Fakeable

|[Beschreibbar] (shr5-model#Beschreibbar)|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Vertrag] (shr5-model#Vertrag)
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
srcBook|SourceBook|false|0-1|true

## Steigerbar

|[Erlernbar] (shr5-model#Erlernbar)
**attributes**

name | type | cardinality | changeable 
----|----|---|---
stufe|EInt|0-1|true


## Erlernbar




## Credstick

|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Anwendbar] (shr5-model#Anwendbar)|[AbstraktGegenstand] (shr5-model#AbstraktGegenstand)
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
srcBook|SourceBook|false|0-1|true
mods|AttributModifikatorWert|true|0-*|true
fertigkeit|Fertigkeit|false|0-1|true

## Menge


**attributes**

name | type | cardinality | changeable 
----|----|---|---
anzahl|EInt|0-1|true
proAnzahl|EInt|0-1|true


## Munition

|[Quelle] (shr5-model#Quelle)|[GeldWert] (shr5-model#GeldWert)|[Beschreibbar] (shr5-model#Beschreibbar)|[Modifizierbar] (shr5-model#Modifizierbar)|[Anwendbar] (shr5-model#Anwendbar)|[AbstraktGegenstand] (shr5-model#AbstraktGegenstand)|[Menge] (shr5-model#Menge)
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
srcBook|SourceBook|false|0-1|true
mods|AttributModifikatorWert|true|0-*|true
fertigkeit|Fertigkeit|false|0-1|true
type|Reichweite|false|1-1|true


