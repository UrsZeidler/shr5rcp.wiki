
Eine einfache und schnelle Übersicht über die Arbeitsweise und die Konzepte der Applikation.

## resourcen basiert

Das basis Konzept der Applikation ist das Resourcen Set, es ist die Versammlung aller Objekte. Das Resourcen Set ist wie ein Datei System in dem einige Objekte, wie Ordner andere Objekte enthalten.
![rsourceset](wiki-images/images/BasicResourceSet-1.png)
Der Modelexplorer stellt dieses Objektbaum dar, die Objekte die Kinder enthalten lassen sich aufklappen, Analog zum Dateisystem Browser und mit einem doppelklick auf ein Objekt wird der zugehörige Editor geöffnet und das Objekt kann bearbeitet werden.
Die Änderungen an den Objekten kann mit dem "speicher" button oder dem "speicher projekt" Menü Eintrag übernommen werden. 
![model-explorer](wiki-images/images/model-explorer.png)

Diese Editoren enthalten in der Regel mehrere Seiten in denen die Eigenschaften nach Aspekten bearbeitet werden können. 

So ein ResourcenSet ist das "Shadowrun Universum" in dem alle Objekte leben. Es enthält neben den Ausrüstungen, Fertigkeiten usw. auch die Generatorsysteme die die Regeln und Faktoren beschreiben wie ein Charaktere zu erstellen ist, die erstellten Charaktere und die Generator Objekte mit deren Hilfe Charaktere erstellt werden.

Durch das erstellen eines neuen Objektes im ResourcenSet wird dieses in seinem Kontext allen Objekten zur Verfügung gestellt.Z. B.  wird eine Fertigkeit hinzugefügt, so kann sie fortan in der  Charaktergenerierung eingesetzt werden.

Alle Objekte können innerhalb der Applikation bearbeitet werden. In diesem Sinne ist ein ResourcenSet selbst beschreibend und genügend.

### Objekte bearbeiten

Mit hilfe der Editoren können die Eigenschaften der Objekte bearbeitet werden.

Mit Hilfe des Kontext Menüs können neue Kind Objekte angelegt werden.![createChilds-1](wiki-images/images/create-child-1.png)  Die Art der Kinder wird vorgegeben durch das ausgewählte Objekt. 
![createChilds-2](wiki-images/images/create-child-2.png)

Der Editor eines neu erstellten Objektes öffnet sich automatisch.
Über das Kontext Menü lassen sich die Objekte auch entfernen.
![remove-child](wiki-images/images/delete-child.png)

### Charakter Erstellung

Ließen sich Charaktere mit hilfe der Edioren zwar erstellen, so wäe es doch eine mühslige Angelegenheit die ganzen Bedingungen und vergebene Punkte im Auge zu behalten um einen reglekonformen Charakter zu erstellen.
Dafür existieren spezielle Objekte, sogenannte Generatoren. Ein Generator Objekt sammelt alle nötigen Informationen und Bedingungen für das erzeugen eines Charakters, es ist vergleichbar mir einem Dialog an dessen Ende der Charakter erstellt und bearbeitet werden kann.

Im Augenblick bietet die Anwendung folgende Generator Typen an :

* [grw generator](Using the application#shr5-core-rule) Dieser Generator stellt das im Grundregelwerk definierte Prioriäten System dar.
* [shr5 karma generator](Using the application#the-shr5-karma-based-generator) Ein Karma basiertes Erstellungssystem. 
* [freestyle](Using the application#freestyle) Einen einfachen Generator zur Erstellung von Chrakteren ohne Reglen, wie Schergen oder Connections etc..

Ein Generator ist mit einem Generator System verbunden das die Regeln, Faktoren und Bedingengen beschreibt die der Generator anzuwenden hat. 

* [FreeStyle](shr5management-model#freestyle)
* [Shr5System](shr5management-model#shr5system)


  

 
 