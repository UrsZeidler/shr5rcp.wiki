# Welcome to the shr5rcp wiki!

Shr5rcp stand for shadowrun 5.0 rich client platform, it is client based software to created and manage shadowrun characters and all the resources describe in the sorcebooks. Shadowrun is a pen and paper rpg ([http://www.shadowruntabletop.com/](http://www.shadowruntabletop.com/))

For now it contains :
* karma based character generator
* editors for the resources objects
* shadowrun 5 character generator after the core rule book 
* a simple character sheet
* grunt editor and sheet
* various text exports like svg or phpB

see the upcoming and past changes : [changelog](https://github.com/UrsZeidler/shr5rcp/blob/master/build/etc/ChangeLog)

[[wiki-images/images/editor-examples.png]]


**funny is the links in the sidemap dont work on this page.** (The home of the wiki.)
so these could come handy :

* [[Installation and starting]]
	* [starting](Installation and starting#starting)
* [[Using the application]]
	* [browsing objects](Using the application#browsing-objects)
	* [editing objects](Using the application#editing-objects)
		* [using your own images](Using the application#using-your-own-images)
			* [importing images](Using the application#importing-images)
	* [create characters by using the generators](Using the application#create-characters-by-using-the-generators)
		* [shr5 core rule](Using the application#shr5-core-rule)
			* [the page abstract persona](Using the application#the-page-abstract-persona)
			* [the page inventory](Using the application#the-page-inventory)
			* [advancements](Using the application#advancements)
			* [character sheet](Using the application#character-sheet)
		* [freestyle](Using the application#freestyle)
		* [grunts](Using the application#grunts)
		* [define your own generator system](Using the application#define-your-own-generator-system)
		* [export your resources](Using the application#export-your-resources)		
	* [create own projects](Using the application#create-own-projects)		

development :
* [[The model]]
	* [the shr5 model](The model#the-shr5-model)
		* [createable Persona Types](The model#createable-Persona-Types)
		* [persona](The model#persona)
		* [modifications](The model#modifications)
		* [character](The model#character)
		* [character generator](The model#character-generator)
			* [freestyle generator](The model#freestyle-generator)
			* [shr5 core rule generator](The model#shr5-core-rule-generator)
		* [gear](The model#gear)
	
* [[Building and development]]
	* [dependencies](Building and development#dependencies)
		* [building](Building and development#building)
	* [contributing](Building and development#contributing)
		* [providing examples](Building and development#providing-examples)
			* [providing model resources](Building and development#providing-model-resources)
		* [contributing code](Building and development#contributing-code)
		* [write documentation](Building and development#write-documentation)
	* [release cycle](Building and development#release-cycle)
	* [roadmap](Building and development#roadmap)
		* [short objectives](Building and development#short-objectives)
		* [long objectives](Building and development#long-objectives)
	* [localisation](Building and development#localisation)


[[wiki-images/images/simpleOverview.png]]
The [chummer](https://github.com/finsterdexter/chummer2) project seems to be discontinued but some of the resources are already ported the shr5 system, so I write a simple XSL transformation to store the chummer data in the format of the application.
![client-gui1](wiki-images/images/character.png)
There are several customized editors to edit the resources.
![client-gui1](wiki-images/images/fwgui.png)
