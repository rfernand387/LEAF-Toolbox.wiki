=Welcome to the LEAF-Toolbox wiki!=
![](https://github.com/rfernand387/LEAF-Toolbox/blob/master/Documents/Presentations/Picture1.png)
Richard Fernandes,
Canada Centre for Remote Sensing,
Government of Canada 

==To Run LEAF==
#Earth Engine: https://code.earthengine.google.com/7c9d2d3d0f0e907e8522db90f8c7b016
#Chrome Browser: https://rfernand387.users.earthengine.app/view/leaf-toolbox

==Abstract==

The LEAF-Toolbox is a Google Earth Engine application that produces Level 2 Vegetation Biophysical Products with associated uncertainty estimates from analysis ready medium (20m-30m) resolution satellite imagery. 

The products include: 

#Surface Reflectance
#Black-Sky Shortwave Albedo
#Fraction of Absorbed Photosynthetically Active Radation
#Fraction Canopy Cover
#Leaf Area Index
#Canopy Chlorophyll Content
#Canopy Water Content
#Directional Area Scattering Factor and Land Cover.

The input data currently includes Google Earth Engine (GEE)Collections for Landsat 5 Thematic Mapper, Landsat 7 Enhanced Thematic Mapper Plus, Landsat 8 Operational Linear Imager and Sentinel 2A and 2B Multispectral Instrument surface reflectance including user defined collections.  Land cover consists of the North American Land Cover 2015 (30m) from the North American Land Cover Monitoring System and the Dynamic Land Cover Map for 2015 (100m) from Copernicus Global Land Service outside North America.

Regression algorithms are applied to produce estimates of biophysical parameter maps given data from the selected collection together with land cover .  Individual products or composites of either inputs or outputs can be visualized or exported to a Google Drive.  Both the regression algorithms and region of interest can be modified by the user prior to execution of the Toolbox.

LEAF is open source software originally released under the Government of Canada's [[Open Government License| https://open.canada.ca/en/open-government-licence-canada]]

LEAF-Toolbox Project, 2020, "LEAF Toolbox", Canada Centre for Remote Sensing, https://github.com/rfernand387/LEAF-Toolbox/wiki, DOI: 10.5281/zenodo.4321298.
 
