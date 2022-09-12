
* September 12, 2022:  Thanks to user feedback issues with incorrect links to GEE source code are fixed.  We now directly link to the GEE git repositories.

* September 12, 2022:  All code now outputs parameters as floating point rasters in original units rather than scaling by 1000.  

* July 22, 2022: Code updated to exported images have projection of first input image found.

* June 1, 2022:  Code has been updated to use Landsat 8 collection 2 and Sentinel 2 Harmonized collections.  The latter addresses issue of offset now present after January 18, 2022 in the original Sentinel 2 surface reflectance collection.  

* March 4, 2022: We are gradually updating code to use Landsat 8 collection 2.  At present GEE code using Javascript API is verified as updated.  The python code base will be updated soon.  Note that this update has only a small impact on performance due to difference in collection 1 and collection 2 processing. 

* February 12, 2022: Due to a change in the ESA Sentinel 2 Processor the GEE Sentinel 2 Surface Reflectance Data after January 25, 2022 will have small bias ([https://sentinels.copernicus.eu/web/sentinel/technical-guides/sentinel-2-msi/processing-baseline]).  We are waiting to see how GEE updates the collection before adjusting LEAF-Toolbox scale and offset values for this data.  

* February 10, 2022: The LEAF functions for product generation have been ported to encapsulated GEE Javascript functions you can call from your own GEE code: [https://github.com/rfernand387/LEAF-Toolbox/tree/master/Source-js].  

* January 1, 2022: A version of the SL2P algorithm modified to account for clumping (SL2P-CCRS) is now available for use with LEAF-Toolbox.  Contact richard.fernandes@canada.ca for the required parameter files as we have not completed validation.  

