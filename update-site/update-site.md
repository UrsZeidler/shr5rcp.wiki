## update-site

With the 0.1.8 release we introduce the updatesite mechanism build in the eclipse rich platform frame work. 
We provide an official updatesite at  http://opensource.urszeidler.de/shr5updatesite/ , which is build in and can be used to fetch the offical updates.

![export](wiki-images/images/updatemenu.png)

In the preferences you can schedule the update.
[Scheduling automatic updates](http://help.eclipse.org/juno/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-129.htm)

Currently a new version will not picked up by this mechanism so you need to pull the update manually.
With install new software.

A manually update is done by choosing the _install new software_ menu, as the software depends on some basic packages you should check these first: http://opensource.urszeidler.de/updatesites/de.urszeidler.eclipse.others.p2site_1.0.0-eclipse.feature/site.p2/ we depend on the emf commons feature.
![install-emf-commons](wiki-images/images/install-emf-commons.png)
You don't need to restart the application when you install the 

After installing the acual version you can update the shr5rcp plugins:
![install-shr5rcp](wiki-images/images/install-shr5rcp.png)
After that install you should restart like your'e ask to.

When you update from 0.2.6 or prev. to 0.2.7 or higher you might want to change the file _run_shr.ini_ and remove the start parameter -data to enable the workspace selection.

### install new software

With the update mechanism we enable also so possible to install new software. As the eclipse framework is a rich ecosystem there might be software you want to install other software.

For detail information see :

[Updating the installation](http://help.eclipse.org/juno/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-129.htm)
[Installing new software](http://help.eclipse.org/juno/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-129.htm)

[Uninstalling software (aka uninstalling features)](http://help.eclipse.org/juno/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-129.htm)


### development stream

Now the continuous integration system can provide snapshots between the official releases:
https://urszeidler.ci.cloudbees.com/job/shr5-maven/

getting closer to continuous delivery.

![install-1](wiki-images/images/install-menu.png)
Just like the _install new software_ case you provide the updatesite where to find the software (https://urszeidler.ci.cloudbees.com/job/shr5-maven/updatesite/), check it and install after you need to restart.

![install-2](wiki-images/images/install-new-software.png)


