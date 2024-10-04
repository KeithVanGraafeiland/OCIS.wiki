# Welcome to the OCIS wiki!  
This wiki is intended to track the various processing steps and data involved with my portion of the OCIS project. 

## Stage 1 - Hexbin data processing (raster version).
1. Create H3 hexbins at resolution scales 0-6.
2. Populating the hexbins using raster data.  To do this we will use zonal statistics as table (arcpy) and compute the min, max, and mean values.  Other values to add will be considered after the first round of data processing.
3. Create a postsql enterprise database
4. Relate the analysis results back to the source hexbins
5. create example summary plots

## Raster data for processing:
### Climate - CMIP6 (NOAA)
* Dissolved Inorganic Carbon
* Dissolved Oxygen
* Ocean Heat Content 200m
* Ocean Heat Content 300m
* Ocean Heat Content 700m
* pH
* Primary Production
* Sea Ice Concentration
* Sea Surface Salinity
* Sea Surface Temperature
* Sea Water Bottom Salinity
* Sea Water Bottom Temperature
* Sea Water Salinity
* Sea Water Temperature
### Human Use
* Global Fishing Watch - Annual Fishing Intensity (2020)
* World Bank - Global Shipping Traffic
* World Bank - Shipping Traffic


