The current BHoM KML implementation allows pushing meshes with a default style to a KML file.

KMLDocumentBuilder creates a single KML Document. The document is structured with folders, each folder contains the contents of one KMLGeometry. Each folder contains one or more Placemarks, each Placemark contains each of the BHoM IGeometry objects in the KMLGeometry.