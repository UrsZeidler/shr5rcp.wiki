## runtime webapp

### Jo chummer, you can plug your comlink in the deck of your master's PAN.

You can start a webserver which provides a simple web app giving mobile clients access to impersonate a single player character. As we are shadowrunners and don't trust the cooperations this is done with the local area network, LAN. 

No external services is needed as we got all the infrastructure and can provide the services by our self. All you need is a LAN which is provided by your WLAN router for example. 

![webapp overview](wiki-images/images/webapp-overview.png)

The webserver provides a simple html based web application, so every client with a web browser should be able to use it. There are some jquery javascipt to do the polling, as http is not the protocol to host applications in general. 
For now this is kept simple as it is not really the kind of development stuff I like much. We always welcome contributions.

## start the webserver

The webserver can only be started after a script is started. Use the menu **start webserver** to start, and the menu **manage session** to see the server state, the url where the web app is accessible for the clients and which player are already connected.

![manage session](wiki-images/images/manage-session.png) 

The server url is simply the ip address of the client running the shr5rcp application at the defined port (default 8089), and the entry is main.

The main screen contains the player you can impersonate and the history of the script.

![main app](wiki-images/images/main-app.png) 


#### impersonate a player

To impersonate a player follow the link on the main screen.
![impersonate player](wiki-images/images/impersonate-character.png)
On the character screen you can change the inventory of your character, see the history and state, and take part of the game flow as the webapp will display a dialog when it came to probes for your character.
In this dialog you can enter the probe result if you want to throw then on your own(skip test), you could also let the program throw the dices.

![dialog1](wiki-images/images/web-app-dialog-1.png)

For examples the imitative, or an attack 

![dialog2](wiki-images/images/web-app-dialog-2.png)

Later on we could also providing actions to initiate probes and reduce the management of the gamemaster.
