---
title: Regridding from Ganymed-3 0 p1 UNSTABLE to Ganymed-4 0 UNSTABLE
last_updated: 2013-05-21T13:27:24+00:00
---
This page will detail how I'm generating restarts for Ganymed-3_0_p1 and Ganymed-4_0. These are needed because of the change from Ganymed-1_0_M/D boundary conditions to the new Ganymed-1_0_Reynolds/Ostia BCs.

--<a href="User:Mathomp4" class="wikilink" title="Matt Thompson">Matt Thompson</a> 04:35, 21 May 2013 (PDT)

## Regrid for Ganymed-3_0_p1

### Build Ganymed-3_0_p1_UNSTABLE

As of 2013 May 21, you'll need to use Ganymed-3_0_p1_UNSTABLE to do the initial regridding since it is based on the Reynolds/Ostia boundary conditions. Check it out and build.

### Create Restarts Directory

First, create a restarts directory: Restarts-G30p1. Then, inside that, create the directory you'll use to do the automatic regridding from. To start, we'll regrid from MERRA to 1/2-deg latlon, so I made RegridFrom-binary-576-MerraPchem.

### Regrid from Merra

The next step is to regrid from MERRA. Since this requires NFS access to \$ARCHIVE, it must be done on a head node:

`Directory: /discover/nobackup/mathomp4/Restarts-G30p1/RegridFrom-binary-576-MerraPchem`  
`(1133) $ $ESMABIN/regrid.pl`  
``  
`Do you want script to select MERRA input restarts for you (y/n)? [n] y`  
`Enter ymd (yyyymmdd): 20000414`  
`Enter hour (hh): 21`  
``  
`----------------`  
`Atmosphere Grids`  
`----------------`  
``  
`Lat/Lon Grids       Cubed-Sphere Grids`  
`-------------       ------------------`  
`b = 2 deg           C48     C360     C1000`  
`c = 1 deg           C90     C500     C1440`  
`d = 1/2 deg         C180    C720     C2880`  
`e = 1/4 deg`  
``  
`Getting atmosphere grid resolution from INPUT fvcore file ... DONE`  
`INPUT atmosphere grid: D`  
`Enter OUTPUT atmosphere grid: d`  
``  
`Ocean Grids`  
`-----------`  
`c =  360x180   (Reynolds)`  
`f = 2880x1440  (OSTIA)`  
``  
`INPUT ocean grid: c`  
`Enter OUTPUT ocean grid: [c] `  
``  
`Sample GCM tags`  
`---------------`  
`F14  : Fortuna-1_4  .........  Fortuna-1_4_p1`  
`F20  : Fortuna-2_0  .........  Fortuna-2_0`  
`F21  : Fortuna-2_1  .........  Fortuna-2_5_pp2`  
`G10  : Ganymed-1_0  .........  Ganymed-1_0_BETA4`  
`G10p : Ganymed-1_0_p1  ......  Ganymed-1_0_p6`  
`G20  : Ganymed-2_0  .........  Ganymed-2_1_p5`  
``  
`Sample DAS tags`  
`---------------`  
`214  : GEOSdas-2_1_4  .......  GEOSdas-2_1_4-m4`  
`540  : GEOSadas-5_4_0  ......  GEOSadas-5_5_3`  
`561  : GEOSadas-5_6_1  ......  GEOSadas-5_7_3_p2`  
`580  : GEOSadas-5_8_0  ......  GEOSadas-5_9_1`  
`591p : GEOSadas-5_9_1_p1  ...  GEOSadas-5_9_1_p9`  
`5A0  : GEOSadas-5_10_0  .....  GEOSadas-5_10_0`  
``  
`Enter GCM or DAS tag for outputs: [Ganymed-2_0] `  
``  
`Regrid upperair restarts (y/n)? [y] `  
`Regrid surface restarts (y/n)? [y] `  
``  
`Enter OUTPUT directory for new restarts: /discover/nobackup/mathomp4/Restarts-G30p1/RegridFrom-binary-576-MerraPchem`  
`Enter Experiment ID for OUTPUT restarts [d_d5_merra_jan98] `  
`Write rst.lcv restart (y/n)? [y] n`  
`Append tag/grid label to names of final restarts (y/n)? [n] `  
``  
`Special regrid required for landice_internal_rst`  
``  
`Searching for landIce input restart to match [20000414_21]`  
`search directory: /archive/u/ltakacs/GEOS5.0/G10_ICE/restarts`  
``  
`LandIce matches found for [20000414_21]`  
`=======================================`  
`19900418_00`  
`19910405_00`  
`19930410_00`  
`19950416_00`  
`19960402_00`  
`19980408_00`  
`20000413_00`  
`20020419_00`  
`20040424_00`  
`20070417_00`  
`20090422_00`  
`------------------------`  
`Choose one [20000413_00] `  
``  
`*****************************`  
`regrid date/time: 20000414_21`  
`landIce input:    20000413_00`  
`*****************************`  
`dmget /archive/u/ltakacs/GEOS5.0/G10_ICE/restarts/Y2000/restarts.e20000413_00z.tar`  
`NOBACKUP: Undefined variable.`  
``  
`===============`  
`REGRID RESTARTS`  
`===============`  
`ESMABIN: /gpfsm/dswdev/mathomp4/Models/Ganymed-3_0_p1_UNSTABLE/GEOSagcm/Linux/bin`  
`ESMATAG: Ganymed-3_0_p1_UNSTABLE`  
`logfile: /gpfsm/dnb31/mathomp4/Restarts-G30p1/RegridFrom-binary-576-MerraPchem/d_d5_merra_jan98.20000414_21z.log`  
``  
`upper-air: yes`  
`surface:   yes`  
``  
`bkg/satb:  no`  
`rst.lcv:   no`  
`namelabel: no`  
``  
`# inputs`  
`#-------`  
`. CVS tag:     Fortuna-1_4`  
`. expid:       d5_merra_jan98`  
`. date:        20000414`  
`. hour:        21`  
`. atmos grid:  540x361 (D)`  
`. ocean grid:  360x180 (c)`  
`. BCS tag:     Fortuna-1_4`  
`. rstdir:      /archive/g_proj5/production/GEOSdas-2_1_4/d5_merra_jan98/rs/Y2000/M04`  
``  
`# landice input`  
`#--------------`  
`. expid:       G10_ICE`  
`. date:        20000413`  
`. hour:        00`  
`. atmos grid:  90x540 (D)`  
`. ocean grid:  360x180 (c)`  
`. BCS tag:     Ganymed-1_0_Reynolds`  
`. tarfile:     /archive/u/ltakacs/GEOS5.0/G10_ICE/restarts/Y2000/restarts.e20000413_00z.tar`  
`. landice_rst: G10_ICE.landice_internal_rst.e20000413_00z.Ganymed-1_0.Ganymed-1_0_M_CF0090x6C_DE0360xPE0180`  
``  
`# outputs`  
`#--------`  
`. CVS tag:     Ganymed-2_0`  
`. expid:       d_d5_merra_jan98`  
`. date:        20000414`  
`. hour:        21`  
`. atmos grid:  576x361 (d)`  
`. ocean grid:  360x180 (c)`  
`. BCS tag:     Ganymed-1_0_Reynolds`  
`. rescale:     yes`  
`. outdir:      .`  
`. workdir:     ./20000414_32368`  
``  
`===============`  
`Continue (y/n)? [y] `  
`...`

After running this, you should get some restarts:

`total 3.5G`  
`-rw-r--r-- 1 mathomp4 g0620 573M 2013-05-21 07:40 d_d5_merra_jan98.fvcore_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620 400M 2013-05-21 07:40 d_d5_merra_jan98.moist_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620 344M 2013-05-21 07:40 d_d5_merra_jan98.agcm_import_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620 2.1G 2013-05-21 07:41 d_d5_merra_jan98.pchem_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620  24M 2013-05-21 07:41 d_d5_merra_jan98.saltwater_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620 785K 2013-05-21 07:41 d_d5_merra_jan98.lake_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620 8.9M 2013-05-21 07:41 d_d5_merra_jan98.landice_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620  55M 2013-05-21 07:41 d_d5_merra_jan98.catch_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620  18K 2013-05-21 07:41 d_d5_merra_jan98.20000414_21z.log`  
`-rw-r--r-- 1 mathomp4 g0620  546 2013-05-21 07:41 d_d5_merra_jan98.20000414_21z.CMD`

### Reduce the Size of the Pchem Restart

When you get restarts from MERRA, you get a rather impressive pchem_internal_rst. We don't need that size, so we can "reduce" it by running a 0-day binary-to-binary run of the model. This is really a one-time thing, since we'll be regridding from now on from this restart.

Once complete, take that checkpoint and use it to replace the pchem you got from MERRA. Note, all the other restarts should (and *better* be identical).

### Convert 1/2-deg to NC4

Using the same 0-day experiment directory used above, you can also convert the restarts to NC4 for use with Ganymed-4_0_UNSTABLE as well. Do that.

### Convert 1/2-deg binary to all other resolutions

Now, using `regrid.pl`, regrid from the smallpchem. To get the command to use, first do an interactive `regrid.pl` job to capture the .CMD, and then make it scriptable:

`echo y | $ESMABIN/regrid.pl -ymd 20000414 -hr 21 \`  
`                            -grout `**`b`**` \`  
`                            -outdir /gpfsm/dnb31/mathomp4/Restarts-G30p1/binary/`**`Reynolds/144x91`**` \`  
`                            -d /gpfsm/dnb31/mathomp4/Restarts-G30p1/RegridFrom-binary-576-MerraPchem-SmallPchem \`  
`                            -expid d_d5_merra_jan98 -tagin Ganymed-2_0 -oceanin c \`  
`                            -nobkg -nolbl -nolcv -tagout Ganymed-2_0 -rs 3 -oceanout `**`c`**

This is then a template to use in an automatic script. As you can see, you should be able to judiciously replace all the items in bold to do any resolution or ocean.

### Clean up the restart directories

When you run these, you'll get files that look like `d_d5_merra_jan98.catch_internal_rst.20000414_21z.bin`. For ease of use with the AGCM, it's best to clean this up. To do so, I use a script:

`if test -n "$(find . -maxdepth 1 -name '*_rst*bin*' -print -quit)"`  
`then`  
`   for file in *_rst*bin*`  
`   do`  
`      origfile=$file`  
`      file=${file%.*.*bin*}`  
`      file=${file#*.}`  
`      echo "Changing $origfile to $file..."`  
`      mv $origfile $file`  
`   done`  
`fi`  
``  
`if [ ! -e cap_restart ]`  
`then`  
`   echo "No cap_restart found. Copying from lower directory..."`  
`   if [ -e ../cap_restart ]`  
`   then`  
`      cp ../cap_restart .`  
`   else`  
`      echo "No cap_restart found below. Exiting!"`  
`      exit 10`  
`   fi`  
`fi`  
``  
`if [ -e regrid.rc ]`  
`then`  
`   echo "Removing regrid.rc..."`  
`   /bin/rm regrid.rc`  
`fi`  
``  
`if [ -e regrid.o* ]`  
`then`  
`   echo "Removing regrid.o*..."`  
`   /bin/rm regrid.o*`  
`fi`  
``  
`if [ -e agcm_import_rst ]`  
`then`  
`   echo "Removing agcm_import_rst..."`  
`   /bin/rm agcm_import_rst`  
`fi`  
``  
`if [ -e *.CMD ]`  
`then`  
`   echo "Removing *.CMD"`  
`   /bin/rm *.CMD`  
`fi`  
``  
`if [ -e *.log ]`  
`then `  
`   echo "Removing *.log"`  
`   /bin/rm *.log`  
`fi`  
``  
`if [ -e *.j ]`  
`then `  
`   echo "Removing *.j"`  
`   /bin/rm *.j`  
`fi`

It also removes all the cruft from the regrid jobs as well.

## Bootstrap saltwater for Ganymed-4_0

The reason we needed the NC4 restarts above was to bootstrap the saltwater restart for Ganymed-4_0. This is simple to do with NC4 restarts, not so easy for binary. In order to bootstrap saltwater, you need to add a hyphen before the `SALTWATER_INTERNAL_RESTART_FILE` in `AGCM.rc`:

`SALTWATER_INTERNAL_RESTART_FILE:        `**`-`**`saltwater_internal_rst`

Then, when you run, you'll see:

`Using parallel NetCDF for file: saltwater_internal_rst`  
`  Bootstrapping Variable: DTWARM in saltwater_internal_rst`  
`  Bootstrapping Variable: TWMTS in saltwater_internal_rst`

### Run 0-day experiment bootstrapping saltwater

First, build Ganymed-4_0_UNSTABLE and create a 0-day experiment. Then run twice, once bootstrapping salt and producing NC4 checkpoints, then again to make binary checkpoints.

## Regrid for Ganymed-4_0

Now we create a new Restarts-G40 directory, and in there make a directory, `RegridFrom-binary-576-G30p1U-SmallPchem`. Now, when you copy over your checkpoints from above, they'll look like:

`$ lt RegridFrom-binary-576-G30p1U-SmallPchem/`  
`total 1.5G`  
`-rw-r--r-- 1 mathomp4 g0620  55M 2013-05-21 09:04 catch_internal_checkpoint`  
`-rw-r--r-- 1 mathomp4 g0620 573M 2013-05-21 09:04 fvcore_internal_checkpoint`  
`-rw-r--r-- 1 mathomp4 g0620 785K 2013-05-21 09:04 lake_internal_checkpoint`  
`-rw-r--r-- 1 mathomp4 g0620 8.9M 2013-05-21 09:04 landice_internal_checkpoint`  
`-rw-r--r-- 1 mathomp4 g0620 400M 2013-05-21 09:04 moist_internal_checkpoint`  
`-rw-r--r-- 1 mathomp4 g0620 400M 2013-05-21 09:05 pchem_internal_checkpoint`  
`-rw-r--r-- 1 mathomp4 g0620  27M 2013-05-21 09:05 saltwater_internal_checkpoint`

First you need to rename them as \_rst:

`$ rename _checkpoint _rst *_check*`

Then convert them to "Joe" style names for his `regrid.pl` script:

`$ foreach file ( *_rst )`  
`foreach? mv $file d_d5_merra_jan98.$file.20000414_21z.bin`  
`foreach? end`  
` $ lt`  
`total 1.5G`  
`-rw-r--r-- 1 mathomp4 g0620  55M 2013-05-21 09:04 d_d5_merra_jan98.catch_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620 573M 2013-05-21 09:04 d_d5_merra_jan98.fvcore_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620 785K 2013-05-21 09:04 d_d5_merra_jan98.lake_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620 8.9M 2013-05-21 09:04 d_d5_merra_jan98.landice_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620 400M 2013-05-21 09:04 d_d5_merra_jan98.moist_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620 400M 2013-05-21 09:05 d_d5_merra_jan98.pchem_internal_rst.20000414_21z.bin`  
`-rw-r--r-- 1 mathomp4 g0620  27M 2013-05-21 09:05 d_d5_merra_jan98.saltwater_internal_rst.20000414_21z.bin`

<a href="Category:Regridding" class="wikilink" title="Category:Regridding">Category:Regridding</a> <a href="Category:SI_Team" class="wikilink" title="Category:SI Team">Category:SI Team</a>
