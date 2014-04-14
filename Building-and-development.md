# dependencies

The application is developed with eclipse http://eclipse.org/downloads/ currently in version 4.3 kepler, I recommend the [Eclipse Modeling Tools](http://eclipse.org/downloads/packages/eclipse-modeling-tools/keplersr1) as it contains most stuff needed. 

List of dependencies :
* [EMF](http://www.eclipse.org/modeling/emf/) of course
* [EcoreTools](http://eclipse.org/ecoretools/) to work with the ecore diagram files
* [EMF Client Platform](http://www.eclipse.org/ecp/) 1.1 
* [EMFForms](http://eclipse.org/ecp/emfforms/) 1.1 
* [nebular widgets](https://www.eclipse.org/nebula/) 
	* CdateTime
	* Paperclip


Check out the code with git, simplest to do so is with the eGit plugin in eclipse.

* [eGit](http://eclipse.org/egit/) 

If you are not familiar working with git or egit : [EGit-user-guide](http://wiki.eclipse.org/EGit/User_Guide)
I would recommend [cloning the repository](http://wiki.eclipse.org/EGit/User_Guide#Cloning_Remote_Repositories).


In **build/targetplatform/** you will find the [targetplatform](http://help.eclipse.org/kepler/index.jsp?topic=%2Forg.eclipse.pde.doc.user%2Fconcepts%2Ftarget.htm) for development. 
There is one flaw in this target platform as it references the bable repository on my computer. There is no offical update site by now. 



## building

The shr5 application is a eclipse product export, I use [buckmister](http://www.eclipse.org/buckminster/) in combination with [jenkins](http://jenkins-ci.org/) to create these platform dependent product exports.

The jenkins jobs can be found at  build/jenkins , there are three jobs, one to create the target platform(_emf-client-platform-git.xml_), one to execute the tests(_shr5-4.3-tests-git.xml_) and one building the product(_shr5-4.3-git.xml_).

![build-pipeline](wiki-images/images/jenkins-building.png)

You import the job via jenkins console.
If have an other job pushing a release to github which uses the [ant script](https://github.com/UrsZeidler/shr5rcp/blob/master/build/ant/build.xml) to do so by calling the target __create.release__.


## localisation 

The localization of the software falls in three different parts

1. The resources, as the resources manage their names them self, they need to be in the specific language.
2. The application, there are some files where all the strings are stored in a simple name=value format. The model part uses the default resource bundle implementation. 
3. The workbench and the eclipse stuff. These are managed by the [babel project](https://www.eclipse.org/babel/) 

The project resources are located here :

[de.urszeidler.shr5.model.edit/plugin.properties](https://github.com/UrsZeidler/shr5rcp/blob/master/de.urszeidler.shr5.model.edit/plugin.properties) 

[de.urszeidler.shr5.model.edit/plugin_de.properties](https://github.com/UrsZeidler/shr5rcp/blob/master/de.urszeidler.shr5.model.edit/plugin_de.properties) 

[de.urszeidler.shr5.management.model.edit/plugin.properties](https://github.com/UrsZeidler/shr5rcp/blob/master/de.urszeidler.shr5.management.model.edit/plugin.properties) 

[de.urszeidler.shr5.management.model.edit/plugin.properties](https://github.com/UrsZeidler/shr5rcp/blob/master/de.urszeidler.shr5.management.model.edit/plugin_de.properties) 

While the gui and printer part uses the eclipse Message NL system [Message Bundles](http://help.eclipse.org/kepler/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Freference%2Fmisc%2Fmessage_bundles.html)

[de.urszeidler.shr5.ecp/src/de/urszeidler/shr5/ecp/editor/pages/messages.properties](https://github.com/UrsZeidler/shr5rcp/blob/master/de.urszeidler.shr5.ecp/src/de/urszeidler/shr5/ecp/editor/pages/messages.properties)

[de.urszeidler.shr5.ecp/src/de/urszeidler/shr5/ecp/editor/pages/messages_de.properties](https://github.com/UrsZeidler/shr5rcp/blob/master/de.urszeidler.shr5.ecp/src/de/urszeidler/shr5/ecp/editor/pages/messages_de.properties)

[de.urszeidler.shr5.ecp/src/de/urszeidler/shr5/ecp/printer/messages.properties](https://github.com/UrsZeidler/shr5rcp/blob/master/de.urszeidler.shr5.ecp/src/de/urszeidler/shr5/ecp/printer/messages.properties)

[de.urszeidler.shr5.ecp/src/de/urszeidler/shr5/ecp/printer/messages_de.properties](https://github.com/UrsZeidler/shr5rcp/blob/master/de.urszeidler.shr5.ecp/src/de/urszeidler/shr5/ecp/printer/messages_de.properties)



 
So if you want to have the application in your preferred language you need to address these three points, if you lucky the bable resources already exist in a good quality.  
 

Currently german and english are supported.

# roadmap 

There are some short terms objectives, but also some more long terms. It is not bad to distinct them from another.

## short objectives 

The basic objectives are simply in one sentence : Provide a shr5 character editor to create characters conforming to the building rules which can be printed as sheet.

This implies the following :

* a description of the elements building a character, this we call the model
* a set of editors to define the elements
* a set of elements as described in the rule books


## long objectives 

As we have all the data from the characters we could provide game master aid as initiative/state tracking, management of players and none players. 
Building of scenarios and campaigns. 

There are a lot of interesting technologies available around the eclipse platform.

* http://www.eclipse.org/ecf/
* http://eclipse.org/rap/

