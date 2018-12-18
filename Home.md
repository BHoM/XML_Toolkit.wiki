<img src="https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/XML_Toolkit/XML_Toolkit_01.png?token=AY52hkjdBCzVZ2mKV9KlejdAkoORD2pmks5cIrYCwA%3D%3D" height= 150>


# Welcome to the XML_Toolkit wiki!


## What is gbXML?
gbXML (green building XML schema) is an industry supported schema for sharing building information between broad range of building design software tools. It is a type of XML file that has over 500 types of elements and attributes that allow you to describe all aspects of a building. gbXML eliminates the need to re-enter the same building data and information over and over again into multiple building analysis tools.

XML_Toolkit helps you to generate cleaner and better quality of gbXML files.

Please find out more about schema XML_Toolkit http://www.gbxml.org/

## Getting started with gbXML and BHoM
### [How to load XML_Toolkit?](https://github.com/BuroHappoldEngineering/XML_Toolkit/wiki/02.-Getting-started)
### [Which components do I need?](https://github.com/BuroHappoldEngineering/XML_Toolkit/wiki/02.-Getting-started)
### [How to generate gbXML from BHoM?](https://github.com/BuroHappoldEngineering/XML_Toolkit/wiki/02.-Getting-started)
1. Pull information from Revit. Create the components from step 1 in the GIF and connect them to each other.
2. Modify your BHoM Objects in any user interface (Grasshopper or Dynamo). You have to explode your objects and connect them like they are connected in step 2 in the GIF in order to display your geometry.
3. Push your final result by connecting your objects (building or spaces) to the push component. Enter file name and filepath. When the script has run you will find the gbXML file in the folder you specified.


![bhom_gbxml_script](https://user-images.githubusercontent.com/31207156/39011368-224e559e-4409-11e8-933b-19560a5d18a1.gif)




## gbXML Viewers Ladybug-Tools Spider Aragog 
Click [here](http://www.ladybug.tools/spider/gbxml-viewer/r12/gv-app/gv-app.html) to view a web-based gbXML viewer where you can upload your gbXML file and view, pan, and rotate the model.