# Data
Add weather station sites (you'll need to know the coordinates) to google earth and export as .kmz file. 
Have or create a shapefile for the catchment/area of interest in QGIS.

# Method
1. Open .kmz file with weather station sites and catchment shapefile in QGIS. 
2. Select vector > geometry tools > voronoi polygons. Select .kmz file as input layer. Adjust buffer region to cover your area of interest. Save as temporary file, then run.
3. Select vector > geoprocessing tools > intersection. Select catchment shapefile as input later and output layer as the polygons created in step 2. Run.
4. Right click on the catchment file and open the attribute table. Click the pencil on the far left, open the field calculator. Change the output field type to decimal and add: $area/1000000.
5. Right click on the intersection file and open the attribute table. Click the pencil on the far left, open the field calculator. Change the output field type to decimal and add: $area/1000000. The far right column is your results. You can export these to an excel or .csv file.
