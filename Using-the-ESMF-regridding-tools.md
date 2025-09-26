---
title: Using the ESMF regridding tools
last_updated: 2016-07-20T13:28:12+00:00
---
## Using ESMF regridding through the Netcdf Operators (NCO) utility

The NCO software package has a function ncremap that can be linked to ESMF_RegridWeightGen, a binary distributed with the ESMF library. This utility can generate interpolation weights. The ncremap function determines the grid type from the input, makes the appropriate call to ESMF_RegridWeightGen, and performs the regridding with the computed weights. Currently to support the cubed-sphere (cs) used by GEOS-5 the cs-grid must be described by SCRIP file descriptor. The tools to compute these files can be obtained from the SI team. Another repercussion of this is that data on the cs-grid must have the horizontal dimensions collapsed to one dimension, where the grid boxes are in the same 1-D order as the corresponding SCRIP file. The SI team can provide scripts do perform this collapse.

    dimensions:
            ncol = 13824 ;
            lev = 72 ;
            time = 1 ;
    variables:
            float ncol(ncol) ;
            float lev(lev) ;
                    lev:long_name = "vertical level" ;
                    lev:units = "layer" ;
                    lev:positive = "down" ;
                    lev:coordinate = "eta" ;
                    lev:standard_name = "model_layers" ;
            float time(time) ;
                    time:long_name = "time" ;
                    time:units = "minutes since 2000-04-15 00:00:00" ;
                    time:time_increment = 30000 ;
                    time:begin_date = 20000415 ;
                    time:begin_time = 0 ;

The command to regrid from a cs input file to a Lat-Lon ouput file is below:

    ncremap -s SCRIP_INPUT -i INPUT_FILE -E ESMF_OPTIONS -d DESTINATION_FILE -o OUTPUT_FILE

The general idea behind the command is that ncremap tries to infer the input grid from the file. For the cs-grid you must provide an additional argument with the -s option to specify the script file. Notice that you must use the -d option and the -o option for the output. The -d is a "destination file" that is basically file that contains the metadata describing the output grid. This could be another data file on the grid you are going to for example. Finally, you can pass other options directly to the ESMF_RegridWeightGen program by including -E. For example, -E "--line_type greatcircle" sets the line type argument in ESMF_RegridWeightGen.

## Using ESMF regridding online
