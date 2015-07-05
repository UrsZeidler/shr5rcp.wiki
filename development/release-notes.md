# collected release notes


## 2015-07-05 Version [0.3.0](https://github.com/UrsZeidler/shr5rcp/issues?q=milestone:0.3.0)


* change the attribute widget to a spinner, also show the race min/max
* added content of the sourcebooks in the sourcebook editor
* some character sheets:
	* added some style to the fo character sheet
	* added pdf inventory card 
	* added second fo character sheet (in progress)
	
* import chummer resouces:
	* data trails
	* chrome and flesh
	
Thanks to the chummer guys.

## 2015-06-21 Version [0.3.0-rc](https://github.com/UrsZeidler/shr5rcp/issues?q=milestone:0.3.0-rc)

* added content of the sourcebooks in the sourcebook editor
* some character sheets :
	* added some style to the fo character sheet
	* added pdf inventory card 
	* added second fo character sheet (in progress)


## 2015-05-31 Version [0.2.9](https://github.com/UrsZeidler/shr5rcp/issues?q=milestone:0.2.9)

* added [extension point](https://github.com/UrsZeidler/shr5rcp/issues/207#issuecomment-107149209) for acceleo transformations
* added grenades and mini grenades
* added [source link](sourceLink) object for fast access of the rules in the sourcebook view
* added fast filter for the sourceLink editor and the shrList editor
* added some cyberdeck runtime properties and software modifications
* added some filters to the feature dialog

import from the chummer resources

* grenades and mini grenades
* foci

target platform

* update to ecp 1.5.1
* an [extension point](https://github.com/UrsZeidler/shr5rcp/issues/207#issuecomment-107149209) for acceleo transformations


## 2015-05-24 Version [0.2.9-rc](https://github.com/UrsZeidler/shr5rcp/issues?q=milestone:0.2.9-rc)


* added grenades and mini grenades
* added [source link](sourceLink) object for fast access of the rules in the sourcebook view
* added fast filter for the sourceLink editor and the shrList editor
* added some cyberdeck runtime properties and software modifications
* added some filters to the feature dialog

import from the chummer resources

* grenades and mini grenades
* foci

target platform

* update to ecp 1.5.1

### what's new

Create a complete sourceLink based TOC from a pdf configured as [sourcebook](sourceBookView).
First create a sourceLink and set the sourcebook property, leave the page property blank. 
Now use the __Create source links from sourebook__ ![sourcebook-view](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.ecp/images/collection.png) action to process the pdf. When using the action on a source link with no source and no page, for all in the preferences configured sourcebook a TOC is created.

The filter option is also available in the shrList editor, this way you can filter the resource tree and display the sourcebook text for the selected object. 

## 2015-05-03 Version [0.2.8](https://github.com/UrsZeidler/shr5rcp/issues?q=milestone:0.2.8)

* added a _reduce complexity_ preferences, per default no inner objects of a character are displayed in the model explorer
* changed sum to ten to sum to N (change the number in the generator system)
* comlinks can store sins
* vehicle modification
* added training time for player characters
* added sensors and sensor functions
* added martialart

* import from chummer2 :
  * sensors and sensor functions
  * martial arts and techniques


### what's new

The advancement for player characters manages the training time now. The training time is part of the character diary. The training can have several training ranges.

The missing martial art stuff is included, you can select a martial art as specialism of a skill, and add the techniques. When the character is committed you can learn new styles or techniques via training time.


## 2015-04-26 Version [0.2.8-rc](https://github.com/UrsZeidler/shr5rcp/issues?q=milestone:0.2.8-rc)

* added training time for player characters
* added sensors and sensor functions
* added martialart

* import from chummer2 :
  * sensors and sensor functions
  * martial arts and techniques


### what's new

The advancement for player characters manages the training time now. The training time is part of the character diary. The training can have several training ranges.

The missing martial art stuff is included, you can select a martial art as specialism of a skill, and add the techniques. When the character is committed you can learn new styles or techniques via training time.


## 2015-04-05 Version [0.2.7](https://github.com/UrsZeidler/shr5rcp/issues?q=milestone:0.2.7)

* added chummer character importer
* update the fo character sheet
* added armor mods
* added 'lifemodule generator'
* added workspace chooser
* added simple generator system M2T exporter
* added a simple duplicate action to create a copy of an object
![da](wiki-images/images/duplicate-action.png)

We need help by defining all the modules for the life module system. See https://github.com/UrsZeidler/shr5rcp/issues/213

* added a new ci [buildhive](https://buildhive.cloudbees.com/job/UrsZeidler/job/shr5rcp/) or continuous integration
* https://buildhive.cloudbees.com/job/UrsZeidler/job/shr5rcp/ws/de.urszeidler.shr5.updatesite/target/repository/


### what's new

* a simple chummer importer is available in the character group, it creates a character in this group
* the fo character sheet is not very nice styled but contains most of the infos needed for gameplay
* you can add armor modifications to an armor

## 2015-03-29 Version 0.2.7-rc

* added 'lifemodule generator'
* added workspace chooser
* added simple generator system M2T exporter
* added a simple duplicate action to create a copy of an object
![da](wiki-images/images/duplicate-action.png)

We need help by defining all the modules for the life module system. See https://github.com/UrsZeidler/shr5rcp/issues/213

### what's new

* The workspace selector let you define the directory used as data directory where all the stuff, the resources also the preferences are stored, when these directory don't exist it will be created. You could also switch the workspace with the 'switch workspace' action. There are also preferences to manage the workspace directories.

* Added the [life module generator](lifemodule-generator#lifemodule-generator) system described in "run faster" page 65. 
![lm-generator](wiki-images/images/lm-generator-ready.png)

* Added a text printer for generator systems (Shr5System/lifeModuleSystem)

## 2015-03-08 Version 0.2.6

* added a sourcebook view
* merging the svg based pdfs to one pdf


### what's new

* With the sourcebook view you can link your pdf sourcebooks with the selection. You need to configure the view in the preferences by selecting the pdf files and define an offset -the number of page the pdf is ahead or behind-.
 
![sourcebook-preferences](wiki-images/images/sourceViewPreferences.png)

![sourcebook-view](wiki-images/images/sourceBookView.png)

* Thanks to the people from this thread http://forums.shadowruntabletop.com/index.php?topic=19033.0 we could add the metatypes described in run faster, also added the sumToTen generator and the buy point karma generator system.

* Now we can merge the different pdf pages to one pdf document, thanks to pdfBox which we used to extract the text from the sourcebook pdfs.

* A credstick can now also contains 'shopping' transactions and 'transfer amount' transactions.
![create-transaction](wiki-images/images/createNewTransaction.png)

* Select the items you want, pay a fee if you have to, when ending the transaction with the buy action the items will we transfered to your character the transaction closed and withdraw from your credstick.
![shopping-transaction](wiki-images/images/shoppingTransaction-1.png)


## 2015-03-01 Version 0.2.6-rc

* added the sum to ten generator from run faster, also the buy point system and the new metatypes
* some bug fixing on the karma generator
* a credstick transaction types to manage shopping and to transfer amount between two sticks
* some update on the basic fo-character sheet

thanks to the people from this thread http://forums.shadowruntabletop.com/index.php?topic=19033.0

#### script:

* added a protocol writing script

#### model:

* added 'sum to ten' generator object
* added shopping transaction and transfer amount
* added some character properties like date of birth and height
 

#### resources:

* import run faster metatypes
* import sum to ten generator system


## 2015-02-08 Version 0.2.5

* added updatesite for the main plugins and the model plugins (if you want to use the api) http://opensource.urszeidler.de/shr5updatesite/
* some bugfixing and localization
* update app core to eclipse 4.4 and ecp 1.4
* update the display of damage and edge, also make it interactive
* activate the themes, you could install other themes 
   * https://raw.github.com/guari/eclipse-ui-theme/master/com.github.eclipseuitheme.themes.updatesite
   * http://eclipse-color-theme.github.io/update/


#### script:

* added handout for placements(scenes)

#### model:

* added traditions
* added localization of shrList
* character diary
  * pay the monthly contracts
  

#### resources:

* import traditions
* import weapon accessories
* import street level and prime runner system

### what's new

* added a compact 'overview' character page
* added a character diary
  * manage the interval contract payments
  * free notes
  * character advancements 
* minor update on the character board sheet
  * print diary
  * print all credstick transactions
* added bound spirit sheet

## 2015-02-01 Version 0.2.5-rc

* added updatesite for the main plugins and the model plugins (if you want to use the api) http://opensource.urszeidler.de/shr5updatesite/
* some bugfixing and localization
* update app core to eclipse 4.4 and ecp 1.4
* update the display of damage and edge, also make it interactive
* activate the themes, you could install other themes 
   * https://raw.github.com/guari/eclipse-ui-theme/master/com.github.eclipseuitheme.themes.updatesite
   * http://eclipse-color-theme.github.io/update/


#### script:

* added handout for placements(scenes)

#### model:

* added traditions
* added localization of shrList

#### resources:

* import traditions
* import weapon accessories
* import street level and prime runner system

### what's new

* added a compact 'overview' character page


## 2015-01-11 Version 0.2.4

* some minor enhancements  
* added import/export actions to the managed character and the list objects
* packs also working with bio and cyberware

### what's new

* import/export actions for 
	* shrList
	* character group
	* player management
	* gamemaster management
* only export action
	* managed character
	* script	

![importexport](wiki-images/images/import-export.png)


## 2015-01-04 Version 0.2.4-rc 

* script
	* added zest to display the script graph
	* added script printer
	* added placement combat simulator
* model to text
	* added npc sheet
* resources/model
	* added wizards to create new objects
	* added cyberware enhancement
	* added packs as a container to speed up the generation process 

### what's new

* [Wizards](createItemWizard) to create new objects. 
![open wizard](wiki-images/images/startCreateItemWizard.png)

* A script graph 
![s-g](wiki-images/images/script-graph.png)

* A simple script printer 
![script-printer](wiki-images/images/script-print.png)

* A simulator for the combat placements
![p-simulation](wiki-images/images/placement-simulation.png)

Added packs as management element,




## 2014-12-21 Version 0.2.3

* some minor bugfixing
* development
	* switched to eclipse 4.4 and sirius (ecoretools2) for modeling
* model
	* added substance container
	* added source constrains for character generation
* runtime
	* combat script wizard
	* added management of rigger console and cyberdeck
	* added management of ammunition and magazine for firearms
	* uses the ammo modification in damage tests
* webapp
	* some style adjustments
	* management of ammunition and magazine for firearms also rigger console and cyberdeck	


## 2014-12-14 Version 0.2.3-rc

* some minor bugfixing
* development
	* switched to eclipse 4.4 and sirius (ecoretools2) for modeling
* model
	* added substance container
	* added source constrains for character generation
* runtime
	* added management of rigger console and cyberdeck
	* added management of ammunition and magazine for firearms
	* uses the ammo modification in damage tests
* webapp
	* some style adjustments
	* management of ammunition and magazine for firearms also rigger console and cyberdeck	


## 2014-11-09 Version 0.2.2

* runtime 
	* Add a webserver and s simple web app to impersonate players for mobile clients for example. 

## 2014-10-31 Version 0.2.2-rc

* runtime 
	* Add a webserver and s simple web app to impersonate players for mobile clients for example. 

## 2014-10-12 Version 0.2.1

* enhance the runtime
	* ammunition management
	* support for the different fw modie
	* spend edge on seize ini, push the limit, second chance,close call

## 2014-10-05 Version 0.2.1-rc

* enhance the runtime
	* ammunition management
	* support for the different fw modie
	* spend edge on seize ini	

## 2014-09-19 Version 0.2.0

* resources
	* update the xsl to resources to the new working chummer5 project https://code.google.com/p/chummer5/
	* added complex forms
	* added mentors
	* added drugs and toxins

## 2014-09-07 Version 0.2.0-rc

* update script editing
* update script runtime
	* added a skip test option
	* initiative tracking
	* skill and success tests
	* damage management 
* resources
	* update the xsl to resources to the new working chummer5 project https://code.google.com/p/chummer5/
	* added complex forms
	* added mentors
	* added drugs and toxins

## 2014-08-16 Version 0.1.9

* fixed the product build and the updatesite

## 2014-08-09 Version 0.1.19-rc

* added script model
* added runtime model
* added command model
* minor fixes

## 2014-07-20 Version 0.1.8

* added the basic update site for the releases  : http://urszeidler.github.io/shr5rcp/shr5updatesite/ 

## 2014-07-13 Version 0.1.8-rc

* added scripting and runtime model
* added discriminator for the generator system
* added autoupdate for the rcp
	* snapshot updatesite https://urszeidler.ci.cloudbees.com/job/shr5-maven/updatesite/

## 2014-06-22 Version 0.1.7

* added an intro at the start of the application, there is an issue for some linux users 
* added an open any object action
* added maven as build system, https://urszeidler.ci.cloudbees.com/job/shr5-maven/ is the jenkis instance building the tests

## 2014-06-15 Version 0.1.7-rc

* added preferences to control the localization of the resources
* added wizard for character generator creation
* added a character building perspective with a linked validation view
* added double click behavior in all the composite widgets
* added commit and reset dialogs
* resource
	* some reordering
	
## 2014-05-25 Version 0.1.6

* added nice character sheet in m2t
* added focus binding 

## 2014-05-18 Version 0.1.6-rc

* added simple vehicle pdf
* support for localization on the objects
* added lifestyle options
* added commlinks, cyberdecks and other matrix related stuff like software
* added advancements for specialism
* added definable constrains for the generator system
* added spirits
* added binding of spirits
* Switch the reference from Xpath to xsid
* import from chummer2 :
	* import the spirits
	* import the critter powers
	* import commlinks
	* import programs and some software
	* import simple lifestyle options


## 2014-04-27 Version 0.1.5

* added acceleo as model to text transformation and some basic transformations
	* character to svg sheet
	* character to phpB sheet
* added type ref in amunition for the usable type
* changed the Wert(money value) interface to support calculated values also
* added freestyle generator report
* added karma generator report
* make the karma based generator usable like the normal generator
* added karma calculation section in the shr5Generator report
* added skill group for aspect magicians
* update to ecp 1.2
* added ammunition as object type
* import from chummer2 :
	* ammunition as object
	* create german resource set from the localization file

## 2014-03-30 Version 0.1.4

* added karma based generator
* added character advancements list in the character sheet
* allow to exchange karma for connections in the shr5 generator
* changed the dialog for selecting spells
* added a printer preferences
* filter all skills not usable for the character
* import from chummer2 :
	* fixed the attributes in skills for the magic and resonance attribute
	* imported the critter as species


## 2014-03-09 Version 0.1.3

* added specializations in persona
* added simple application to add a basic menu and to gain the control
* fixed several rounding and display errors
* added grunts as described in the core rule book
* import from chummer2 :
	* reorganized the resources
	* added container objects for game aiding
	* discrimination of projectile and fireweapon
	* added specs from skills


## 2014-02-15 Version 0.1.2

* straiten most of the localization issues, english and german are currently supporter
* added a freestyle generator to clone personas or create characters with no rule boundaries
* added https://www.eclipse.org/nebula/widgets/cdatetime/cdatetime.php as datepicker
* added some art from http://openclipart.org 
* implemented the character advancement system
* import from chummer2 :
	* reorganized the resources

## 2014-02-02 Version 0.1.1
	
* Added automatic creation of the resources.
* Added http://www.eclipse.org/nebula/widgets/paperclips/paperclips.php as simple print engine.
* Added most of the creation constrains.
* Added some examples 
* import from chummer2 :
	* added examples
	* added default attribute for skill
	* added select able skills for magic category
	* added lifestyle to money in from chummer
	
## 2014-01-19 Version 0.1.0
	
* First release  with some basic functions.