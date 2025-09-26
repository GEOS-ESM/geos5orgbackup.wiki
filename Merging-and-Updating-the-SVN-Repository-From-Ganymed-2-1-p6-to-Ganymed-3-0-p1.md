---
title: Merging and Updating the SVN Repository From Ganymed-2 1 p6 to Ganymed-3 0 p1
last_updated: 2014-01-30T17:00:25+00:00
---
This page will detail information about the SVN repository

## Creating new branch

### Copy trunk to new branch

First, `svn copy` the trunk (or another branch) into a new branch:

`svn copy `[`http://geos5.org/svn/trunk`](http://geos5.org/svn/trunk)` `[`http://geos5.org/svn/branches/Ganymed-3_0_p1`](http://geos5.org/svn/branches/Ganymed-3_0_p1)` -m "geos: created Ganymed-3_0_p1 branch"`

Note that this is just a copy, so that means the Ganymed-3_0_p1 branch isn't actually Ganymed-3_0_p1 yet.

### Checkout SVN version of new branch

`cd /path/to/svn/directory`  
`ls`  
`branches/ tags/ trunk/`  
`cd branches/`  
`svn checkout `[`http://geos5.org/svn/branches/Ganymed-3_0_p1`](http://geos5.org/svn/branches/Ganymed-3_0_p1)

#### Copy new branch to a SAVE directory (optional)

This is a bit "belt-and-suspenders", but to be sure you don't muck up the "merge" from CVS to SVN, I made a copy of the new branch:

`cp -a Ganymed-3_0_p1 Ganymed-3_0_p1-SAVE`

### Checkout a CVS copy of the new branch

The next step is to check out the tag that will become the new branch:

`cd /path/to/cvs/directory`  
`mkdir Ganymed-3_0_p1`  
`cd Ganymed-3_0_p1`  
`cvs co -r Ganymed-3_0_p1 Ganymed`

### Apply copyright to CVS code

Next, in the CVS branch, run the HandleCopyright.py script:

`cd /path/to/cvs/directory/Ganymed-3_0_p1/GEOSagcm/src`  
`HandleCopyright.py -p .`

At the moment, we \*think\* the copyright script correctly handles all files, but the proof will be when you try and build the "copyrighted" code. The files that have the greatest chance of getting screwed up are .h files since some in the GEOS-5 GCM are .h files that contain C code (mainly in `GFDL_fms`) and most are .h files that contain Fortran code.

### Remove files that were in Fortuna but not in Ganymed

A list of these files retrieved by `cvscmp Ganymed-2_1_p6`:

`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/GEOSchem_GridComp/GMIchem_GridComp/GMI_GridComp/GMI_namelist`  
`GMAO_Shared/MAPL_Base/mapl_vlist.pl`

As there are so few (it seems) we can run:

`$ cd /path/to/svn/branches/Ganymed-3_0_p1/src`  
`$ svn delete GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/GEOSchem_GridComp/GMIchem_GridComp/GMI_GridComp/GMI_namelist`  
`$ svn delete GMAO_Shared/MAPL_Base/mapl_vlist.pl`

### Strip copyright from Copyrighted Files

Some files in GEOS-5 already have copyrights, so we shouldn't copyright those.

#### FMS

FMS has a copyright, so we can strip ours from that:

`cd /path/to/svn/directory/branches/Ganymed-3_0_p1/src`  
`HandleCopyright.py -s -p GMAO_Shared/GFDL_fms/shared/`

#### Satsim

Using grep, the files that don't have a copyright seem to be (files in **bold**):

`$ cd GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/GEOSradiation_GridComp/GEOSsatsim_GridComp/`  
`$ HandleCopyright.py -s -p .`  
`$ grep -iL copyright * | grep -v svn`  
`actsim`  
`cmor`  
**`geos5_cosp_const.F90`**  
**`geos5_read.f90`**  
**`GEOS_SatsimGridComp.F90`**  
**`GNUmakefile`**  
`llnl`  
**`mcai.data`**  
`quickbeam`

So, we strip the copyright from all the files and add a copyright to ours:

`HandleCopyright.py -s -p .`  
`HandleCopyright.py -f geos5_cosp_const.F90`  
`HandleCopyright.py -f geos5_read.f90`  
`HandleCopyright.py -f GEOS_SatsimGridComp.F90`  
`HandleCopyright.py -f GNUmakefile`  
`HandleCopyright.py -f mcai.data`

#### RRTMG

RRTMG also is external code. So remove the copyright from all the files in the directory, but then re-copyright the GNUmakefiles:

`cd GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/GEOSradiation_GridComp/GEOSirrad_GridComp`  
`HandleCopyright.py -s -p RRTMG/`  
`HandleCopyright.py -f RRTMG/GNUmakefile`  
`HandleCopyright.py -f RRTMG/rrtmg_lw/GNUmakefile`  
`HandleCopyright.py -f RRTMG/rrtmg_lw/gcm_model/GNUmakefile`  
`HandleCopyright.py -f RRTMG/rrtmg_lw/gcm_model/modules/GNUmakefile`  
`HandleCopyright.py -f RRTMG/rrtmg_lw/gcm_model/src/GNUmakefile`

### Copy the CVS Code into the SVN directory

Using plain ol' `cp`, copy the copyrighted CVS into the SVN directory:

`cd /path/to/svn/directory/branches/Ganymed-3_0_p1/src`  
`cp -rv /path/to/cvs/directory/Ganymed-3_0_p1/GEOSagcm/src/* .`

### Stub out nh_core.F90

    NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE

We ***must*** "stub out" `nh_core.F90` in the FV3 code on the SVN. Make sure there are only the interfaces and nothing else.

`$ cd GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model`  
`$ vi nh_core.F90`

Now ***check*** to make sure no code is there!

### Remove the CVS directories

Now remove the CVS directories using `find`:

`find . -type d -name 'CVS' -exec rm -rf {} +`

### Add the files that are new to the branch

You can see all the files that must be added by doing a:

`cd /path/to/svn/directory/branches/Ganymed-3_0_p1/src`  
`svn status | grep "^?"`

What we need to do is add those:

`` svn add `svn status | grep "^?" | awk '{print $2}'` ``

#### Giant Data Files

Note: This operation will blindly add some big tarballs from the Surface Shared directory. For sanity's sake, you should 'svn delete' these from the branch:

`$ cd src/GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/GEOSsurface_GridComp/Shared/Raster/data/MOM`  
`$ svn delete 360x200/grid_spec.nc.gz 120x65/grid_spec.nc.gz 720x410/grid_spec.nc.gz`  
`$ svn st                                                                                                           [discover15:...data/MOM 11:43am]`  
`D       360x200/grid_spec.nc.gz`  
`D       120x65/grid_spec.nc.gz`  
`D       720x410/grid_spec.nc.gz`  
`$ svn commit -m 'geos: Remove big tarballs unneeded by most users. slow on svn'                                    [discover15:...data/MOM 11:43am]`  
`Deleting       MOM/120x65/grid_spec.nc.gz`  
`Deleting       MOM/360x200/grid_spec.nc.gz`  
`Deleting       MOM/720x410/grid_spec.nc.gz`  
  
`Committed revision 244.`

### Once more: CHECK `nh_core.F90`

**CHECK IT!**

### Do a diff between CVS and svn (optional)

If you like, you can do the above copyright work on the CVS checkout and then do a diff. If you did things right, you should only see a diff with `nh_core.F90`:

`$ diff -rq --exclude='.svn' --exclude='CVS' /path/to/svn/directory/branches/Ganymed-3_0_p1/ /path/to/cvs/directory/Ganymed-3_0_p1/GEOSagcm/`

### Commit the new branch

`svn commit -m "geos: Update to code from Ganymed-3_0_p1 CVS checkout"`

### Test compile the new branch

Now make sure the branch can actually be built on discover:

`cd /path/to/model/directory`  
`mkdir Ganymed-3_0_p1-SVN `  
`cd Ganymed-3_0_p1-SVN`  
`svn checkout `[`http://geos5.org/svn/branches/Ganymed-3_0_p1`](http://geos5.org/svn/branches/Ganymed-3_0_p1)` GEOSagcm`  
`cd GEOSagcm/src`  
`make install |& tee make.log`

If there are issues, fix them. Most likely ones are `g5_modules` isn't quite right, or a copyright was put in in the wrong format. Make note of the latter issues since the HandleCopyright.py script needs to handle them correctly.

Make sure to commit all changes to the SVN repo.

### Merge latest code to trunk without reintegrate (if not a feature branch)

Once the code builds, if it's not a feature branch, but the latest code, this should be merged to trunk. In this case, we're going to use [old-style merges](http://svnbook.red-bean.com/en/1.4/svn.branchmerge.commonuses.html). In order to do so, we need to know the revision we copied from the trunk, and the revision that is latest on our branch:

`$ cd /path/to/svn/directory/branches/Ganymed-3_0_p1`  
`$ svn update`  
`At revision 244.`  
`$ svn log --stop-on-copy`  
`------------------------------------------------------------------------`  
`r244 | geos | 2014-01-30 11:48:54 -0500 (Thu, 30 Jan 2014) | 1 line `  
  
`geos: Remove big tarballs unneeded by most users. slow on svn`  
`------------------------------------------------------------------------`  
`r243 | geos | 2014-01-30 11:25:40 -0500 (Thu, 30 Jan 2014) | 1 line `  
  
`geos: Update to code from Ganymed-3_0_p1 CVS checkout`  
`------------------------------------------------------------------------`  
**`r242`**` | geos | 2014-01-30 10:39:43 -0500 (Thu, 30 Jan 2014) | 1 line`  
  
`geos: created Ganymed-3_0_p1 branch`  
`------------------------------------------------------------------------`

Note the value of the revision that was on trunk when we branched. Now we need to do the merge on the trunk and take all updates since that on our branch:

`$ cd /path/to/svn/directory/trunk`  
`$ svn update`  
`At `**`revision 244`**`.`  
  

So, we have to merge from revision 242 to revision 244:

`$ svn merge -r 242:244 `[`http://geos5.org/svn/branches/Ganymed-3_0_p1`](http://geos5.org/svn/branches/Ganymed-3_0_p1)

`$ diff -r --exclude='.svn' /path/to/svn/directory/trunk/src /path/to/svn/directory/branches/Ganymed-3_0_p1/src`

That diff should so no difference.

Now we need to commit with a **VERY SPECIFIC MESSAGE** so that if there are any updates on the branch, we can correctly merge them to trunk.

`$ svn commit -m "geos: Merged branches/Ganymed-3_0_p1 changes r242:244 into the trunk."`

Now the trunk and branches/Ganymed-3_0_p1 should be identical.

`$ svn diff `[`http://geos5.org/svn/trunk`](http://geos5.org/svn/trunk)` `[`http://geos5.org/svn/branches/Ganymed-3_0_p1`](http://geos5.org/svn/branches/Ganymed-3_0_p1)

### Create tag

`svn copy `[`http://geos5.org/svn/trunk`](http://geos5.org/svn/trunk)` `[`http://geos5.org/svn/tags/Ganymed-3_0_p1`](http://geos5.org/svn/tags/Ganymed-3_0_p1)` -m "geos: Create Ganymed-3_0_p1 tag"`

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

## Miscellaneous SVN Activities

### Diffing Two Directories Excluding the .svn Directory

`diff -r --exclude=".svn" sub/dir/one sub/dir/two`

<a href="Category:SI_Team" class="wikilink" title="Category:SI Team">Category:SI Team</a> <a href="Category:SVN" class="wikilink" title="Category:SVN">Category:SVN</a>
