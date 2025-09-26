---
title: Recipe: Retrieve data subsets using download tool
last_updated: 2019-04-09T17:23:07+00:00
---
Back to <a href="G5NR_Data_Access_Guide" class="wikilink" title="G5NR Data Access Guide">G5NR Data Access Guide</a>.

## Problem

We want to download data subsets using the download tool.

## Solution

The download tool can be used for **server-side subsetting** of collections. This can be done either via the tool's web interface or the command line.

#### Web interface

The base url for the download tool for G5NR data is

[`https://portal.nccs.nasa.gov/cgi-lats4d/opendap.cgi?&path=/OSSE/G5NR/Ganymed/7km`](https://portal.nccs.nasa.gov/cgi-lats4d/opendap.cgi?&path=/OSSE/G5NR/Ganymed/7km)

To download a subset of the collection inst01hr_3d_T_Cv, from the above url, one can follow links \[0.5000_deg → inst → Download (for the appropriate collection)\] to the collection's download page at

[`https://portal.nccs.nasa.gov/cgi-lats4d/webform.cgi?&i=OSSE/G5NR/Ganymed/7km/0.5000_deg/inst/inst01hr_3d_T_Cv`](https://portal.nccs.nasa.gov/cgi-lats4d/webform.cgi?&i=OSSE/G5NR/Ganymed/7km/0.5000_deg/inst/inst01hr_3d_T_Cv)`. `

Here one can select

- variables
- begin/end times
- vertical levels (for 3D data)
- spatial subset (by drawing a box or specifying the lats/lons)

and download the resulting data in a format of choice (compressed NetCDF-4, little endian binary etc.).

#### Command line interface

## See Also

1.  File Spec: ![](images/G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf_"G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf")
