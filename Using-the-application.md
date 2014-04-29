
* table of content
	* [browsing objects](Using the application#browsing-objects)
	* [editing objects](Using the application#editing-objects)
	* [model to text export](Using the application#model-to-text-export)
		* [using your own images](Using the application#using-your-own-images)
			* [importing images](Using the application#importing-images)
	* [create characters by using the generators](Using the application#create-characters-by-using-the-generators)
		* [shr5 core rule](Using the application#shr5-core-rule)
			* [the page persona](Using the application#the-page-persona)
			* [the page character](Using the application#the-page-character)
			* [advancements](Using the application#advancements)
			* [character sheet](Using the application#character-sheet)
				* [editing the character](Using the application#editing-the-character)
		* [freestyle](Using the application#freestyle)
		* [grunts](Using the application#grunts)
		* [define your own generator system](Using the application#define-your-own-generator-system)
		* [export your resources](Using the application#export-your-resources)		
	* [create own projects](Using the application#create-own-projects)		


# using the application

After [[Installation and starting]] you can browse the resource set(the model tree) and view/edit objects by double click them. The resource set are used to be the whole world of your shadowrun universe, the characters you generate, the resource like gears or new skills you create for your group, the creation rules used to create the characters and so on. 
[[wiki-images/images/BasicResourceSet-1.png|float]] The resources set is a kind of context, database or your file system, where all objects live in. The simples analogies would be the filesystem, and the model explorer is your file system Explorer with an integrated editor. You use it to browse thru your object tree, select elements and via context menu you can **add child objects**, **delete** or **import childs** or **export** the objects. For a brief overview over the gui elements you can refer to the [emf client platform docu](http://eclipsesource.com/blogs/tutorials/getting-started-with-the-emf-client-platform/#components).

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

For a Shr5Generator :
* phpB report

For a managed character
* phpB report
* svg

On groups the export option is also available and for each applicable object the export is done.


### using your own images

As the **Beschreibbar** contract contains an image which is used in the for example in the tree, you might want to change/set the image of a **Beschreibbar** in its editor with the **change** button. In the dialog you can select images in your workspace, simply type the name or a wildcard and the dialog will show up the corresponding files in your workspace. 

#### importing images

To provide the workspace with your own files you need to import them with the **import** action in the menu **project**. 

Here you select _File System_ and choose _next_ 
[[wiki-images/images/import-images.png]]
The convention is to use the _shr5Resource/images_ folder for the images, after import these files are also available in the **change** image dialog, simply by typing the beginning of the file name.

### change the printer preferences
[[wiki-images/images/print-Preferences.png]]
In the printer preferences you can change some printer relevant settings, like the currency symbol, or the page margin, the size and type of the fonts. As the sheet it self it is not sofisticated, the preferences are also.


## create characters by using the generators

As it would be possible to create a character "by hand" with the editors, it would be hard to keep track with all theses constrains described in the core rule book. So to create a character you use a generator object which keeps track of all the constrains and the choices you made to define it.

A **generator** is a builder to create one character, and is connected to a generator system, which describes the rules and options the user can choose. The **generator system** is a set of objects describing the rules and constrains for building a character. It defines the start end exchange values and the limit constrains when building a system conform character. 

A generator has set of simple states, describing the generation phase it is in. 

* **new** this is the first state 
* **ready for creation** when all necessary choices are made the generator will change to this state and you are able to apply your choices
* **persona Created** when you have applied your generation choices the character is created and you will need to match the creation constrains defined by the rule system
* **committed** when all constrains are satisfied your character is able to be committed, a committed character is ready for gameplay and the generator will moved in the character.

All generators have a set of different pages allowing to edit the different aspects of the character.

* [the page generator](Using the application#the-page-generator)
* [the page persona](Using the application#the-page-persona)
* [the page character](Using the application#the-page-character)
* [advancements](Using the application#advancements)
* [character sheet](Using the application#character-sheet)
* [generator sheet](Using the application#generator-sheet)

currently we support three different kind of character generators :

* [shr5 core rule generator](Using the application#shr5-core-rule-generator) This generator is the priority system defines by the core rule book.
* [shr5 karma generator](Using the application#the-shr5-karma-based-generator) This is a karma based generator, no official refers exist for now.
* [freestyle](Using the application#freestyle) A simple generator to create unconstrained character, like critter contact npc, grunts or so on.



### the page generator

When you double click a new generator it's editor open. 
For all generator object, it here you choose a **generator system** you like to use. 
A character need a group to be associated with, as the group is the primary container for a managed character.

[[wiki-images/images/shr5-generator-ready.png]]

When you create your character the _2. create_ section will be opened and the editor get some new pages to edit the created character.
[[wiki-images/images/shr5-generator-created.png]]
Here you can exchange karma for resources and check which points you need to spend.
**With the reset command, you will destroy the managed character.** So be careful with that axe eugen.


### the page persona

[[wiki-images/images/shr5-generator-addSkills.png]]
On this page of the editor you define the attributes, skills and other persona related stuff of your character. All skill defined in the resource set are displayed, you could simple add new skills by creating them. The column value hold the skill or group value and the column dice pool displays the corresponding attribute and the effective dice pool.
Note that on this page you also manage the cyber and bioware also as the spells or ki powers, depending on your persona type.
Please refer to [persona](The model#persona) in the model to get an overview over the types and properties a persona has.


### the page character

[[wiki-images/images/shr5-generator-inventar.png]]
All the gear and the contracts are managed on this page, you also define the native language and the main life style, also the sex of your character. This is mostly the managed character part of the object, look to [character](The model#character) in the model section.

All changes will reflect in the generator ui.
[[wiki-images/images/shr5-generator-ui.png]]
Your character is stored in the group you choose.
[[wiki-images/images/character-groups.png]]


### advancements

On the advancement page you can exchange karma. 
[[wiki-images/images/character_advacements.png]]

You need to select an advancement type, like increase an attributes or learn a new spell, depending on your character. The software will track two dates associated with the change, the change when you did it in the real world, and a set able date in the shadowrun world.
[[wiki-images/images/character_advacements-1.png]]


### character sheet

You can find the Character sheet as last page in the character and generator editor. For now you could print a basic character sheet containing  most information needed to play.
[[wiki-images/images/character_sheet.png]]

When you change  your character you need to refresh the printing.

### shr5 generator sheet page

The generator page contains all information to check the spended resources points and so on. It should be usable for a game master to check all the character data fast and verify it.
[[wiki-images/images/shr5GeneratorSheet.png]]



### editing the character

[[wiki-images/images/CharacterTree-1.png]]
Characters are stored in the group you choose in the generator page. As the imported resources are not cover every aspect, and also you might want to have other stuff or change properties of it you can simply open the editor and change it the way it need. You can take a look at the example characters Rob and Kyra or Gu. This is mostly true for the edges and flaw and the bio/cyberware which lacking most modificators. You can use the context menu to create the appropriated.  
[[wiki-images/images/CharacterTree-2.png|float]]


## shr5 core rule generator

The shr5 core rule system is described in the [shadowrun fifth edition core rulebook](http://www.shadowruntabletop.com/) and is a kind of priority system. Thanks to the chummer2 project the data can be imported. To create a character with the shr5 core rule system, you need a **shr5 generator** object
[[wiki-images/images/create-shr5-generator.png]]
 linked with the rule system you like. Just double click it and the editor of the generator will open, this is a kind of wizard besides it doesn’t block and you could save the state of the generator whenever you want. In the validation section all violated rules are listed to give you hint what is missing before your character is ready to commit. 
[[wiki-images/images/validation.png]]
When you commit the character the generator object will be moved in the character as we want to keep the information of how the character was created. I have included the example characters from the core rule book as samples, the generator for Rob is ready to commit, as the character of Kyra is missing the option to spend the last karma on binding spirits for now, for James we miss the complex forms resources which we could not find in the chummer2 data.

### the page shr5 generator

When you double click a new shr5 generator it's editor open and look  like this. This is the page for the generator object, it here you choose the the **shr5 generator system** you like to use and after select the different priority options provided by the **shr5 generator system**. 
[[wiki-images/images/shr5-generator-new.png]]
A character need a group to be associated with, as the group is the primary container for a managed character.

[[wiki-images/images/shr5-generator-ready.png]]

When you create your character the _2. create_ section will be opened and the editor get some new pages to edit the created character.
[[wiki-images/images/shr5-generator-created.png]]
Here you can exchange karma for resources and check which points you need to spend.
**With the reset command, you will destroy the managed character.** So be careful with that axe eugen.

## the shr5 karma based generator

The karma generator is quite simple as it changes the character thru the advancements system. For now there is no offical reference for this kind generator.
You need too choose a meta type and a character concept. These choose able options are defined by the **chosen generator system**. 
![karma generator1](wiki-images/images/karma-generator-1.png)
After creating you need to spend the karma.
![karma generator1](wiki-images/images/karma-generator-2.png)
When you edit the character every change will be transformed in a character advancement.
![karma generator1](wiki-images/images/karma-generator-3.png)


## freestyle

The freestyle generator has no rules. You need to choose between an already created persona or define the metype and the persona type to create. After that you could change the properties of the character and commit all time.
[[wiki-images/images/freestyle-generator-1.png]]
[[wiki-images/images/freestyle-generator-2.png]]


## grunts

Grunts are described in the core rule book at page 378 as stated there are groups of npc.
You can create grunt group as child of the **Gamemaster Management** object(see [management](The model#management)), the grunts stats it self are defined as non player character and simply referred.  
[[wiki-images/images/create-grunt-group.png]]
In the grunt group editor you create the groups you need and link then to a **Non player character**, set the professional rating and so on.
[[wiki-images/images/grunt-group-editor.png]]
The sheet of the grunt group contains the data needed for using it in the game play.
[[wiki-images/images/grunt-group-sheet.png]]


## define your own generator system

You can easily create you own set of rules for the shr5 generator.
[[wiki-images/images/copy-shr5-generator.png]]

To copy an element simply drag and drop it in the **same** container.

[[wiki-images/images/define-shr5-generator-1.png]]

It is good to give a new name to the generator system be be able to distinguish them from another this one is called __My Own Theme Park With Blackjack and Hookers.__. You could change the basic properties like start karma or the karma to resources factor or disable some options by simply delete them from the system. If you do not use the technomacer, as you don't play with matrix you could simply remove the option, and it is no longer an option.  

[[wiki-images/images/define-shr5-generator-2.png]]

You can change the  building options by adding or removing skills for example, to dig deeper take a look at the [shr5 core rule generator model](The model#shr5-core-rule-generator).

[[wiki-images/images/define-shr5-generator-3.png]]

To use the newly created system you just select the system in the generator.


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


