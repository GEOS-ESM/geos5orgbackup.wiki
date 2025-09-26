---
title: Recipe: Visualize downloaded data using Panoply
last_updated: 2019-04-09T17:22:14+00:00
---
Back to <a href="G5NR_Data_Access_Guide" class="wikilink" title="G5NR Data Access Guide">G5NR Data Access Guide</a>.

## Problem

We want to visualize a downloaded data file using Panoply.

## Solution

For the purpose of this example, we assume that we have already downloaded the file `c1440_NR.inst01hr_3d_T_Cv.20060918_0900z.nc4` from the ftp/https server. For more information about file naming conventions, and how to download a file, please follow the links in the <a href="#See_Also" class="wikilink" title="#See Also">#See Also</a> section.

Panoply (v 4.0.5) is a cross-platform application that plots geo-gridded and other arrays from NetCDF, HDF, GRIB, and other datasets. For more information, please see

[`https://www.giss.nasa.gov/tools/panoply/`](https://www.giss.nasa.gov/tools/panoply/)

Once `panoply` is installed, it can be launched from the command line via

`> panoply.sh`

assuming that the shell script `panoply.sh` is in the user's path.

Once launched, the following window is presented

<figure>
<img src="images/Panoply_main.png" title="Panoply_main.png" width="500" />
<figcaption>Panoply_main.png</figcaption>
</figure>

To load the downloaded data file click on File -\> Open... and from the file browser we choose the file. Opening the file leads to the display

<figure>
<img src="images/Panoply_data.png" title="Panoply_data.png" width="500" />
<figcaption>Panoply_data.png</figcaption>
</figure>

Here, we select our variable, `T`, from the 'Datasets' tab and click on 'Create Plot'. In the new window that appears, we select the first option 'Create geogridded Longitude-Latitude plot' and click on 'Create'. To plot the air temperature at the surface (level=72), in the 'Array(s)' Tab we set the 'Vertical level:' to 72 and check the 'Always fit to data' box in the 'Scale' tab resulting in

<figure>
<img src="images/Panoply_temperature.png" title="Panoply_temperature.png" width="500" />
<figcaption>Panoply_temperature.png</figcaption>
</figure>

## Discussions

## See Also

1.  File Spec: ![](images/G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf_"G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf")
2.  <a href="Recipe:_Retrieve_(global)_data_from_FTP_server" class="wikilink" title="Recipe: Retrieve (global) data from FTP server">Recipe: Retrieve (global) data from FTP server</a>
3.  <a href="Recipe:_Retrieve_(global)_data_from_HTTPS_server" class="wikilink" title="Recipe: Retrieve (global) data from HTTPS server">Recipe: Retrieve (global) data from HTTPS server</a>

## No Warranty

## Copyright
