
* table of content
	* [browsing objects](Using the application#browsing-objects)
	* [editing objects](Using the application#editing-objects)
	* [model to text export](Using the application#model-to-text-export)
		* [using your own images](Using the application#using-your-own-images)
			* [importing images](Using the application#importing-images)
		* [export your resources](Using the application#export-your-resources)		
	* [create own projects](Using the application#create-own-projects)		


# using the application

### windows: perspective, views and editors

You could open several windows if you like, each window has a currently selected perspective a perspective is a window layout, a set of views and an editor area.

* Perspectives
	* ![res](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.product/icons/shrImage_6_16.png) The shr resources perspective contains the model explorer and the sourcebook view.
	* ![cd](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.product/icons/GeneratorPerspective16.png) The **[character building perspective](characterbuilding-perspective)**, shows the validation view which displays the current state in character building.
	* ![sb](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.product/icons/toc_link_obj.gif) The **sourcebook perspective** gives the [sourcebook](sourceBookView) view more room.
* views
	* Model Explorer The mighty tool to browse and edit the resources, this is an expert tool when used for editing. A simpler way to edit the object are the editors it self, which provides widgets for the relevant properties. 
	* ![sb](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.ecp/images/container_obj.gif) [SourcebookView](sourceBookView)
	* ![vv](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.ecp/images/valadapter_obj.gif) Character validation view, provides the rules and the math when creating a character.


### resources 

After [[Installation and starting]] you can browse the resource set(the model tree) and view/edit objects by double click them. The resource set are used to be the whole world of your shadowrun universe, the characters you generate, the resource like gears or new skills you create for your group, the creation rules used to create the characters and so on. 
[[wiki-images/images/BasicResourceSet-1.png|float]] The resources set is a kind of context, database or your file system, where all objects live in. The simples analogies would be the filesystem, and the model explorer is your file system Explorer with an integrated editor. You use it to browse thru your object tree, select elements and via context menu you can **add child objects**, **delete** or **import childs** or **export** the objects. For a brief overview over the gui elements you can refer to the [emf client platform docu](http://eclipsesource.com/blogs/tutorials/getting-started-with-the-emf-client-platform/#components).

For the basic actions there are some menu or editor short cuts.

The menu

* **Character**
	* _[character generator wizard](character-generator-wizard)_
	* _open generator object_, choose from the unfinished aka uncommitted generators to proceed the character generation.
	* _open managed character_, choose the character to open in the editor.

* **Extra**
	* _[create new item](createItemWizard)_
	* _open any object_, displays all objects in the resource set to choose from, open the chosen object in the editor.
	* _open item_ , same only for items.

* **[Script](script-runtime)** contains the script menu, see there.
* **Windows** 
	* _show welcome page_ simply open the welcome page again
	* _New Window_ open a new window, you could open as many windows as you like
	* _Show View_ open a view like the [source book view](sourceBookView)
	* _Preferences_ changed preferences 
	* _Show Perspective_ change the perspective of the current window

| Editor actions: |![tb](wiki-images/images/editor-toolbar.png) |
|---|---|
|![importexport](wiki-images/images/import-export.png)| [exporting/importing](importing-exporting) the object|
|![export](wiki-images/images/m2tButton.png)|Generate [characters sheets](m2t)|
|![da](wiki-images/images/duplicate-action.png)|Duplicate the object and store it in the same container.|
|![da](wiki-images/images/import-chummer-character.png)   | import a chummer character |
|![da](wiki-images/images/validate-action.png)   | validate result, push to validate again |


When you create a new items they are available for selection in their specific context, for example creating a new firearm some where in the resource set makes it available in all selections where can select a firearm, like buying gear. The objects are mostly stored in a container called **shrList**, which is a **Beschreibbar** and can have a name and an image, also a description for clarification. This list is used to group the objects together, in the explorer view you can show the child of the element by expanding it.

[[wiki-images/images/BasicResourceSet-2.png|align=right|float]]
The first shrList called **resources** contains all the definition stuff grouped by their type. Most of the resources came from an import of the cummer2 resources. There are all the available items, skills ect. located.

A resource set is bound to a project (see [create own projects](Using the application#create-own-projects) ) and is simply a [xmi](http://de.wikipedia.org/wiki/XMI) document in the workspace. The workspace it self is located in the directory **shr_workspace/** normally in the application directory. 
Every object in the resource set is a resource and can be exported. See [export your resources](Using the application#export-your-resources).


## browsing objects

It's all about resources. The resources and the resource set are the main concept in this application. There are like a directory structure in which the objects are contain. The objects are mostly stored in a container called shrList, which is a **Beschreibbar** and can have a name and an image, also a description for clarification or what ever. This list is used to group the objects together, in the explorer view you can show the child of the element by expanding it.

You save the resource set back to the disk by using the save button on the to of the explorer tree or the **save project** menu. [[wiki-images/images/model-explorer.png|float|align=left]].


## editing objects

To edit an object you need simply double click it, and the corresponding editor will show up. All the properties of the object are available for editing. In the context menu of the explorer you can also create new objects as child of the selected object. To see the different kind of objects refer to the [gear](The model#gear) and the [modifications](The model#modifications) section in the model document.
[[wiki-images/images/editor-examples.png]]
For details see the [[editing]] page.

## model to text export

For a lot of objects a model to text report is available.
![export](wiki-images/images/m2tButton.png)
this action open a dialog where you select the export target, as this always produces an output file you need to select the
target directory where the files will generated in.
![export dialog](wiki-images/images/exportToTextDialog.png) 
Here you select the export target suitable for the selected object.

You will find further infos on the [m2t](m2t) page.

### using your own images

As the **Beschreibbar** contract contains an image which is used in the for example in the tree, you might want to change/set the image of a **Beschreibbar** in its editor with the **change** button. In the dialog you can select images in your workspace or the file system, simply type the name or a wildcard and the dialog will show up the corresponding files in your workspace. 

#### importing images

It is no longer necessary to import the images in the workspace.
To provide the workspace with your own files you need to import them with the **import** action in the menu **project**. 

Here you select _File System_ and choose _next_ 
[[wiki-images/images/import-images.png]]
The convention is to use the _shr5Resource/images_ folder for the images, after import these files are also available in the **change** image dialog, simply by typing the beginning of the file name.

### change the printer preferences
[[wiki-images/images/print-Preferences.png]]
In the printer preferences you can change some printer relevant settings, like the currency symbol, or the page margin, the size and type of the fonts. As the sheet it self it is not sofisticated, the preferences are also.


## export your resources

You can export any selected resources, like your generator system or a created and committed character to a file by selecting the element and use the **Export** action in the context menu. [[wiki-images/images/export-shr5-generator-1.png|float]] And import the element also by the context menu as a child of the selected element. 
You can use the import and export function to migrate your data from one version to another. Normally there should be no compatibility problem.

If you want to creates your own report of the data, like in chummer the data format is a xml dialect and you can use xslt for example.
 


## create own projects

You could created your own projects and resources set as described here :

1. create a new project 
[[wiki-images/images/createProject-1.png]]
2. import the resource set 
[[wiki-images/images/prepare-workspace.png]]
You select the workspace provider and name the project, after you select the resource set file, it is named _build/out/shr5.xmi_ and press finish.

If you don't have a copy of the project checked out because you are not a developer or what so ever, you can get it from here :
[shr5.xmi](https://raw.github.com/UrsZeidler/shr5rcp/master/build/out/shr5.xmi)


# link jump


## create characters by using the generators

[create characters by using the generators](generators#create-characters-by-using-the-generators)

### the page generator


### the page persona

[the page persona](generators#the-page-persona)


### the page character

[the page character](generators#the-page-character)

### advancements

[advancements](generators#advancements)

### character sheet

[character sheet](generators#character-sheet)

### shr5 generator sheet page


### editing the character

[editing the character](generators#editing-the-character)

## shr5 core rule generator

[shr5 core rule](generators#shr5-core-rule)

### the page shr5 generator

[shr5 core rule](generators#the-page-shr5-generator)

## the shr5 karma based generator

[shr5 core rule](generators#the-shr5-karma-based-generator)

## freestyle

[freestyle](generators#freestyle)

## grunts

[grunts](generators#grunts)

## define your own generator system

[define your own generator system](generators#define-your-own-generator-system)
