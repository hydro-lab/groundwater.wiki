
### Introduction to Interferometric Synthetic Aperture Radar (InSAR)
- [USGS Overview of InSAR](https://www.usgs.gov/centers/ca-water-ls/science/interferometric-synthetic-aperture-radar-insar?qt-science_center_objects=0#qt-science_center_objects)
- [USGS InSAR Fact Sheet](https://pubs.usgs.gov/fs/fs-051-00/pdf/fs-051-00.pdf)
- [NASA Overview of SAR](https://nisar.jpl.nasa.gov/mission/get-to-know-sar/overview/) 
- [NASA Data Made Easy Getting Started with SAR](https://earthdata.nasa.gov/learn/articles/getting-started-with-sar)
- [European Space Agency Sentinel-1 User Guide Overview of Interferometry](https://sentinel.esa.int/web/sentinel/user-guides/sentinel-1-sar/product-overview/interferometry)
- [European Space Agency InSAR Principles Guidelines for SAR Interferometry Processing and Interpretation](http://www.esa.int/About_Us/ESA_Publications/InSAR_Principles_Guidelines_for_SAR_Interferometry_Processing_and_Interpretation_br_ESA_TM-19)
- [Intro to Mapping Displacement and Subsidence Using InSAR](https://www.youtube.com/watch?v=x9njQKgm388)

### Data Access  
- [ASF Vertex](https://search.asf.alaska.edu/#/)
- [Getting Started with SAR](https://asf.alaska.edu/how-to/get-started/#daac_data)

### Tutorials for Creating Interferograms and Displacement Maps
- [Creating an Interferogram Using Sentinel-1 Toolbox](https://asf.alaska.edu/how-to/data-recipes/create-an-interferogram-using-esas-sentinel-1-toolbox/)
- [How to Phase Unwrap an Interferogram](https://asf.alaska.edu/how-to/data-recipes/phase-unwrap-an-interferogram/)
- [Creating a Deformation Map from an Unwrapped Interferogram](https://asf.alaska.edu/how-to/data-recipes/interpreting-an-unwrapped-interferogram-creating-a-deformation-map/)
- [How to Download Sentinel-1 InSAR Time-series Data](https://www.youtube.com/watch?v=M8GRcQL5N1M)
- [RUS Webinar Land Subsidence mapping with Sentinel-1](https://www.youtube.com/watch?v=w6ilV74r2RQ)
- [RUS Demo Land Subsidence using Sentinel-1](https://www.youtube.com/watch?v=9__baWNmoJQ)
- [YouTube: Sentinel-1 displacements map in SNAP](https://www.youtube.com/watch?v=kaZLp8JGlXc)
- [TOPS Interferometry Tutorial Step by Step Guide](http://step.esa.int/docs/tutorials/S1TBX%20TOPSAR%20Interferometry%20with%20Sentinel-1%20Tutorial_v2.pdf)

### Downloading Images using Alaska Satellite Facility (ASF) Vertex tool
- [Mass Downloading Images Using Python Script](https://www.youtube.com/watch?v=gIkgDbOlqOU)

### Generating Interferograms using Sentinel-1 SNAP software 
- ***Not the best technique for time-series analysis (intense and long processing)
- Open products downloaded from ASF Vertex using "Open Product" button in SNAP
- TOPSAR Split 
- Apply Orbit Files 
- Back geocoding 
- Enhanced Spectral Diversity
- Interferogram 
- TOPSAR Deburst 
- Topographic Phase Removal 
- Multilooking 
- Goldstein Phase Filter
- Snaphu Export 
- Unwrap in Snaphu
- Snaphu Import
- Phase to Displacement 
- Range-Doppler Terrain Correction (complete for both unwrapped interferogram and displacement map) 
- Create Stack (include unwrapped interferogram and displacement map) 
- Mask out areas of low coherence 
- Adjust color scheme of masked displacement as needed

### Generating Interferograms using Alaska Satellite Facility (ASF) HyP3 Tool
- Create or login to ASF Vertex account [ASF Vertex](https://search.asf.alaska.edu/#/)
- To compare multiple slave images to one master image (i.e. comparing 01/01/2016 to 01/08/2016, 01/16/2016 and 01/24/16) use the Baseline tool
- To generate a time-series of interferograms (as needed for monitoring subsidence) use the SBAS tool
- Add selected pairs to the On-Demand queue and select InSAR GAMMA 
- Go to the On-Demand queue and submit jobs
- Review the status of products under the Submitted Jobs tab (products are available for 14 days) 
- Products are zip files that contain wrapped and unwrapped interferograms, as well as vertical displacement maps and other bands 
- For more information on how interferograms are processed in HyP3, visit the [InSAR product guide](https://hyp3-docs.asf.alaska.edu/guides/insar_product_guide/) or either of the InSAR GAMMA explanations [1](https://hyp3.asf.alaska.edu/about) or [2](https://hyp3-examples.s3-us-west-2.amazonaws.com/InSAR_GAMMA/sample_metadata/S1AA_20190704T135158_20190716T135159_VVP012_INT80_G_ueF_8745.README.pdf)
- For more information on how to use HyP3's InSAR On Demand tool, click [here](https://storymaps.arcgis.com/stories/68a8a3253900411185ae9eb6bb5283d3) 
- Click [here](https://gitter.im/ASFHyP3/community#) to ask a question or get help from the ASF team 

### Persistent Scatterer Interferometry (StaMPS) 
- One technique for time series analysis 
- [SNAP2StaMPS: Data preparation for StaMPS PSI processing with SNAP](https://rus-copernicus.eu/portal/wp-content/uploads/library/education/training/HAZA09_SNAP2StaMPS_MexicoCity_Tutorial.pdf)
- [StaMPS/MTI Manual](https://homepages.see.leeds.ac.uk/~earahoo/stamps/StaMPS_Manual_v4.1b1.pdf) 

### Miami InSAR time-series software in Python (MintPy)
- Another technique for time series analysis 

- If you pre-process interferograms using HyP3 and then follow the HyP3 -> MintPy workflow, you will not be able to look at results in GIS softwares or Google Earth. This is because HyP3 generates interferograms in UTM coordinate systems, which the save_qgis.py and save_kmz.py scripts from MintPy are unable to read. Therefore, you must reproject the HyP3 images before processing them through MintPy using QGIS if you only have a few images or gdalwarp if you have many. 
- [GDALwarp Documentation](https://gdal.org/programs/gdalwarp.html)
- [Reprojecting with GDALwarp Tutorial](https://www.youtube.com/watch?v=j9iB27RWOTg)
- [Reproject, resample and clip raster data with GDAL in Python](https://www.youtube.com/watch?v=1jHhQKJOQ5M)