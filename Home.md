# Anleitung Datacat

## 1.	Allgemeines
 
Datacat dient zum strukturierten Abbilden von Objektartenkatalogen.

In Datacat wird zwischen **Referenzdokumente ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Referenzdokument.png), Dictionaries ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Dictionary.png), Themen ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Thema.png), Klassen ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Klasse.png), Merkmalsgruppen ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Merkmalsgruppe.png), Merkmalen ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Merkmal.png), Wertelisten ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Werteliste.png), Maßeinheiten ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Masseinheit.png)** und **Werten ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Wert.PNG)** unterschieden. In derselben Reihenfolge werden diese hierarchischen Daten miteinander verknüpft. Eine Ausnahme ist, dass Merkmale neben den Merkmalsgruppen auch direkt der Klasse zugeordnet werden können. Außerdem können alle Konzepte einem Dictionary zugeordnet werden. 

## 2.	Daten anzeigen und suchen

Nach dem Klicken auf das Menüsymbol ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/menusymboll.png) in der linken oberen Ecke, öffnet sich das Hauptmenü von Datacat. Unter der Kategorie **_„Katalog durchsuchen“_** werden alle Fachmodelle mit den zugehörigen Elementen dargestellt. Einem Fachmodell muss mindestens eine Gruppe zugewiesen werden, um in dieser Baumansicht dargestellt zu werden.
Durch Klicken auf das Dreieck vor dem Element, werden alle mit dem Element verknüpften Elemente sichtbar. Ein höhergeordnetes Element steht weiter links.
Bei den Werten gibt es eine Ausnahme in der Ansicht, hierbei werden alle möglichen Werte mit ihrer Ordnungsnummer unterhalb der Werteliste dargestellt. Alle tatsächlich für die Klasse existierenden Werte werden mit geringerem Abstand unter den möglichen Werten dargestellt.Themen bilden eine Außnahme. Diese können mehrfach ineinander verschachtelt sein.
![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Ansichten.png)
Im oberen Menü ist eine allgemeine Suchfunktion für alle in datacat gespeicherten Objekte vorhanden.
Im Hauptmenü gibt es für jede Elementart eine Kategorie. In jeder dieser Kategorien werden alle Elemente dieser Elementart aufgelistet. 
In den einzelnen Kategorien von datacat kann man nach Klicken auf die jeweilige Elementart die Suchfunktion nach Elementart ausführen.
Nachdem man auf ein Element geklickt hat, wird das Formular zu diesem Element angezeigt, indem die verlinkten Elemente und alle Informationen über das Element zu finden sind. 

## 3.	Eingeben und ändern von Daten

Das Eingeben und Ändern von Daten ist nur möglich, wenn in dem oberen Menü vor dem Benutzernamen ein Symbol mit einem Haken abgebildet ist.

Im oberen Menü neben der Suchleiste können Referenzdokumente, Dictionaries, Themen, Merkmalsgruppen, Merkmale, Wertelisten, Maßeinheiten oder Werte erstellt werden. Dabei muss zunächst auf das Dreieck geklickt werden. In der sich öffnenden Liste muss die zu erstellende Elementart ausgewählt werden.
![](https://github.com/dd-bim/datacat-editor/blob/master/pics/create.png)
In dem sich öffnenden Fenster muss der **Name** eingegeben werden. Weitere Attribute sind je nach Konzept obligatorisch oder optional anzugeben. Auf die Eingabe einer **ID** wird in der Regel verzichtet, da diese auch automatisch erstellt wird. 
Das neu erstellte Element besitzt noch keinen Bezug zu anderen Elementen und wird deshalb in der Baumansicht unter „Katalog durchsuchen“ noch nicht dargestellt. 

In der Formularansicht unter der Version können die Verlinkungen zu der „untergeordneten Elementart“ erstellt werden. Dazu muss zunächst auf **_„ZUORDNUNG BEARBEITEN“_** geklickt werden. Anschließend können im rechten Teil dieses Unterpunktes durch Klicken auf das Plussymbol die zu verlinkenden Elemente ausgewählt werden. Auf der linken Seite können bereits bestehende Verlinkungen wieder gelöscht werden. 
![](https://github.com/dd-bim/datacat-editor/blob/master/pics/property_assignment.png)

Beschreibungen oder Übersetzungen der Namen oder Beschreibungen können mittels des Buttons **_„ÜBERSETZUNG HINZUFÜGEN“_** erstellt werden. Es öffnet sich ein Fenster, indem man die Sprache auswählen [Standard: Deutsch / (de)] und den Text eingeben muss. Durch Klicken auf die Diskette wird die Aktion gespeichert.
Texte werden geändert, indem man in das entsprechend Textfeld hineinklickt, die Änderung vornimmt und durch Klicken auf die Diskette die Änderung bestätigt. Wenn man auf den Mülleimer anstatt auf die Diskette klickt, wird der Text aus dem Formular gelöscht. Bei allen Änderungen oder neu erstellten Elementen erscheint in der rechten unteren Ecke ein Hinweis als Bestätigung des Vorgangs.
Änderungen können nicht rückgängig gemacht werden. 

## 4. Prüfen 
Die eingegebenen Daten können mit verschiedenen Abfragen auf Konsistenz und fehlende Informationen geprüft werden.

## 5. Import / Export
Einträge können mit Hilfe eines vordefinierten csv-Schemas oder einer generischen Tabelle im Excel-Format importiert werden. Der Export kann als CSV oder Ontologie im .ttl-Format erfolgen.

## 6. Tabellenansicht
Ermöglicht eine Tabellarische Ansicht der Themen, Klassen, Merkmalsgruppen und Merkmale.

## 7. IDS-Export
Mit dem IDS Export können mit Hilfe der Konzepte aus datacat IDS Dateien für die Anformderungsdefinition und IFC-Prüfung erstellt werden.
Das Tool implementiert die IDS Version 1.0 und biete verschiedene Facetten für die Erstellung von Anforderungen an. 
![](https://github.com/dd-bim/datacat-editor/blob/master/pics/ids.png)
