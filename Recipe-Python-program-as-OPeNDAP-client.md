---
title: Recipe: Python program as OPeNDAP client
last_updated: 2019-04-09T17:24:57+00:00
---
Back to <a href="G5NR_Data_Access_Guide" class="wikilink" title="G5NR Data Access Guide">G5NR Data Access Guide</a>.

## Problem

By accessing the collection `inst01hr_3d_T_Cv` via the OPeNDAP server

[`https://opendap.nccs.nasa.gov/dods/OSSE/G5NR/Ganymed/7km`](https://opendap.nccs.nasa.gov/dods/OSSE/G5NR/Ganymed/7km)

we want to read the surface temperature data inside the box bound by latitudes 25<sup>o</sup>N, 50<sup>o</sup>N and longitudes -130<sup>o</sup>W, -65<sup>o</sup>W for 2006/Sep/18, 9z, compute its min/max and plot the temperature data.

## Solution

Here we use the `netcdf4-python` package. If the command

`> python -c "import netCDF4"`

does not return any error, we have the package installed.

#### Code

This code accesses the collection `inst01hr_3d_T_Cv` from the OPeNDAP server, reads a subset of the temperature data (all levels inside the bounding box specified above) and computes its max/min. It then plots the data at the surface (level=72).

NOTE:

1.  Instead of reading a downloaded NetCDF-4 file, we read an OPeNDAP URL.
2.  While in the downloaded file, the temperature variable appears in the uppercase (T), on the OPeNDAP server, this variable is in lowercase.
3.  Via the OPeNDAP URL, we now have access to all times for which data exists. The hourly `inst` files are available starting at 2005/15/15, 2200z. Our desired time, 2006/09/18, 0900z is then the 11772<sup>th</sup> step.

``` python
#!/usr/bin/env python

import sys
import numpy as np
import netCDF4 as nc4
import matplotlib.pyplot as plt

from mpl_toolkits.basemap import Basemap

rootgrp = nc4.Dataset('https://opendap.nccs.nasa.gov:9090/dods/OSSE/G5NR/Ganymed/7km/0.5000_deg/inst/inst01hr_3d_T_Cv', 'r')
print "rootgrp.variables['t'].shape", rootgrp.variables['t'].shape

# read subset of air temperature
print 'Reading T (subset)...',; sys.stdout.flush()
T = rootgrp.variables['t'][11771,:,229:280,99:230]
print 'done.'; sys.stdout.flush()
print 'T.shape:', T.shape

# max/min
print 'max(T): %.4f' % np.max(T)
print 'min(T): %.4f' % np.min(T)

# set up cylindrical map
m = Basemap(
    projection='cyl',
    llcrnrlat=25, urcrnrlat=50,
    llcrnrlon=-130, urcrnrlon=-65,
    resolution='c'
    )
m.drawcoastlines(linewidth=1.5)
m.drawmapboundary()
 
# plot contour
level = 71 # surface
X = np.arange(-130.0, -64.99, .5) # -65 is the last element
Y = np.arange(25.0, 50.01, .5) # 50 is the last element
cp = plt.contour(X, Y, T[level,:,:], 20, zorder=2)
plt.clabel(cp, inline=1, fontsize=9)
plt.title('Air temperature at the surface')
plt.show()
```

#### Output

Running this python script, we get the text output

`rootgrp.variables['t'].shape (18288, 72, 361, 720)`  
`Reading T (subset)... done.`  
`T.shape: (72, 51, 131)`  
`max(T): 305.6048`  
`min(T): 191.6956`

and the plot

<figure>
<img src="images/BoundingBoxSurfaceTemp.png" title="BoundingBoxSurfaceTemp.png" width="500" />
<figcaption>BoundingBoxSurfaceTemp.png</figcaption>
</figure>

## Discussions

## See Also

1.  File Spec: ![](images/G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf_"G5NR-Ganymed-7km_FileSpec-ON6-V1.0.pdf")
2.  <a href="Recipe:_Python_program_to_read_data_from_downloaded_file" class="wikilink" title="Recipe: Python program to read data from downloaded file">Recipe: Python program to read data from downloaded file</a>

## No Warranty

## Copyright
