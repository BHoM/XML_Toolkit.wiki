Latest KML schema can be found [here](http://schemas.opengis.net/kml/).
- [User friendly version](https://developers.google.com/kml/documentation/kmlreference)
- [Good starting point for any one wanting to get involved](https://developers.google.com/kml/documentation/kml_tut) 

We are currently supporting the pushing meshes to a KML file. Each mesh is located in a KML folderface is represented as a KML Polygon
The framework is in place to extend to more of the features offered by the KML format.

* Container
  * Document
  * Folder
  * Placemark
  * Container
* Geometry
  * InnerBoundaryls
  * LinearRing
  * MultiGeometry
  * OuterBoundary
  * Point
  * Polygon
* Style
    * ColourStyle
    * LineStyle
    * PolyStyle
    * Style

