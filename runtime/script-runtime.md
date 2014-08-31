# script runtime

The script runtime is meant for the game master as a management of the game play.

You can play the script with you favored player characters. A script stores the information of the current game session so you can return to your game session on another day, simply save the data.

![start-script](wiki-images/images/start-script.png)
To start a script you choose the __start script__ action and select the script you want to start. When this script is _in use_ you will be ask if you want to continue the script, or start a new session.


When starting a new session, you need to select your player characters. 

### runtime characters

When you first add your player characters, the runtime repesetation is newly created so the character are like naked with a double click on a character you can open in and configure it.
![configure-runtime-character](wiki-images/images/configure-runtime-character.png)

Configure the character by adding stuff from it inventory and put some of the as armor, which is the clothes and if you want take some items in your hand, see more detail in the [combat view](script-runtime#combat-view) section. 

Here you also can see the current state of the character like the condition monitor or the current game play mods.

## runtime view

The runtime view displays the current placement/scene, all the notes, the time and the characters and the available actions.

As this is a gamemaster tool, in the action section you can probe a character, start a combat or switch to a next placement.

You can also start the time tracking if you want to keep track of the game time. You can change the time factor, when a game minute is not like a real minute.

![runtime-1](wiki-images/images/runtime-placement-1.png)

### action section

The action section displays all characters, the player character and the characters of the groups in the placement.

* __start timetracking__ To let the game time pass you choose a real time to game time factor after that the clock will start moving.
* __start combat turn__ Start a combat turn by selecting the combatants. See [combat view](script-runtime#combat-view) for more details.
* __execute action__ By selecting a character and a test you let the selected character execute an action like a skill test.
* __switch placements__ When the placement is done, the players decide to move on, change the scene. 



### time tracking section

In combat the time tracking is disabled but a combat turn counts as 3 seconds as defined in the crb.

When you start the time tracking the time moves on in the chosen factor, you may also change the time by hand, to keep track.


### protocol

The protocol stores all the informations happening, when a character make a test, when the group moves on or a combat take place. The history will be available for the whole playing session, and could be exported before a new game would be started. So with the protocol you have a basic description of how and what happens in the game.  


## combat view

When it gets nasty and the combat starts the perspective changed a bit. After selecting the combatants the initiative roll is done and displayed as dialog, as player normally want to throw their own dices all ini result are changeable. (the seize option is currently not implemented)

![combat start](wiki-images/images/combat-start.png)

After setting the initiative the combat view displays the list of initatives, the current active phase is at the top where the active character can choose it's actions, the right and left and are displayed, a character might choose using the object, dropping or change it.
![combat start](wiki-images/images/combat-view-1.png)

When using, the appropriated action is created, for a meele weapon a complex action and so on. This is the "step 1. declare", of resolving combat.

After selection the combat turn actions executing will start the actions. Which is "step 2. attack", where you select a target for the attack and the basic properties like the basic probe modifications.

The resolving of the action will will produce the series of tests like in the defense section decribte. First the defending character can roll a defense test, when not defending making a damage test.


#### probing sequence

The probing sequence is interrupted by dialogs in which you able to set the necessary information or change it when for example the play has thrown is own dice.

Each action will display a dialog at the start of the action, where you can change the input, and at the end, displaying the outcome.



