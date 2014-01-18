after [[Installation and starting]] you need to prepare the workspace by importing the resource set, when finished you can browse the resource set(the model tree), and editing objects by double click on them.

1. create a new project 
![create new project](wiki-images/images/createProject-1.png)
2. import the resource set 
![import-resources](wiki-images/images/prepare-workspace.png)
You select the workspace provider and name the project, after you select the resource set file, it is named _build/out/shr5.xmi_ and press finish.

If you don't have a copy of the project checked out because you are not a developer or what so ever, you cn get it from here :
[shr5.xmi](https://raw.github.com/UrsZeidler/shr5rcp/master/build/out/shr5.xmi)

### browsing objects

The objects are mostly stored in a container called shrList, which is a _Beschreibbar_ and can have a name and an image, also a description for clarification or what ever. This list is used to group the objects together, in the explorer view you can show the child of the element by expanding it.


### editing objects

To edit an object you need simply double click it, and the corresponding editor will show up. All the properties ob the object are available for editing. In the context menu of the explorer you can also create new objects of any kind.


### create characters by using the generators

As it would be possible to create a character "by hand" with the editors, it would be hard to keep track with all theses constrains described in the core rule book. So to create a character you use a generator object which keeps track of all the constrains and the choices you made to define it.

A generator is a builder it creates one character, and is connected to a generator system, which describes the rules and options the user can choose. The generator system is a set of objects describing the rules and constrains for building a character. 

#### shr5 core rule

The shr5 core rule system is described in the [shadowrun fifth edition core rulebook](http://www.shadowruntabletop.com/) and is a kind of priority system. Thanks to the chummer2 project the complete data can be imported. To create a character with the shr5 core rule system, you need a shr5 generator object, linked with the rule system you like. Just double click it and the editor of the generator will open, this is a kind of wizard besides it doesn’t block and you could save the state of the generator whenever you want.


#### freestyle

The freestyle generator has no rules.

### define your own generator system

You can easily create you own set of rules for the shr5 generator, a good start would be by copy the system and then change the points to gain or disable some options by simply delete them from the system. If you do not use the technomacer, as you don't play with matrix you could simply remove the option, and it is no longer an option.  




