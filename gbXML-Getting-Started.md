##  What you need to get started?
* Core BHoM components (For more about BHoM/installing BHoM see: [here](https://github.com/BHoM/XML_Toolkit/wiki/Refereces))

* UI of your choice e.g. Revit (2018)/Dynamo, Rhino/Grasshopper, Dynamo Core, Excel

* If you are planning on interacting with Revit please [review here](https://github.com/BHoM/Revit_Toolkit/wiki)


##  How to use XML toolkit?

Download sample visual programming script from [here](https://github.com/BHoM/samples/tree/master/XML_Toolkit) for one of the following UIs:
* Revit/Dynamo
* DynamoSandbox
* Rhino/Grasshopper
* Excel

## How to generate gbXML from BHoM
1. Pull information from Revit. Create the components from step 1 in the GIF and connect them to each other.
2. Modify your BHoM Objects in any user interface (Grasshopper or Dynamo). You have to explode your objects and connect them like they are connected in step 2 in the GIF in order to display your geometry.
3. Push your final result by connecting your objects (building or spaces) to the push component. Enter file name and filepath. When the script has run you will find the gbXML file in the folder you specified.


![bhom_gbxml_script](https://user-images.githubusercontent.com/31207156/39011368-224e559e-4409-11e8-933b-19560a5d18a1.gif)
