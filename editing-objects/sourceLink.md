# source links

Source links are simple model elements defining a section the sourcebook by referring the sourcebook, the page and name as the start of the section. They work together with the [sourcebook view](sourceBookView).

## create source links from existing pdfs

Create a complete sourceLink based TOC from a pdf configured as [sourcebook](sourceBookView).
First create a sourceLink and set the sourcebook property, leave the page property blank. 
Now use the __Create source links from sourebook__ ![sourcebook-view](https://raw.githubusercontent.com/UrsZeidler/shr5rcp/master/de.urszeidler.shr5.ecp/images/collection.png) action to process the pdf. When using the action on a source link with no source and no page, for all in the preferences configured sourcebook a TOC is created.

When the pdf contains an outline a sourceLink object is created and set to the page. This way you get a SourceLink tree equivalent to a TOC, and as the SourceLink object is a source, the [sourcebook view](sourceBookView) will be linked with the selection of a SourceLink.

![sourcebook-view](wiki-images/images/SourceBookPerspective-2.png)

Filter the entries to display only the entries your are interested in, select the entry to update the sourcebook view](sourceBookView). The filter is a pattern filter where __*__ is a wildcard for many chars and __?__ for one character.

## create link on your own

You can create source inks by duplicate an existing one, which is the fastest way to do so, as the sourcebook and the page are set. Change the name of the link to the section you want to link.

In the model explorer you can organize the link structure via drag and drop.
 


