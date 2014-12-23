# GeoServer

GeoServer is a Java application which complies with the Open Geospatial Consortium's specifications for the following web geographic information services:

* Web Coverage Service 1.0
* Web Map Service 1.1.1
* Web Feature Service 1.0

As such, it provides for client applications the ability to leverage query and RESTful endpoints in order to provide for end users geospatial visualization features.

## Installing, Configuring, and Deploying GeoServer

### System Resource Constraints

GeoServer requires a separate web application (GeoWebCache) in order to serve geospatial data sets to clients without incurring significant costs regarding server performance.  A consequence of this is such that the common value set for the maximum number of i-nodes for a given volume mounted within a *NIX environment can easily be exceeded.

Fortunately, a fork of the GeoServer web application has been established by [rskelly] and is located within the following GitHub repository: [].  This fork utilizes SQLite databases (rather than the file system itself) in order to seed the tiles cached by the GeoWebCache.