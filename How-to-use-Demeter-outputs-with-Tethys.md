[Demeter](https://github.com/IMMM-SFA/demeter) is a land-use and land-cover disaggregation and change detection model.
Demeter results are irrigated cropland areas for each type of crops (12 crops , no biomass) in the fraction of a 0.5 degree grid cell by different years.

In Tethys, the data of irrigated cropland areas is from GMIA (2005) or HYDE (1900-2000) in [harmonized_inputs](https://github.com/JGCRI/tethys/tree/master/example/Input/harmonized_inputs) according to the simulation years of GCAM.
The GMIA or HYDE data does not separate the irrigated area of each grid cell by crop types. Thus, Tethys downscales the water demand of irrigation according to irrigated area of all crops.

By utilizing the outputs from Demeter, Tethys is able to downscale the water demand of irrigation by different crop types.
To perform this function in Tethys, two steps required:
1. Prepare the folder contains Demeter outputs

2. Add two settings in [Project] section in the configuration file e.g. [config.ini](https://github.com/JGCRI/tethys/blob/Update_For_Demeter/example/config.ini)
 * _UseDemeter = 1  # Default is 0, if use data of irrigated area for each type of crop from Demeter, = 1_
 * _DemeterOutputFolder = D:/JGCRI/Demeter_Tethys/test_run_ssp1-rcp6p0  # Folder contains Demeter outputs in the fraction of a 0.5 degree grid cell_
