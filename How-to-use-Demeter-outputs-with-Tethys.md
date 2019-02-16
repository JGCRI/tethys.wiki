[Demeter](https://github.com/IMMM-SFA/demeter) is a land-use and land-cover disaggregation and change detection model.
Demeter results are irrigated cropland areas for each type of crops (12 crops , no biomass) in the fraction of a 0.5 degree grid cell by different years.

In Tethys, the data of irrigated cropland areas is originally from GMIA (2005) or HYDE (1900-2000) in [harmonized_inputs](https://github.com/JGCRI/tethys/tree/master/example/Input/harmonized_inputs) according to the simulation years of GCAM.
The GMIA or HYDE data does not separate the irrigated area of each grid cell by crop types. Thus, Tethys downscales the water demand of irrigation according to irrigated area of all crops.

By utilizing the outputs from Demeter, Tethys is able to downscale the water demand of irrigation by different crop types.
To perform this function in Tethys, two steps required:
1. Prepare the folder contains Demeter outputs:
*  _A single csv file for each year whose filename is ended with "\_[yearnumber].csv", e.g. "demeter\_ssp1\-rcp6p0_0p5deg\_2010.csv"_
*  _Each csv contains 67420 rows and several data columns, the following 12 headers representing 12 data columns are required for each file:_
     *  _corn_irr_
     *  _fibercrop_irr_
     *  _foddergrass_irr_
     *  _fodderherb_irr_
     *  _misccrop_irr_
     *  _oilcrop_irr_
     *  _othergrain_irr_
     *  _palmfruit_irr_
     *  _rice_irr_
     *  _root_tuber_irr_
     *  _sugarcrop_irr_
     *  _wheat_irr_

2. Add two settings in [Project] section in the configuration file e.g. [config.ini](https://github.com/JGCRI/tethys/blob/Update_For_Demeter/example/config.ini)
 * _UseDemeter = 1  # Default is 0, if use data of irrigated area for each type of crop from Demeter, = 1_
 * _DemeterOutputFolder = ./Demeter_Tethys/test_run_ssp1-rcp6p0  # Folder contains Demeter outputs in the fraction of a 0.5 degree grid cell_
   
   Tethys will automatically process the data files, the range of years with available Demeter outputs will be compared with the simulation years of GCAM and only the years with available Demeter outputs are downscaled by crop scales.
