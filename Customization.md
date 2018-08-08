Any customoization of the orginal CityScope Volpe is more than welcome. 

This model [Custom Model](https://github.com/CityScope/CS_Simulation_GAMA/blob/master/CS_CityScope_GAMA/models/CityScope_Custom_Template.gaml) gives you the possibility to inherits from the initial model and to populate it with any new species of your choice. 

# Here is the different step in order to run your custom species on top of the original model
 ## Import the orginal model. This will give tou access to all the feature of the original model
`````
import "CityScope_main.gaml"
`````

## Create your custom species. In this case a very simple species with a moving skills that wanders all over the world and that is displayed in red.
`````
species CustomSpecies skills:[moving]{
	reflex move{
		do wander;
	}
	aspect base{
		draw circle(10#m) color:#red;
	}
}
`````


