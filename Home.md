# Introduction
The CPG_CityScope_GAMA pedestrian simulation currently relies on GIS (Geographic Information System) data to define the virtual environment in which agents interact. In order to successfully run the CPG_CityScope_GAMA on an area of interest, it is necessary to properly gather and format the relevant GIS data. The following should provide a detailed documentation on how to gather and label the five GIS data layers required to successfully run the CPG_CityScope_GAMA simulation on any real world area of your choice. 

In order to manipulate your GIS data we recommend using QGIS software (see http://www.qgis.org/en/site/).
For detailled GIS data http://download.geofabrik.de/

# Basic GIS Layer Structure
In order to create a GIS Map compatible with the CPG_CityScope_GAMA simulation, you will need five GIS data ‘layers’. The GIS layers required to run the CPG_CityScope_GAMA simulation are vector layers, and will vary between point/line/polygon types. For more information on types of GIS data - specifically the types of vector GIS data - see https://www.gislounge.com/geodatabases-explored-vector-and-raster-data/. Each layer will be comprised of the same common file types and extensions. 

|File Type|Definition|
|---------|----------|
|layer.shp|The main shapefile containing the actual geometry of the layer|
|layer.shx|A file containing the positional index of each shape in the main shapefile|
|layer.dbf|A file containing the attribute table for each shape in the main shapefile|
|_layer.prj_|A file containing coordinate system and projection format for the main shapefile|
|_layer.cpg_|A file containing the character encoding for the .dbf file|

*NOTE: italicized files are not mandatory

For each of the layers described in the following pages, you will need to acquire a shapefile (.shp) along with the mandatory supporting files (.shx and .dbf). Acquiring .prj and .cpg files as well makes the data easier to use, but are not necessary to run the simulation. The name for each of the layers files is provided under the “File name” section in the layers page. The files for each GIS layer can be obtained online either for free or through a purchase. Many online datasets do not provide complete data, so gathering and editing your own might be necessary in order to model the area you are interested in. For detailed information on the file extensions mentioned above, please refer to https://en.wikipedia.org/wiki/Shapefile. 

# Amenities Overview
This layer represents lunch/dinner break options for each agent in the simulation. Each point will represent the location of a restaurant, convenience store, or supermarket for example - anywhere someone can sit down and eat. This layer is a point type GIS vector dataset.

## File Name
amenities.extension (.shp, .shx, etc.)

## Attribute Table

|Attribute Name|Input Type|Input Length|Description|
|--------------|----------|------------|-----------|
|Type|String (text)|20 characters long|The type of amenity this is (e.g. ‘restaurant’, ‘pub’, ‘fast food’)|
|Name|String (text)|100 characters long|The name of the amenity (e.g. ‘Saul’s Deli’, ‘In-N-Out Burger’)|
|Usage|String (text)|1 character long|Each object should have this set to 'A'|
|Scale|String (text)|1 character long|TBD|

# Bound Overview
This layer represents the bounds of the simulation. Agents will not be able to exit this perimeter. This layer is a polygon type GIS vector dataset.

## File Names
Bounds.extension (.shp, .shx, etc.)

## Attribute Table
The “Bounds” layer has an empty attribute table.

# Building Overview
This layer represents the buildings present in the area you wish to model. This layer is a polygon type GIS vector dataset. 

## File Name
Buildings.extension (.shp, .shx, etc.)

## Attribute Table

|Attribute Name|Input Type|Input Length|Description|
|--------------|----------|------------|-----------|
|Usage|String|‘O’: office, ‘R’: Residential|
|Scale|String| 'S': small, 'M': Medium, 'L': large|
|Floors|int | From 0 to 10|
|_Capicity_|int | From 0 to 10|




