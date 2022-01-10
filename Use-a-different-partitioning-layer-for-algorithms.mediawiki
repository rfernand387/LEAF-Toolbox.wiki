Different regression algorithms can be applied to different values within a partition layer.  The partition layer defined using a user provided GEE image collection that codes unsigned integer values.   The default partition layer corresponds to an image produced by a mosaic of the North American Land Cover Monitoring System (NALCMS) Land Cover for 2015 (30m resolution) and, in its absence, the Copernicus Global Land Cover for 2015 (100m resolution) both recoded to the NALCMS legend of classes from 1 to 19 inclusive as well as 0 for "Unclassified".  The following steps are required to modify the partitioning layer.


#Ensure image collections with an unsigned integer band specifying partition number over your ROI is uploaded as an GEE asset.  The coding does not have to match that of the default NALCMS coding and does not need to be contiguous.
#Edit LEAF-TOOLBOX functions that create the partition for each collection such as l8_createImageCollection_partition, s2_createImageCollection_partition etc. so they return an Image Collection with a single image with a single band corresponding to partition numbers.
#Adjust the LEAF-TOOLBOX script for visualization of the partition (to be deprecated to collection specific):
##  app.partitionPalettes = require('users/rfernand387/exports:partitionPalettes');  // point to a colour palette
##  app.partitionMin = ee.Number(0); // enter the minimum partition number
##  app.partitionMax = ee.Number(20); //enter the maximum partition number
#Use the GEE Asset manager to check that the index table that maps regression algorithms to partition numbers provides an mapping for each partition number.  Unmapped partition numbers default to the regression algorithm for partition 0.

