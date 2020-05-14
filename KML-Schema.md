Latest KML schema can be found [here](http://schemas.opengis.net/kml/).
More accessible documentation of the KML format:
- [Google's KML Reference](https://developers.google.com/kml/documentation/kmlreference)
- [Google's introductory KML tutorial](https://developers.google.com/kml/documentation/kml_tut) 

The current implementation allows pushing meshes with a default style to a KML file. 
The framework is in place to extend to more of the features offered by the KML format. The main KML elements for structuring documents, geometry and styling are below.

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

