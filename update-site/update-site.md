## update-site

With the 0.1.8 release we introduce the updatesite mechanism build in the eclipse rich platform frame work. 
We provide an official updatesite at  http://urszeidler.github.io/shr5rcp/shr5updatesite/ , which is build in and
can be used to fetch the offical updates.

![export](wiki-images/images/updatemenu.png)

In the preferences you can schedule the update.
[Scheduling automatic updates](http://help.eclipse.org/juno/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-129.htm)

### install new software

With the update mechanism we enable also so posiblility to install new software. As the eclipse framework is a
rich ecosystem there might be software you want to install other software.

For detail information see :

[Updating the installation](http://help.eclipse.org/juno/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-129.htm)
[Installing new software](http://help.eclipse.org/juno/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-129.htm)

[Uninstalling software (aka uninstalling features)](http://help.eclipse.org/juno/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-129.htm)


### development stream

Now the continuous integration system can provide snapshots between the official releases :
https://urszeidler.ci.cloudbees.com/job/shr5-maven/

getting closer to continuous delivery.

![install-1](wiki-images/images/install-menu.png)
Just like the _install new software_ case you provide the updatesite where to find the software (https://urszeidler.ci.cloudbees.com/job/shr5-maven/updatesite/), check it and install after you need to restart.

![install-2](wiki-images/images/install-new-software.png)


