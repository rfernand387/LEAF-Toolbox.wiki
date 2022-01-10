#'''Create a GEE feature collection to define the region of interest when using LEAF within the GEE code editor (ROI)'''.  Only one polygon can be processed at a time.
##Create a GEE feature collection of polygons for the ROI by either:
###Drawing and saving closed polygons as a new feature collection OR
###Defining polygon features within mapping software (e.g. Google Earth, GIS packages) and exporting these as ESRI shape files that must then be uploaded into GEE.  
##Examine the collection features in the GEE Asset browser and select a feature number to use for the ROI.
##Load the desired LEAF-Toolbox.
##Import the feature collection as the feature collection named "table" (rename it is need be)
##Edit the first line of the LEAF-Toobox script to set the featureNumber to the desired feature number.
##Run LEAF-Toolbox.