The current BHoM KML implementation allows pushing meshes with a default style to a KML file.

A simple demo file is available [here](https://burohappold.sharepoint.com/:u:/r/sites/BHoM/02_Current/12_Scripts/01_Test%20Scripts/XML_Toolkit/KML/kmlTest.gh?csf=1&web=1&e=AQSaQL)

KMLDocumentBuilder creates a single KML Document. The document is structured with folders, each folder contains the contents of one KMLGeometry. 

KMLGeometry is a group of BHoM IGeometry that share the same Geographic reference material.

Each folder in the KML document contains one KMLGeometry divided into one ot more Placemarks.

Each Placemark contains each of the BHoM IGeometry objects in the KMLGeometry.Geometries.