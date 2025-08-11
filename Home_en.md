# Datacat Guide

## 1. General Information
 
datacat serves to structurally map object type catalogs.

In datacat, a distinction is made between **Reference Documents ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Referenzdokument.png), Dictionaries ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Dictionary.png), Themes ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Thema.png), Classes ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Klasse.png), Property Groups ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Merkmalsgruppe.png), Properties ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Merkmal.png), Value Lists ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Werteliste.png), Units ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Masseinheit.png)** and **Values ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Wert.PNG)**. These hierarchical data are linked together in the same order. An exception is that properties can be assigned directly to the class in addition to property groups. Furthermore, all concepts can be assigned to a dictionary. 

## 2. Displaying and Searching Data

After clicking on the menu symbol ![](https://github.com/dd-bim/datacat-editor/blob/master/pics/menusymboll.png) in the upper left corner, the main menu of datacat opens. Under the category **_"Search Catalog"_**, all themes with their associated elements are displayed. A theme must be assigned at least one class or sub theme to be displayed in this tree view.
By clicking on the triangle in front of the element, all elements linked to the element become visible. A higher-level element is positioned further to the left.
Themes form an exception. These can be nested multiple times within each other.
![](https://github.com/dd-bim/datacat-editor/blob/master/pics/Ansichten.png)

In the upper menu, there is a general search function for all objects stored in datacat.
In the main menu, there is a category for each element type. In each of these categories, all elements of this element type are listed. 
In the individual categories of datacat, you can execute the search function by element type after clicking on the respective element type.
After clicking on an element, the form for this element is displayed, where the linked elements and all information about the element can be found. 

## 3. Creating and Modifying Data

Creating and modifying data is only possible when a symbol with a checkmark is displayed in the upper menu before the username.

In the upper menu next to the search bar, reference documents, dictionaries, themes, property groups, properties, value lists, units of measurement, or values can be created. First, you must click on the triangle. In the opening list, the element type to be created must be selected.
![](https://github.com/dd-bim/datacat-editor/blob/master/pics/create.png)

In the opening window, the **Name** must be entered. Additional attributes must be specified as mandatory or optional depending on the concept. The entry of an **ID** is usually omitted, as it is also created automatically. 
The newly created element has no reference to other elements yet and is therefore not yet displayed in the tree view under "Search Catalog". 

In the form view under the version, the links to the "subordinate element type" can be created. To do this, you must first click on **_"Edit assignment"_**. Subsequently, in the right part of this subsection, the elements to be linked can be selected by clicking on the plus symbol. On the left side, existing links can be deleted again. 
![](https://github.com/dd-bim/datacat-editor/blob/master/pics/property_assignment.png)

Descriptions or translations of names or descriptions can be created using the **_"Add translation"_** button. A window opens where you must select the language [Default: German / (de)] and enter the text. By clicking on the floppy disk, the action is saved.
Texts are changed by clicking into the corresponding text field, making the change, and confirming the change by clicking on the floppy disk. If you click on the trash can instead of the floppy disk, the text is deleted from the form. For all changes or newly created elements, a notification appears in the lower right corner as confirmation of the process.
Changes cannot be undone. 

## 4. Validation 
The entered data can be checked for consistency and missing information using various queries.

## 5. Import / Export
Entries can be imported using a predefined CSV schema or a generic table in Excel format. Export can be done as CSV or ontology in .ttl format.

## 6. Table View
Enables a tabular view of topics, classes, property groups, and properties.

## 7. IDS Export
With the IDS Export, IDS files for requirement definition and IFC validation can be created using the concepts from datacat.
The tool implements IDS Version 1.0 and offers various facets for creating requirements. 
![](https://github.com/dd-bim/datacat-editor/blob/master/pics/ids.png)

## local installation
[local installation](https://github.com/dd-bim/datacat-editor/wiki/Guided_Installation_en)