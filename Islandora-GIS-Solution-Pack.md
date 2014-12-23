# Islandora GIS Solution Pack

The Islandora GIS Solution Pack was developed locally at the Lafayette College Libraries for two projects within the digital humanities for which features necessitating geospatial visualization functionality were scoped.  Currently under active development, it offers two separate Drupal Modules:

* islandora_gis
* islandora_gis_geoserver

## Islandora GIS Module (islandora_gis)

### Content Models

As specified within design specifications released to the Islandora community, the Content Models structured for the management of geospatial data sets within the Islandora ecosystem are contained within this Module.  Currently, only the "simple" Content Model (i. e. the CM implemented for managing compressed Esri Shapefiles) has been used extensively within the staging environment for project development within the Lafayette College Libraries.

#### Datastreams and Derivative Generation

Currently, the following tools are leveraged in order to derive geospatial data sets within formats alternative to Esri Shapefiles upon the ingestion of Objects:

* ogrtools
* topojson

##### ogrtools

These provide one with a command-line interface through which one can generate GML and KML Documents, along with GeoJSON Objects, using any given Shapefile (typically compressed as a zip archive).

##### topojson

While the current release of OpenLayers integrated by the Drupal community does not provide any support for the parsing of TopoJSON Objects, the topojson package offered by the Node.js Package Manager (npm) provides for one the ability to derive from Shapefiles GeoJSON Objects with more granular control over the quality of the GeoJSON Object being generated (in our case, it was necessary to simply and quantize geospatial vector data sets using certain parameters; if this were overlooked, the data served from Datastreams into the OpenLayers JavaScript widget introduced significant performance issues for the client's browser).

Ideally, once OpenLayers 3 has been successfully integrated into the Drupal Modules exposing the OpenLayers functionality to the Drupal API's, generating only TopoJSON Objects should deprecate any legacy support for GeoJSON Objects (as they are much smaller in size).

### FGDC Transformation (using a component of the GeoHydra Project)

### Islandora integration

## Islandora GIS GeoServer Module (islandora_gis_geoserver)

### Cartaro and GeoServer integration