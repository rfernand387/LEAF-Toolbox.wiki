**Welcome to the LEAF-Toolbox wiki!**

**Richard Fernandes**

**Canada Centre for Remote Sensing**
**Government of Canada**

Abstract

The LEAF-Toolbox is a Google Earth Engine application that produces Level 2 Vegetation Biophysical Products with associated uncertainty estimates from analysis ready medium (20m-30m) resolution satellite imagery.  The products include: Black-Sky Shortwave Albedo, Fraction of Absorbed Photosynthetically Active Radation, Fraction Canopy Cover, Leaf Area Index, Canopy Chlorophyll Content, Canopy Water Content, Directional Area Scattering Factor.  The input data currently includes Google Earth Engine (GEE)Collections for Landsat 5 Thematic Mapper, Landsat 7 Enhanced Thematic Mapper Plus, Landsat 8 Operational Linear Imager and Sentinel 2A and 2B Multispectral Instrument surface reflectance including user defined collections.  Regression algorithms are applied to produce estimates of physical quantities given data from the selected collection together with land cover products in Google Earth Engine.  Individual products or composites of either inputs or outputs can be visualized or exported to a Google Drive.  Both the regression algorithms and region of interest can be modified by the user prior to execution of the Toolbox.

Introduction

Intergovernmental (e.g. Global Climate Observing System, GCOS) and science(e.g. the Landsat Science Team, the Sentinel SEN4SCI expert group, the Copernicus Global Land Service) panels have identified the need for systematic global mapping of Essential Climate Variables and Essential Biodiversity Variables related to vegetation quantity and status.  Free and open systematically acquired and processed medium resolution satellite data records, including sensors on the Landsat and Sentinel 2 satellites, have been identified by these panels as having potential for meeting user requirements for some of these variables (Table 1).  Free and open archives of these data are available from Governmental and third party entities.  However, the volume of the data is such that search, processing, visualization and exporting of the input data and derived products is currently performed either using static queries (i.e. data products archived on servers) or applications executing on local processors with prerequisites of input data, standardized algorithms and computational resources.  In essence, the satellite data records are free and open but the products required by users are only free and open if they have already been processed by an entity willing to disseminate them.  At present, there is no such global archive of free and open vegetation products with the exception of land cover.  

The goal of the Landscape Evolution and Forecasting (LEAF) Toolbox is to provide users with free and open vegetation products that potentially satisfy user requirements conditional on available analysis ready satellite data and on the performance of algorithms provided by the user.  Given these constraints, LEAF ensures transparent replicable products that can be either visualized or exported on demand using any web enabled (desktop, mobile, hand held) computer with the constraint that all input data and algorithms are stored and applied within the Google Earth Engine (GEE) server.  This constraint relies on the free, open and adequate capacity of GEE to archive and process data to the satisfaction of users.  While GEE is owned and operated by a corporation it is currently the only platform capable of meeting the LEAF Toolbox system design goals (Fernandes, xx).  In anticipation of user concerns for portability much of the functionality of LEAF has also been implemented using open source Python code as a client application that only uses GEE servers for input data.  This latter solution is outside the scope of this WIKI as it does not currently satisfy user interface requirements of the LEAF system design.

The scope of LEAF is limited to the implementation of a query, processing, visualisation and exporting solution capable of meeting GOCS and other user requirements for mapping vegetation.  LEAF can only process analysis ready Level 2 (surface reflectance) collections on GEE.  A facility for producing and uploading such collections from Level 1 data has been produced in the event the corresponding Level 2 data is not available (e.g. Sentinel 2 prior to December 2018) or the Level 2 processor is not adequate (e.g. both Landsat and Sentinel 2 processors for complex terrain or large solar zenith angles). The thematic uncertainty of products , including quality masks such as cloud free status or land cover, are beyond the scope of LEAF.  Additionally, LEAF is limited in forecasting to the provision of a single rule per pixel temporal composite based on data from a contiguous time period.  The potential for linking LEAF with tools that can forecast the required input data from analysis ready data on GEE is being explored and will be implemented in the near future.

The scope of this WIKI is to document the LEAF-Toolbox in terms of its general design philosophy and requirements, its user interface, its code implementation, its known features and limitations, and its revision history.  Readers interested in the planned LEAF Toolbox system design should refer to Fernandes, 2020.  The current implementation of the Toolbox differs somewhat from this design given the constraints of GEE and the expertise of the development team.

Most importantly, LEAF is open source software released under the Government of Canada's Open Science directive as being completely free and open to cite, use, modify or distribute for any scientific purpose.  We only ask the users cite the contributors to the software as:

LEAF-Toolbox Project, 2020, "LEAF Toolbox", originated by Richard Fernandes, Canada Centre for Remote Sensing, DOI xx.

Members of the Project to date include

Richard Fernandes
Marie Weiss,
Fred Baret,
Luke Brown, 
Jadu Dash
Camryn MacDougall
Hemit Shah
Francis Canisius
Gang Hong

