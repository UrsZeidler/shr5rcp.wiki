# browsing and editing managing the resources


## browsing objects

It's all about resources. The resources and the resource set are the main concept in this application. There are like a directory structure in which the objects are contain. The objects are mostly stored in a container called shrList, which is a **Beschreibbar** and can have a name and an image, also a description for clarification or what ever. This list is used to group the objects together, in the explorer view you can show the child of the element by expanding it.

You save the resource set back to the disk by using the save button on the to of the explorer tree or the **save project** menu. ![model-explorer](wiki-images/images/model-explorer.png).


## editing objects

To edit an object you need simply **double click** it in the model explorer, and the corresponding editor will show up. All the properties of the object are available for editing. In the context menu of the explorer you can also create new objects as child of the selected object. To see the different kind of objects refer to the [gear](The model#gear) and the [modifications](The model#modifications) section in the model document or in the [[shr5-model]] and [[shr5Management-model]]. 
![editor-example](wiki-images/images/editor-examples.png)
An editor contains several pages, this kind of editor is called _multipage editor_ and caintains pages for the different aspects of the object to edit. 


### adding childs

As some objects can contain other objects, you can create child's by selecting the object and open the context menu, where all applicable child's show up. ![createChilds-1](wiki-images/images/create-child-1.png) 

So the available object types differs with the selected object. ![createChilds-2](wiki-images/images/create-child-2.png)

After selected the editor of the newly created object will open up.

### editing childs

As every object is a child of another except for the root node, childs and objects are the same concept , so editing childs is in fact editing objects.

### removing objects

For removing object you simple select the object you want to remove and select **delete model element**
![remove-child](wiki-images/images/delete-child.png)

## importing exporting resources

To exchange the objects you created or changed with others you can export and import objects and it's child's.


### exporting

You can export any selected resources, like your generator system or a created and committed character to a file by selecting the element and use the **Export** action in the context menu. ![export generator](wiki-images/images/export-shr5-generator-1.png) And import the element also by the context menu as a child of the selected element. 
You can use the import and export function to migrate your data from one version to another. Normally there should be no compatibility problem.

As long as the character generator is not commited, there are two objects, the generator and the managed character in different locations, the generator where you created it, and the character in the selected group, so to export both you would need the export the **container** of both.

As after committing the generator is moved to the character, you can simply export the character, the generator and all owed stuff get export as well.

If you want to creates your own report of the data, like in chummer the data format is a xml dialect and you can use xslt for example.



### importing 

You always import an object as a child of another, and of course  not every object can have every other object as child, it must be applicable. 
![import-child](wiki-images/images/import-child.png)
So you select your parent object and choose **import child** from the context menu and select the file you want to import. When the object can be a child of the selected object it will be insert as one, if not a dialog show up and informs you.


