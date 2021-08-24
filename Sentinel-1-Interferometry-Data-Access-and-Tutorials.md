
### Introduction to SAR and Interferometry 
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
- [Mass Downloading Images Using Python Script](https://www.youtube.com/watch?v=gIkgDbOlqOU)

### Tutorials for Creating Interferograms and Displacement Maps
- [Creating an Interferogram Using Sentinel-1 Toolbox](https://asf.alaska.edu/how-to/data-recipes/create-an-interferogram-using-esas-sentinel-1-toolbox/)
- [How to Phase Unwrap an Interferogram](https://asf.alaska.edu/how-to/data-recipes/phase-unwrap-an-interferogram/)
- [Creating a Deformation Map from an Unwrapped Interferogram](https://asf.alaska.edu/how-to/data-recipes/interpreting-an-unwrapped-interferogram-creating-a-deformation-map/)
- [How to Download Sentinel-1 InSAR Time-series Data](https://www.youtube.com/watch?v=M8GRcQL5N1M)
- [RUS Webinar Land Subsidence mapping with Sentinel-1](https://www.youtube.com/watch?v=w6ilV74r2RQ)
- [RUS Demo Land Subsidence using Sentinel-1](https://www.youtube.com/watch?v=9__baWNmoJQ)
- [YouTube: Sentinel-1 displacements map in SNAP](https://www.youtube.com/watch?v=kaZLp8JGlXc)
- [TOPS Interferometry Tutorial Step by Step Guide](http://step.esa.int/docs/tutorials/S1TBX%20TOPSAR%20Interferometry%20with%20Sentinel-1%20Tutorial_v2.pdf)

### Methods 
#### Creating Interferograms and Deformation Maps in SNAP 
- Upload master (earlier date) and slave (later date) images downloaded from ASF Vertex into SNAP
- S-1 TOPS Coregistration (if planning to merge, complete step for IW1, IW2 and IW3 subswaths) 
- Interferogram Formation (if planning to merge, complete step for IW1, IW2 and IW3 subswaths) 
- S-1 TOPS Deburst (if planning to merge, complete step for IW1, IW2 and IW3 subswaths) 
- *S-1 TOPS Merge if necessary 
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
