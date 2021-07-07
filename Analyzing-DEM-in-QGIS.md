# Data Downloads
Download in GeoTIFF format, which contains pixel values and geographic location.  
Make sure you have QGIS version 3.16.1 with GRASS 7.8.4. Download here: https://qgis.org/en/site/forusers/download.html
The OSGeo4W Network Installer installs the latest long-term release and additional packages (like GRASS). 

# Create Topographic Map 
## Method
1. Open DEM files in QGIS and save as new project. 
2. Merge DEMS (if necessary): Select raster > miscellaneous > merge. Select the desired DEMs as the input layers, save as new file. 
3. Clip the DEM (if needed) to desired area of interest: Select raster > extraction > clip raster by extent. Choose the merged DEM as the input layer. Click the three dots on the right hand side and select "draw on canvas". Use the tool to highlight your area of interest. Save as new file and run.
4. Check the coordinate reference system (CRS) for your clipped DEM by right clicking on the layer and selecting properties. Under information, check the CRS and the unit. You want to work with a CRS with meters as the unit.
5. Re-project the merged DEM to desired CRS (if necessary based on step 3): Select raster > projections > warp (reproject). Choose the merged DEM as the input layer and then select a target CRS by clicking the button next to the dropdown box. A pop up window will appear. Search for WGS 84/ UTM grid system and then select either northern or southern hemisphere (whichever applies to your area of interest). Save as new file and run.
6. Visualize the terrain using hillshade: Select raster > analysis > hillshade. Choose the reprojected DEM as the input layer, save as new file, and run.
7. Extract contour lines: Select raster > extract > contour. Choose the hillshade DEM and run.

# Identify Watersheds
## Method
1. Use the merged, clipped, and reprojected DEM from step 4 above.
2. 

## Compare to Published Watersheds
[kmz](https://duq.box.com/shared/static/ph6zi2r3zfp88wlh8oyphnxhyun84ux6.kmz) file.  