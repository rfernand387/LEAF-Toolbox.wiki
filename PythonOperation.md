This section describes how you can run LEAF-Toolbox using python to process sampled pixels from a collection of GIS polygons.

1. Create list of feature collections to sample in GEE

Make polygons for sites in a GIS with unique IDs.
Add a 'system:time_start' column with a default date the polygon is valid from (e.g. the first in situ sampling date)
Export as shape file and upload as a GEE feature collection
Make the collection readable and copy the asset ID
Repeat if you have more collections

2. Download and install LEAF-Toolbox

Download LEAF from https://github.com/rfernand387/LEAF-Toolbox

Unzip 

Start Anaconda

Create a new environment if need be with the following packages: earthengine-api, tqdm, pandas, matplotlib, jupyter lab

change directory to local director corresponding to /LEAF-Toolbox/blob/master/Source-Python/production

start jupyter lab

Open the LEAF-Toolbox-SItes.ipynb notebook

4. Modify block 6 of the notebook with ee assit IDs for feature collections to sample
5. Configure and run LEAF for each parameter - this will result in a list with a dictionary per assetID, the dictionary will have attached to it a pandas data frame with the name of the SL2P version .  Each dictionary will also be saved as a ,pkl file.  Each row of the dataframe corresponds to one sampled pixel on one date.
6. Parse the results - an example displaying time series is provided.
 