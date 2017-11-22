# Introduction
The CPG_CityScope_GAMA pedestrian simulation currently relies on GIS (Geographic Information System) data. In order to successfully run the CPG_CityScope_GAMA on an area of interest, it is necessary to properly gather and format the relevant GIS data. The following should provide a detailed documentation on how to gather and label the five GIS data layers required to successfully run the CPG_CityScope_GAMA simulation on any real world area of your choice. 

**GIS Editor**: We recommend using QGIS software (see http://www.qgis.org/en/site/) to manipulate your GIS data

**GIS Data**: For detailled GIS data http://download.geofabrik.de/

# Basic GIS Layer Structure
In order to create a GIS Map compatible with the CPG_CityScope_GAMA simulation, you will need 5 GIS data ‘layers’. 

|File Type|Definition|
|---------|----------|
|layer.shp|The main shapefile containing the actual geometry of the layer|
|layer.shx|A file containing the positional index of each shape in the main shapefile|
|layer.dbf|A file containing the attribute table for each shape in the main shapefile|
|_layer.prj_|A file containing coordinate system and projection format for the main shapefile|
|_layer.cpg_|A file containing the character encoding for the .dbf file|

* [**Multiple application domains :**](#multiple-application-domains) Use GAMA for whatever application domain you want.

