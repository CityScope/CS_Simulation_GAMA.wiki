The goal of this tutorial is to give the possibility to be familiar with modelling practice by:

1. Installing a programming Software on its personnal computer (30 min)
This part consists in being familiar with the usage of Software for simulation purpose. The different steps are the following one:
* Installing a Software
* Downloading a specific Project and Import it in the Software
* Run the simulation
* See the output of the simulation in a SpreadSheet

2. Analysis and Modify the input of the model 
* Analyse the output of the initial configuration 
* Modify the initial configuration


# Installing a programming Software on Running it on its personnal computer
## Download 
### GAMA
Here is the link to download the compatible version of GAMA (take the GAMA 1.8 Release Candidate 2)

[Mac OS X (Java Embedded)](https://github.com/gama-platform/gama/releases/download/v1.8-rc2/GAMA1.8_RC2_EmbeddedJDK_MacOS.zip)

[Windows 64 Bits (Java Embedded)](https://github.com/gama-platform/gama/releases/download/v1.8-rc2/GAMA1.8_RC2_EmbeddedJDK_Win_64bits.zip)

[Ubuntu (Java Embedded)](https://github.com/gama-platform/gama/releases/download/v1.8-rc2/GAMA1.8_RC2_EmbeddedJDK_Linux_64bits.zip)

### CityScope Project (that will then be imported in GAMA)
 Download this .zip file and unzip it
https://github.com/CityScope/CS_Simulation_GAMA/archive/master.zip
It will create a folder call ````CS_Simulation_GAMA-master````

## Run Gama 
Running GAMA for the first time requires that you launch the application (Gama.app on MacOS X, Gama.exe on Windows, Gama on Linux, located in the folder called Gama once you have unzipped the archive). Other folders and files are present here, but you don't have to care about them for the moment. In case you are unable to launch the application, of if error messages appear, please refer to the installation or troubleshooting instructions.

0. Open Gama
Double click on Gama.app on MacOS X, Gama.exe on Windows, Gama on Linux (on Mac OS X you will have to double click on the Gama.app and click Open (as it's not a native Apple Software)

A pop up window will ask to choose a WorkSpace (e.g Documents/GamaWorkspace) or use the browse button to choose a workspace (this is the folder where will be store your project) then press OK

<div style="text-align:center"><img src ="https://github.com/CityScope/CS_CityScope_GAMA/wiki/resources/installation/0.png" width="500"/></div>


1. Import Gama Project
Right click on User Models->Import->GAMA Project ...

<div style="text-align:center"><img src ="https://github.com/CityScope/CS_CityScope_GAMA/wiki/resources/installation/1.png" width="1000"/></div>

2. Select Project directory
Go to the palce where you have unarchive the project (folder call ````CS_Simulation_GAMA-master````) and choose ````CS_CityScope_GAMA````
<div style="text-align:center"><img src ="https://github.com/CityScope/CS_CityScope_GAMA/wiki/resources/installation/2.png" width="1000"/></div>

3. Go to your GitHub folder and select ```CS_CityScope_GAMA``` directory.

<div style="text-align:center"><img src ="https://github.com/CityScope/CS_CityScope_GAMA/wiki/resources/installation/3.png" width="1000"/></div>

4. Click Finish

<div style="text-align:center"><img src ="https://github.com/CityScope/CS_CityScope_GAMA/wiki/resources/installation/4.png" width="1000"/></div>

5. In User Models you now have a project called CityScope_GAMA, to run the model open ```CityScope_GAMA/models/CityScope_main.gaml``` and Run the experiment ```gameit```
<div style="text-align:center"><img src ="https://github.com/CityScope/CS_CityScope_GAMA/wiki/resources/installation/5_GameIT.png" width="1000"/></div>

6. Run the simulation by clicking on play

<div style="text-align:center"><img src ="https://github.com/CityScope/CS_CityScope_GAMA/wiki/resources/installation/6_GameIT.png" width="1000"/></div>

7. Read the results file
After 1500 iterations a file called mobility.csv is created in the folder results 

<div style="text-align:center"><img src ="https://github.com/CityScope/CS_CityScope_GAMA/wiki/resources/installation/results.png" width="1000"/></div> 

# Modify the input of the model for a specific configuration using SpreadSheet (.csv)