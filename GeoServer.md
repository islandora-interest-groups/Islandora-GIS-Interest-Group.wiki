# GeoServer

[GeoServer](http://geoserver.org) is a Java application which complies with the Open Geospatial Consortium's specifications for the following web geographic information services:

* Web Coverage Service 1.0
* Web Map Service 1.1.1
* Web Feature Service 1.0

As such, it provides for client applications the ability to leverage query and RESTful endpoints in order to provide for end users geospatial visualization features.

## Installing, Configuring, and Deploying GeoServer

Please note that the latest releases of GeoServer require that the JRE 1.7 be installed within the environment.

The documentation provided by GeoServer clearly outlines how best to install and deploy the application itself within one's environment:

[[Installing using the] Linux Binary](http://docs.geoserver.org/latest/en/user/installation/linux/binary.html#installation)

### System Resource Constraints

GeoServer requires a separate web application ([GeoWebCache](http://geowebcache.org)) in order to serve geospatial data sets to clients without incurring significant costs regarding server performance.  A consequence of this is such that the maximum number of inodes for a given volume mounted within a *NIX environment can easily be exceeded.  Members of the Lafayette College Libraries unfortunately exceeded 622592 inodes quite easily.

Fortunately, a fork of the GeoServer web application has been established by [rskelly](/rskelly) and is located within the following GitHub repository: [https://github.com/rskelly/geoserver](/rskelly/geoserver).  This fork utilizes SQLite databases (rather than the file system itself) in order to seed the tiles cached by the GeoWebCache.