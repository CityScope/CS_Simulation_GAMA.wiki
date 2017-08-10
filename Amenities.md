# Overview
This layer represents lunch/dinner break options for each agent in the simulation. Each point will represent the location of a restaurant, convenience store, or supermarket for example - anywhere someone can sit down and eat. This layer is a point type GIS vector dataset.

## File Name
amenities.extension (.shp, .shx, etc.)

## Attribute Table

|Attribute Name|Input Type|Input Length|Description|
|--------------|----------|------------|-----------|
|osm-id|inteber|10 digits long|TBD|
|amenity|String (text)|20 characters long|The type of amenity this is (e.g. ‘restaurant’, ‘pub’, ‘fast food’)|
|name|String (text)|100 characters long|The name of the amenity (e.g. ‘Saul’s Deli’, ‘In-N-Out Burger’)|
|Usage|String (text)|1 character long|Each object should have this set to 'A'|
|Scale|String (text)|1 character long|TBD|
