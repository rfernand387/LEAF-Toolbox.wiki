1.  Why LEAF?

LEAF stands for Landscape Evolution and Forecasting.  The toolbox was designed to meet the need to provide information on land surface condition as it changes in TIME and SPACE.  At present the spatial component is served by using Google Earth Engine in combination within analysis ready satellite data products to allow for global mapping at variable resolution limited mainly by the physics of the mapping algorithms.   The temporal component is not well developed mainly due to software design limitations: there is no data structure within google earth engine to allow for scalable time series analysis. Until then users can make use of LEAF output with their own time series analysis tools.

2.  Is LEAF the same as the ESA SNAP implementation of the Simplified Level 2 Prototype Processor (SL2P) for Sentinel 2 and Landsat data?


No.  LEAF implements the SL2P algorithm as defined in Weiss and Baret, 2016 exactly (code available on request).
The SNAP 'Biophysical Processor' had an incorrect implementation of the sampling used to define the calibration database (code available upon request).
The error results in a bias towards low leaf area index canopies in the database and will tend to underestimate LAI for dense canopies.
The error also results in excessive invalid retrievals since the calibration database does not simulate these canopies.

3.  Has LEAF toolbox prediction algorithms been validated?

Yes.  The publications cited in the references all use the same neural networks as LEAF and not the SNAP Biophysical processor.  

4.  Can I have access to the prediction algorithms for my own software?

Yes.  They are coded as GEE assets.

5.  In what sense is LEAF free and open?

LEAF is distributed under MIT license to control liability and attribution. 
LEAF uses Google Earth Engine.  Currently Google Earth Engine open for most use and free for most non-profit use.
You must comply with  [the terms of use of Google Earth Engine](https://earthengine.google.com/terms/ ).


6.  How do I attribute use of leaf?

Fernandes, R. et al., 2021, "LEAF Toolbox", Canada Centre for Remote Sensing, https://github.com/rfernand387/LEAF-Toolbox/wiki, DOI: 10.5281/zenodo.4321298. (full list of names in footer!)


If you specifically derived products using the SL2P algorithm (the default currently) cite [Weiss and Baret, 2016](https://step.esa.int/docs/extra/ATBD_S2ToolBox_L2B_V1.1.pdf)


Additionally cite the data providers for the input data: [Sentinel 2] https://sentinels.copernicus.eu/documents/247904/690755/Sentinel_Data_Legal_Notice), [Landsat](https://www.usgs.gov/centers/eros/data-citation).
