# Overview
This layer represents the buildings present in the area you wish to model. This layer is a polygon type GIS vector dataset. 

## File Name
Buildings.extension (.shp, .shx, etc.)

## Attribute Table

|Attribute Name|Input Type|Input Length|Description|
|--------------|----------|------------|-----------|
|TYPE|String (text)|20 characters long|Each object should have this set to ‘BLDG’|
|Usage|String (text)|1 character long|‘O’ if the building is primarily a workspace, ‘R’ if the building is primarily residential|
|Scale|String (text)|1 character long|TBD|