---
title: G5NR Data Access Guide
last_updated: 2019-04-10T18:17:49+00:00
---
For questions or comments please send an email to g5nr at lists dot nasa dot gov.

## G5NR background

The GEOS-5 Nature Run (Ganymed release) is a 2-year global, non-hydrostatic mesoscale simulation for the period 2005-2006. In addition to standard meteorological parameters (wind, temperature, moisture, surface pressure), this simulation includes 15 aerosol tracers (dust, seasalt, sulfate, black and organic carbon), O3, CO and CO2. This model simulation is driven by prescribed sea-surface temperature and sea-ice, daily volcanic and biomass burning emissions, as well as high-resolution inventories of anthropogenic sources.

GEOS-5 files are generated with the Network Common Data Form (NetCDF-4) library, which uses Hierarchical Data Format Version 5 (HDF-5) as the underlying format. NetCDF-4 is an open-source product of UCAR/Unidata (https://www.unidata.ucar.edu/software/netcdf/) and HDF-5 is developed by the HDF Group (http://www.hdfgroup.org/). One convenient method of reading GEOS-5 files is to use the netCDF library, but the HDF-5 library can also be used directly.

Each GEOS-5 file contains a **collection** of geophysical quantities that we will refer to as "fields" or "variables" as well as a set of coordinate variables that contain information about the grid coordinates. The variables as well as the complete structure of the file can be quickly listed using common utilities like `ncdump` or `h5dump`.

For more details about File Spec, please see ![](images/G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf_"G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf").

For model configuration, please see ![](images/GMAO-OfficeNote-5-V1-22Oct2014.pdf_"GMAO-OfficeNote-5-V1-22Oct2014.pdf").

## Download data files

#### Global data

##### <a href="Recipe:_Retrieve_(global)_data_from_HTTPS_server" class="wikilink" title="HTTPS">HTTPS</a>

#### Data subsets

##### <a href="Recipe:_Retrieve_data_subsets_using_download_tool" class="wikilink" title="Download tool">Download tool</a>

## Read downloaded data files

#### <a href="Recipe:_Fortran_program_to_read_data_from_downloaded_file" class="wikilink" title="Fortran program">Fortran program</a>

#### <a href="Recipe:_C_program_to_read_data_from_downloaded_file" class="wikilink" title="C program">C program</a>

#### <a href="Recipe:_Python_program_to_read_data_from_downloaded_file" class="wikilink" title="Python script">Python script</a>

#### <a href="Recipe:_Matlab_program_to_read_data_from_downloaded_file" class="wikilink" title="Matlab script">Matlab script</a>

#### <a href="Recipe:_IDL_program_to_read_data_from_downloaded_file" class="wikilink" title="IDL script">IDL script</a>

#### <a href="Recipe:_Visualize_downloaded_data_using_Panoply" class="wikilink" title="Panoply">Panoply</a>

## OPeNDAP access

OPeNDAP is a data server architecture that allows users to use data files that are stored on remote computers with their favorite analysis and visualization tools. Opening an OPeNDAP file is as easy replacing the file name in the client software by an OPeNDAP URL. All G5NR collections that are provided by https/download-tool are also available on the OPeNDAP server

[`https://opendap.nccs.nasa.gov/dods/OSSE/G5NR/Ganymed/7km`](https://opendap.nccs.nasa.gov/dods/OSSE/G5NR/Ganymed/7km)

##### <a href="Recipe:_Fortran_program_as_OPeNDAP_client" class="wikilink" title="Fortran client">Fortran client</a>

##### <a href="Recipe:_C_program_as_OPeNDAP_client" class="wikilink" title="C client">C client</a>

##### <a href="Recipe:_Python_program_as_OPeNDAP_client" class="wikilink" title="Python client">Python client</a>

##### <a href="Recipe:_Matlab_program_as_OPeNDAP_client" class="wikilink" title="Matlab client">Matlab client</a>

##### <a href="Recipe:_IDL_program_as_OPeNDAP_client" class="wikilink" title="IDL client">IDL client</a>

##### <a href="Recipe:_Visualize_OPeNDAP_data_using_Panoply" class="wikilink" title="Panoply">Panoply</a>
