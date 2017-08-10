# Overview
The CPG_CityScope_GAMA pedestrian simulation currently relies on GIS (Geographic Information System) data in order to render the virtual environment in which agents interact. In order to successfully run the CPG_CityScope_GAMA on an area of interest, it is necessary to properly gather and format the relevant GIS data. The following should provide a detailed documentation on how to gather and label the five GIS data layers required to successfully run the CPG_CityScope_GAMA simulation on any real world area of your choice. In order to modify and edit your GIS data we recommend using QGIS software (see http://www.qgis.org/en/site/).

# Basic GIS Layer Structure
In order to create a GIS Map compatible with the CPG_CityScope_GAMA simulation, you will need five GIS data ‘layers’. The GIS layers required to run the CPG_CityScope_GAMA simulation are vector layers, and will vary between point/line/polygon types. For more information on types of GIS data - specifically the types of vector GIS data - see https://www.gislounge.com/geodatabases-explored-vector-and-raster-data/. Each layer will be comprised of the same common file types and extensions. 

File types:

|File Type|Definition|
|---------|----------|
|layer.shp|The main shapefile containing the actual geometry of the layer|
|layer.shx|A file containing the positional index of each shape in the main shapefile|
|layer.dbf|A file containing the attribute table for each shape in the main shapefile|
|layer.prj|A file containing coordinate system and projection format for the main shapefile|
|layer.cpg|A file containing the character encoding for the .dbf file|

*files highlighted red are mandatory




