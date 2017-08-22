# Overview
This layer represents the buildings present in the area you wish to model. This layer is a polygon type GIS vector dataset. 

## File Name
Buildings.extension (.shp, .shx, etc.)

## Attribute Table

|Attribute Name|Input Type|Input Length|Description|
|--------------|----------|------------|-----------|
|Usage|String|‘O’ if the building is primarily a workspace, ‘R’ if the building is primarily residential|
|Scale|String| 'S': small, 'M': Medium, 'L': large|
|Floors|int | From 0 to 10|