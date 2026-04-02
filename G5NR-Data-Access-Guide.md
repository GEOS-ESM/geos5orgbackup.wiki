For questions or comments please send an email to g5nr at lists dot nasa dot gov.

## G5NR background

The GEOS-5 Nature Run (Ganymed release) is a 2-year global, non-hydrostatic mesoscale simulation for the period 2005-2006. In addition to standard meteorological parameters (wind, temperature, moisture, surface pressure), this simulation includes 15 aerosol tracers (dust, seasalt, sulfate, black and organic carbon), O3, CO and CO2. This model simulation is driven by prescribed sea-surface temperature and sea-ice, daily volcanic and biomass burning emissions, as well as high-resolution inventories of anthropogenic sources.

GEOS-5 files are generated with the Network Common Data Form (NetCDF-4) library, which uses Hierarchical Data Format Version 5 (HDF-5) as the underlying format. NetCDF-4 is an open-source product of UCAR/Unidata (https://www.unidata.ucar.edu/software/netcdf/) and HDF-5 is developed by the HDF Group (http://www.hdfgroup.org/). One convenient method of reading GEOS-5 files is to use the netCDF library, but the HDF-5 library can also be used directly.

Each GEOS-5 file contains a **collection** of geophysical quantities that we will refer to as "fields" or "variables" as well as a set of coordinate variables that contain information about the grid coordinates. The variables as well as the complete structure of the file can be quickly listed using common utilities like `ncdump` or `h5dump`.

For more details about File Spec, please see [G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf](images/G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf).

For model configuration, please see [GMAO-OfficeNote-5-V1-22Oct2014.pdf](images/GMAO-OfficeNote-5-V1-22Oct2014.pdf).

## Download data files

#### Global data

##### [HTTPS](Recipe-Retrieve-global-data-from-HTTPS-server)

#### Data subsets

##### [Download tool](Recipe-Retrieve-data-subsets-using-download-tool)

## Read downloaded data files

#### [Fortran program](Recipe-Fortran-program-to-read-data-from-downloaded-file)

#### [C program](Recipe-C-program-to-read-data-from-downloaded-file)

#### [Python script](Recipe-Python-program-to-read-data-from-downloaded-file)

#### [Matlab script](Recipe-Matlab-program-to-read-data-from-downloaded-file)

#### [IDL script](Recipe-IDL-program-to-read-data-from-downloaded-file)

#### [Panoply](Recipe-Visualize-downloaded-data-using-Panoply)

## OPeNDAP access

OPeNDAP is a data server architecture that allows users to use data files that are stored on remote computers with their favorite analysis and visualization tools. Opening an OPeNDAP file is as easy replacing the file name in the client software by an OPeNDAP URL. All G5NR collections that are provided by https/download-tool are also available on the OPeNDAP server

[`https://opendap.nccs.nasa.gov/dods/OSSE/G5NR/Ganymed/7km`](https://opendap.nccs.nasa.gov/dods/OSSE/G5NR/Ganymed/7km)

##### [Fortran client](Recipe-Fortran-program-as-OPeNDAP-client)

##### [C client](Recipe-C-program-as-OPeNDAP-client)

##### [Python client](Recipe-Python-program-as-OPeNDAP-client)

##### [Matlab client](Recipe-Matlab-program-as-OPeNDAP-client)

##### [IDL client](Recipe-IDL-program-as-OPeNDAP-client)

##### [Panoply](Recipe-Visualize-OPeNDAP-data-using-Panoply)
