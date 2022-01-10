
#'''Upload a new regression algorithm.'''
Regression algorithms can be uploaded as GEE assets and then specified in the LEAF-TOOLBOX script.  For each image collection, algorithms are specified using 2 global feature collections corresponding to a parameter and index file and four feature collections for each variable.  Each feature collection corresponds to an uploaded CSV file produced using external software (currently only the export of MATLAB networks from the CCRS SL2P Matlab processor are supported but there are plans to allow for upload of any regression defined using a TensorFlow shallow network object).  The following steps must be performed.
#For each regression algorithm produce a CSV file with one line specifying a two layer shallow neural network with (currently) tansig first layer and linear second layer nodes.  This can be done by manually transcribing a network produced in any software OR using a network produced using the CCRS SL2P Matlab processor (https://github.com/cmacdou/GEE_SL2P)
#Make a CSV file for the network parameter file that maps uploaded network IDs to partition numbers.  (see for example 'users/hemitshah/Parameter_file_2')
#Make a CSV file for each algorithm that specifies the domain of the network as a list of coded values that defines valid hypercubes of input reflectance bands.  The code corresponds to a positive integer where each digit corresponds to a corresponding input reflectance band number (e.g. ones corresponds to first band in input list, 10s to second band, ..) and the value of each digit corresponds to a decile of band values within the domain.  This file is atumoatically generated when using output from the CCRS SL2P Matlab processor (https://github.com/cmacdou/GEE_SL2P).
#Upload all CSV files to a GEE folder named after the collection and algorithm using the GEE asset upload function or 'geeup'.
#Modify the SL2P-Toolbox script for the desired collection functions to point to the uploaded assets (e.g. for Landsat 8):
##l8_createFeatureCollection_estimates
##l8_createFeatureCollection_errors
##l8_createFeatureCollection_domain
##l8_createFeatureCollection_range