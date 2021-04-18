# PyDeCE
PyDECE is a python tool for modeling dense PDCs generated either by column collapse or sustained fountaining over linear vents. This is a Python implementation of a granular mass flow model (Iverson and Denlinger, 2001) wherein a 2-component flow having high particle concentrations moves downslope from the source due to the effect of gravity. The flow motion is resisted by basal and interparticle friction, and viscous forces within the fluid. The script also uses a variable basal friction model adopted from Jop et al. (2006). PDCs formed by two different styles of initiation can be modeled. 1) Impulsive column collapse – the model takes in the height of the column when it collapses. 2) Sustained fountaining – A constant fountaining height and fountaining duration needs to be specified.

## Usage
`python pydece2D.py --config CONFIG_FILE_NAME --type INITIATION_TYPE [--ht HEIGHT_OF_COLUMN] [--infux FOUNTAIN_DURATION] [--pfp INITIAL_PORE_PRESSURE]`

### Example

**Collapse initiation**

`python pydece2D.py --config PDCevent.ini --type collapse --ht 1000 --pfp 0.90`

**Fountain initiation**

`python pydece2D.py --config PDCevent.ini --type fountain --ht 50 --influx 100 --pfp 0.90`

### Arguments

`--config`

Name of the config file (not absolute path) containing values for all the model variables. See [PDCevent.ini](https://github.com/iganache/PyDeCe/blob/main/PDCevent.ini) for template. The config file must be stored in the same directory as the python script. The config file name is used as the name of the output parent directory under which all the model generated output files are stored.


`--type`

PDC initiation type. Accepted values are ‘collpase’ or ‘fountain’


### Optional arguments 

`-- ht`

Column height for impulsive column collapse initiation or fountain height for sustained fountaining initiation (meters).


`--influx`

Duration of fountaining (seconds). This is only needed for the fountaining case; however, specifying this argument for column collapse simulations will not result in an error.

`--pfp`

Initial pore fluid pressure pressure to basal normal stress.


The optional argument inputs override the config file inputs. This argument override feature is useful for running simulations in parallel.

### Input config file


|    Section    | Key | Descripion |
| :---         |     :---      |  :---  |
| **Path**  | path  | Absolute path to directory where all results will be stored in a newly created directory |
| **DEM** | dem_tiff  | Absolute path to the geotiff file of the Digital Elevation Model to use. All output geotiff files will be created using the spatial reference of this tiff file  |
| **Simulation_params**  | total_time  | Simulation duration (seconds) |
|  | influx_time  | Fountaining duration (seconds)|
|  | num_vents  | Total number of vents / fissures (only relevant for fountaining eruption)  |
|  | num_frames  | Number of snapshots to be stored in the movie outputs  |
|   | cstable | CFL criteria value  |
|  | maxstep | Maximum time step (seconds)  |
|  | minstep | Minimum time step (seconds) |
|  | order | Godunov scheme order (currently only uses a 1st order scheme)  |
| **Physical_params** | gravity  | Accelration due to gravity |
|  | mu  | Viscosity of the fluid phase (Pas) |
|   | d50  | Median grain size (meters) |
|   | phi  | Volume fraction of solids  |
|   | rhof  | Density of the fluid phase (kg/cu.m) |
|   | rhos  | Density of the solid phase (kg/cu.m) |
| **PorePressure_params** | lambda  | Initial pore fluid pressure to basal normal stress ratio  |
|  | diffusivity  | Pore pressure diffusivity (sq. m/s)  |
|  | lambda_min  | Minimum value below which the pore pressure will not be allowed to diffuse  |
| **Flow_params**  | height  |Column height or fountain height (meters) |
|   | centerXgeo  |X coordinate or longitude of all the vent / fissure pixels; should be in the same spatial reference frame and coordinate system as the input DEM |
|   | centerYgeo  | Y coordinate or latitude of all the vent / fissure pixels; should be in the same spatial reference frame and coordinate system as the input DEM |
|   | velocity  | Initial flow velocity; typically, zero (m/s) |
|   | direction  | Initial direction of flow; use only if using a non-zero initial velocity (degrees) |