![Volpe ](https://github.com/CityScope/CS_CityScope_GAMA/blob/master/docs/CityScope_Volpe_setting.png)


<div style="text-align:center"><img src ="https://github.com/gama-platform/gama/wiki/resources/images/CityScope_Volpe_Table.png" width="500"/></div>


The files for each GIS layer can be obtained online either for free or through a purchase. Many online datasets do not provide complete data, so gathering and editing your own might be necessary in order to model the area you are interested in. For detailed information on the file extensions mentioned above, please refer to https://en.wikipedia.org/wiki/Shapefile. 

|File Type|Type|
|---------|----------|
|Buildings.extension (.shp, .shx, etc.)|Polygon|
|Roads.extension (.shp, .shx, etc.)|Line|
|table_bounds.extension (.shp, .shx, etc.)|Polygon|
|Amenities.extension (.shp, .shx, etc.)|Point|
|Bounds.extension (.shp, .shx, etc.)|Polygon|

# Building
|Attribute Name|Input Type|Input Length|Description|
|--------------|----------|------------|-----------|
|Usage|String|‘O’: office, ‘R’: Residential|
|Scale|String| 'S': small, 'M': Medium, 'L': large|
|Category|String| 'Uni': university, 'Shopping': commercial area, 'Restaurant': dining area, 'Night': nightlife, 'Park': communal greenspace, 'HS': high school, 'Cultural': areas of cultural significance
|Floors|int | From 0 to 100|

# Road
The “Roads” layer has an empty attribute table.

# Table Bounds
This layer represents the bounds of the CityMatrix grid inside of the simulation. This layer is a polygon type GIS vector dataset. If you wish to use the CityMatrix grid in your simulation, then choose the specific area you would like to modify using the CityMatrix grid during the simulation. If not, then choose any arbitrary space within the area of interest you have bounded, and draw a single polygon inside.

The “table_bounds” layer has an empty attribute table.

# Amenities
This layer represents lunch/dinner break options for each agent in the simulation. Each point will represent the location of a restaurant, convenience store, or supermarket for example - anywhere someone can sit down and eat. This layer is a point type GIS vector dataset.

|Attribute Name|Input Type|Input Length|Description|
|--------------|----------|------------|-----------|
|Type|String (text)|20 characters long|The type of amenity this is (e.g. ‘restaurant’, ‘pub’, ‘fast food’)|
|Name|String (text)|100 characters long|The name of the amenity (e.g. ‘Saul’s Deli’, ‘In-N-Out Burger’)|
|Usage|String (text)|1 character long|Each object should have this set to 'A'|
|Scale|String (text)|1 character long|TBD|

# Bound 
This layer represents the bounds of the simulation. Agents will not be able to exit this perimeter. This layer is a polygon type GIS vector dataset.

The “Bounds” layer has an empty attribute table.






