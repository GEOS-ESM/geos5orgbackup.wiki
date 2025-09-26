---
title: Recipe: C program to read data from downloaded file
last_updated: 2014-10-30T20:59:07+00:00
---
Back to <a href="G5NR_Data_Access_Guide" class="wikilink" title="G5NR Data Access Guide">G5NR Data Access Guide</a>.

## Problem

We want to read a downloaded data file using C.

## Solution

For the purpose of this example, we assume that the file `c1440_NR.inst01hr_3d_T_Cv.20060918_0900z.nc4` has already been downloaded from the ftp server. For more information about file naming conventions, and how to download a file from the ftp server, please follow the links in the \#See Also section. Here we use the NetCDF-4 library to read the downloaded file (since NetCDF-4 uses HDF-5 as the underlying data format, HDF-5 library can also be used directly). First, we ensure that out NetCDF-4 library has been built with HDF5 support. If the query

`> nc-config --has-hdf5`

returns "yes", we have a compatible NetCDF-4 library. Here `nc-config` is a utility bundled with NetCDF-4 package.

#### Code

``` c
#include<stdio.h>
#include<stdlib.h>
#include<netcdf.h>  // for reading NR files

/* Handle errors by printing an error message and exiting with a
 * non-zero status. */
#define ERRCODE 2
#define ERR(e) {printf("Error: %s\n", nc_strerror(e)); exit(ERRCODE);}

int main(void){

  // file name
  char* T_file = NULL;

  // store temperature data in T
  float *T = NULL;

  // miscellaneous
  int rc, ctr;
  int im, jm, lm;
  int ncid, varid;

  // file name and dimensions
  T_file = "c1440_NR.inst01hr_3d_T_Cv.20060918_0900z.nc4";

  // netCDF ID for the file and data variable
  im = 720; // lon
  jm = 361; // lat
  lm = 72;  // lev

  // open file and get var id
  if (rc = nc_open(T_file, NC_NOWRITE, &ncid)) ERR(rc);
  if (rc = nc_inq_varid(ncid, "T", &varid)) ERR(rc);

  // read global temperature data
  int asyz = 1*lm*jm*im;
  T = malloc(asyz*sizeof(float));
  size_t start[4] = {0, 0, 0, 0};
  size_t count[4] = {1, lm, jm, im}; // 1 time step, 3D (lev, lat, lon) array
  printf("Reading T..."); fflush(stdout);
  if (rc = nc_get_vara_float(ncid, varid, start, count, T)) ERR(rc);
  printf("done.\n"); fflush(stdout);

  // min/max of T
  float minval, maxval;
  minval = 1.0e15;
  maxval = -1.0e15;
  for (ctr=0; ctr<asyz; ctr++){
    if (T[ctr]<minval){
      minval = T[ctr];
    }
    if (T[ctr]>maxval){
      maxval = T[ctr];
    }
  }
  printf("min(T): %f\n", minval);
  printf("max(T): %f\n", maxval);

  // free memory
  free(T);

  return 0;
}
```

#### Compile and link

We use the utility `nc-config` (included in the NetCDF-4 installation) to identify the linking rules.

For a typical NetCDF-4 installation, the above code, `g5nr_reader_global.c` can be compiled and linked to to the NetCDF-f library via

`` gcc -o g5nr_reader_global.x `nc-config --cflags` g5nr_reader_global.c `nc-config --libs` ``

creating the executable `g5nr_reader_global.x`

NOTE:

1.  We can use our favorite C compiler instead of gcc
2.  If the NetCDF-4 library was built with parallel I/O support, we will need to use <mpicc> to link, even if our code does not use the MPI library.

#### Run

Running the executable

`> ./g5nr_reader_global.x`

produces the output

`Reading T...done.`  
`min(T): 180.366745`  
`max(T): 315.651245`

## Discussions

#### Modifications to read a subset of data

The above C code can be easily modified to read a subset of the temperature data instead. If we want to read temperature inside the box bounded by latitudes 25<sup>o</sup>N, 50<sup>o</sup>N and longitudes -130<sup>o</sup>N, -65<sup>o</sup>N, we need to modify the values of the dimensions `im`, `jm` and the argument `start` of the call to `nc_get_vara_float`.

Our new dimensions are

``` c
// array indices from boundary lat/lon
// bounding box:
//   lons = -130:0.5:-65
//   lats =   25:0.5:50
imin = (int) round((-130. + 180.)/0.5) - 1;
imax = (int) round((- 65. + 180.)/0.5) - 1;
jmin = (int) round((  25. +  90.)/0.5) - 1;
jmax = (int) round((  50. +  90.)/0.5) - 1;
```

The new `start` argument to `nc_get_vara_float` defining the first indices of the slice of array to be read, is

``` c
 size_t start[4] = {0, 0, jmin, imin};
```

The modified version of the code is <a href="Media:g5nr_reader_subset.c.txt" class="wikilink" title="g5nr_reader_subset.c.txt">g5nr_reader_subset.c.txt</a>.

Running the modified version

`./g5nr_reader_subset.x`

produces the output

`Reading T (subset)...done.`  
`min(T): 191.695648`  
`max(T): 305.604828`

## See Also

1.  File Spec: ![](images/G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf_"G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf")
2.  <a href="Recipe:_Retrieve_(global)_data_from_FTP_server" class="wikilink" title="Recipe: Retrieve (global) data from FTP server">Recipe: Retrieve (global) data from FTP server</a>
3.  <a href="Recipe:_C_program_as_OPeNDAP_client" class="wikilink" title="Recipe: C program as OPeNDAP client">Recipe: C program as OPeNDAP client</a>

## No Warranty

## Copyright
