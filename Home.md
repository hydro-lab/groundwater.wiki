# Data and Methods
## Precipitation
### Ground-based Stations  
- Department of Water and Sanitation [Hydrological Services Division](https://duq.box.com/s/ph6zi2r3zfp88wlh8oyphnxhyun84ux6)  
- [NOAA National Centers for Environmental Information](https://www.ncdc.noaa.gov/), look at Climate Data Online (CDO)
### Thiessen Polygon Method in QGIS
Begin with weather station sites as .kmz file (from Google Earth)
1. Open .kmz file with weather station sites and catchment shapefile in QGIS.
2. Select vector > geometry tools > voronoi polygons. Select .kmz file as input layer. Adjust buffer region to cover your area of interest. Save as temporary file, then run.
3. Select vector > geoprocessing tools > intersection. Select catchment shapefile as input later and output layer as the polygons created in step 2. Run.
4. Right click on the catchment file and open the attribute table. Click the pencil on the far left, open the field calculator. Change the output field type to decimal and add: $area/1000000.
5. Right click on the intersection file and open the attribute table. Click the pencil on the far left, open the field calculator. Change the output field type to decimal and add: $area/1000000. The far right column is your results. You can export these to an excel or .csv file.
### TRMM and GPM

### GLDAS Reanalysis and Models

## Land Cover Data
### DEM  
- [Earth Explorer](https://earthexplorer.usgs.gov/)
#### QGIS Analysis
- Download the DEM files in .tif format (Geotiff)
- Open the files in the main window of QGIS

To merge the files:
* Click Raster > Miscellaneous > Merge
* Select all the open DEM files for the input file
* Save the merged DEM to a new file for the output file (**do not save to a temporary file**)

For Contour Lines:
* Click Raster > Extraction > Contour
* Change interval between contour lines to 100.00 (you can adjust this as you wish - the smaller the interval the longer it will take to run the extraction)
* Save to a new file for output file

### Land cover
- [SANLC](https://www.environment.gov.za/projectsprogrammes/egis_landcover_datasets)  
- Data from Max with Google Earth Engine
### SCS Curve Number  
Based on the land cover, we need to determine the curve number appropriate to the area.  
- [TR-55](https://www.nrcs.usda.gov/Internet/FSE_DOCUMENTS/stelprdb1044171.pdf)  

## Hydrologic Model
[HEC-HMS](https://www.hec.usace.army.mil/software/hec-hms/)

## Groundwater Data
Groundwater data have been collected pursuant to a regulation that requires all drillers to submit the borehole log.  These data have been collected through the Southern African Development Community Groundwater Management Institute (SADC-GMI):
[https://sadc-gip.org/maps/](https://sadc-gip.org/maps/)

## GRACE and GRACE-FO

