---
title: Recipe: IDL program to read data from downloaded file
last_updated: 2014-11-19T21:43:12+00:00
---
Back to <a href="G5NR_Data_Access_Guide" class="wikilink" title="G5NR Data Access Guide">G5NR Data Access Guide</a>.

## Problem

We want to read a downloaded data file using IDL.

## Solution

For the purpose of this example, we assume that we have already downloaded the file `c1440_NR.inst01hr_3d_T_Cv.20060918_0900z.nc4` from the ftp/http server. For more information about file naming conventions, and how to download a file from the ftp server, please follow the links in the <a href="#See_Also" class="wikilink" title="#See Also">#See Also</a> section.

#### Code

The code below reads the global temperature data from file, computes the maximum and minimum temperatures and plots (using the `matplotlib` package) the aire temperature at the surface (level=71). It has been tested with IDL v 8.3.

``` idl
; file
file = 'c1440_NR.inst01hr_3d_T_Cv.20060918_0900z.nc4'

; read data from file
ncid = ncdf_open(file)
ncdf_varget, ncid, 'T', T
ncdf_close, ncid

; max/min of T
print, 'max(T):', max(T)
print, 'min(T):', min(T)

; plot T at the surface
lons = findgen(720)*0.5-180.
lats = findgen(361)*0.5-90.
basemap = map('Cylindrical Equal Area', limit=[-90., -180., 90., 180.])
cntrplot = contour( $
           T[*,*,71], $ ;; level=71 => surface
           lons, $
           lats, $
           grid_units=2, $ ;; degrees
           n_levels=20, $
           rgb_table=34, $
           ;; /fill, $
           /overplot, $
           title='surface air temperature' $
                  )
cntnt = mapcontinents(/countries)
END
```

#### Output

Running this IDL script

`IDL> .run g5nr_reader.pro`

we get the text output

`max(T):      315.651`  
`min(T):      180.367`

and the plot

<figure>
<img src="images/SurfaceAirTempIDL.png" title="SurfaceAirTempIDL.png" width="500" />
<figcaption>SurfaceAirTempIDL.png</figcaption>
</figure>

## Discussions

#### Modifications to read a subset of the data

The above IDL script can be easily modified to read a subset of the data instead. The modified code, to read temperature data inside the box bounded by latitudes 25<sup>o</sup>N, 50<sup>o</sup>N and longitudes -130<sup>o</sup>W, -65<sup>o</sup>W, is

``` python
; file
file = 'c1440_NR.inst01hr_3d_T_Cv.20060918_0900z.nc4'

; read data from file
ncid = ncdf_open(file)
; bounding box
;   lons = -130:0.5:-65
;   lats =   25:0.5:50
imin = round((-130. + 180.)/0.5) - 1
imax = round(( -65. + 180.)/0.5) - 1
jmin = round((  25 +  90.)/0.5) - 1
jmax = round((  50 +  90.)/0.5) - 1
; corresponding array sizes
im = imax-imin+1
jm = jmax-jmin+1
lm = 72 ; read all 72 levels
; start and count vectors
offset = [imin, jmin, 0, 0]
count = [im, jm, lm, 1]
ncdf_varget, ncid, 'T', T, count=count, offset=offset
ncdf_close, ncid

; max/min of T
print, 'max(T):', max(T)
print, 'min(T):', min(T)

; plot T at the surface
lons = findgen(im)*0.5-130.
lats = findgen(jm)*0.5+25.
basemap = map('Cylindrical Equal Area', limit=[25., -130., 50., -65.])
cntrplot = contour( $
           T[*,*,71], $ ;; level=71 => surface
           lons, $
           lats, $
           grid_units=2, $ ;; degrees
           n_levels=20, $
           rgb_table=34, $
           ;; /fill, $
           /overplot, $
           title='surface air temperature' $
                  )
m1 = mapcontinents(/countries)

END
```

Running the modified script, produces the text output

`max(T):      305.605`  
`min(T):      191.696`

and the plot

<figure>
<img src="images/SurfaceAirTempSubsetIDL.png" title="SurfaceAirTempSubsetIDL.png" width="500" />
<figcaption>SurfaceAirTempSubsetIDL.png</figcaption>
</figure>

## See Also

1.  File Spec: ![](images/G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf_"G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf")
2.  <a href="Recipe:_Retrieve_(global)_data_from_FTP_server" class="wikilink" title="Recipe: Retrieve (global) data from FTP server">Recipe: Retrieve (global) data from FTP server</a>

## No Warranty

## Copyright
