---
title: Merging and Updating the SVN Repository From Ganymed-1 0 p5 To Ganymed-1 0 p5-FV3GPU
last_updated: 2013-02-01T19:11:56+00:00
---
This page will detail information about the merge and update from Ganymed-1_0_p5 to Ganymed-1_0_p5-FV3GPU

## Creating new branch

### Copy trunk to new branch

First, `svn copy` the trunk (or another branch) into a new branch. In this case, Ganymed-1_0_p5 was reintegrated into the trunk, so we can go from that:

`svn copy `[`http://geos5.org/svn/trunk`](http://geos5.org/svn/trunk)` `[`http://geos5.org/svn/branches/Ganymed-1_0_p5-FV3GPU`](http://geos5.org/svn/branches/Ganymed-1_0_p5-FV3GPU)` -m "geos: created Ganymed-1_0_p5-FV3GPU branch"`

Note that this is just a copy, so that means the Ganymed-1_0_p5-FV3GPU branch isn't actually Ganymed-1_0_p5-FV3GPU yet, but the trunk.

### Checkout SVN version of new branch

`cd /path/to/svn/directory`  
`ls`  
`branches/ tags/ trunk/`  
`cd branches/`  
`svn checkout `[`http://geos5.org/svn/branches/Ganymed-1_0_p5-FV3GPU`](http://geos5.org/svn/branches/Ganymed-1_0_p5-FV3GPU)

#### Copy new branch to a SAVE directory (optional)

This is a bit "belt-and-suspenders", but to be sure you don't muck up the "merge" from CVS to SVN, I made a copy of the new branch:

`cp -a Ganymed-1_0_p5-FV3GPU Ganymed-1_0_p5-FV3GPU-SAVE`

### Checkout a CVS copy of the new branch

The next step is to check out the tag that will become the new branch:

`cd /path/to/cvs/directory`  
`mkdir Ganymed-1_0_p5-FV3GPU`  
`cd Ganymed-1_0_p5-FV3GPU`  
`cvs co -r Ganymed-1_0_p5-FV3GPU-physanddyn Ganymed`

### Apply copyright to CVS code

Next, in the CVS branch, run the HandleCopyright.py script:

`cd /path/to/cvs/directory/Ganymed-1_0_p5-FV3GPU/GEOSagcm/src`  
`HandleCopyright.py -p .`

At the moment, we \*think\* the copyright script correctly handles all files, but the proof will be when you try and build the "copyrighted" code. The files that have the greatest chance of getting screwed up are .h files since some in the GEOS-5 GCM are .h files that contain C code (mainly in `GFDL_fms`) and most are .h files that contain Fortran code.

### Copy the CVS Code into the SVN directory

Using plain ol' `cp`, copy the copyrighted CVS into the SVN directory. In this case, we know the differences between the two tags, so it's easier to just copy the new files one by one:

`cd /path/to/svn/directory/branches/Ganymed-1_0_p5-FV3GPU/src`

Then copy:

`g5_modules`  
`parallel_build.csh`  
`Applications/GEOSgcm_App/gcm_setup`  
`Config/ESMA_arch.mk`  
`Config/ESMA_base.mk`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOS_AgcmGridComp.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GNUmakefile`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/FV_StateMod.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/GNUmakefile`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/animate.csh`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/gmake.j`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/plot.csh`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/run.j`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/fv_cudafor.h`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/path_names`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/a2b_edge.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/dyn_core.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/fv_control.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/fv_dynamics.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/fv_grid_utils.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/fv_mapz.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/fv_sg.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/fv_tracer2d.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/nwp_nudge.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/sw_core.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/tp_core.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/tp_core_cuda.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/tools/fv_grid_tools.F90`  
`GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/tools/fv_timing.F90`  
`GMAO_Shared/GFDL_fms/shared/include/fms_platform.h`

### Remove the CVS directories

Now remove the CVS directories using `find`:

`find . -type d -name 'CVS' -exec rm -rf {} +`

### Strip copyright from Copyrighted Files

Some files in GEOS-5 already have copyrights, so we shouldn't copyright those.

#### FMS

FMS has a copyright, so we can strip ours from that:

`cd /path/to/svn/directory/branches/Ganymed-1_0_p5-FV3GPU/src`  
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

### Stub out nh_core.F90

    NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE NOTE

We ***must*** "stub out" `nh_core.F90` in the FV3 code on the SVN. To do so, we leave only the interfaces and nothing else.

`$ cd GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model`  
`$ cp ~/nh_core.F90.stubs.forG10p4 nh_core.F90`

Now ***check*** to make sure no code is there!

### Add the files that are new to the branch

You can see all the files that must be added by doing a:

`cd /path/to/svn/directory/branches/Ganymed-1_0_p5/src`  
`svn status | grep "^?"`

What we need to do is add those:

`` svn add `svn status | grep "^?" | awk '{print $2}'` ``

### Once more: CHECK `nh_core.F90`

**CHECK IT!**

### Do a diff between CVS and svn (optional)

If you like, you can do the above copyright work on the CVS checkout and then do a diff. If you did things right, you should only see a diff with `nh_core.F90`:

`$ diff -rq --exclude='.svn' --exclude='CVS' /path/to/svn/directory/branches/Ganymed-1_0_p5 /path/to/cvs/directory/Ganymed-1_0_p5/GEOSagcm/src/`  
`Files ./GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/nh_core.F90`  
`and /discover/swdev/mathomp4/Models/Ganymed1_0_p5/GEOSagcm/src//GEOSgcs_GridComp/GEOSgcm_GridComp/GEOSagcm_GridComp/`  
`  GEOSsuperdyn_GridComp/FVdycoreCubed_GridComp/fvdycore/model/nh_core.F90 differ`

### Commit the new branch

`svn commit -m "geos: Update to code from Ganymed-1_0_p5 CVS checkout"`

### Test compile the new branch

Now make sure the branch can actually be built on discover:

`cd /path/to/model/directory`  
`mkdir Ganymed-1_0_p5-SVN `  
`cd Ganymed-1_0_p5-SVN`  
`svn checkout `[`http://geos5.org/svn/branches/Ganymed-1_0_p5`](http://geos5.org/svn/branches/Ganymed-1_0_p5)` GEOSagcm`  
`cd GEOSagcm/src`  
`make install |& tee make.log`

If there are issues, fix them. Most likely ones are `g5_modules` isn't quite right, or a copyright was put in in the wrong format. Make note of the latter issues since the HandleCopyright.py script needs to handle them correctly.

Make sure to commit all changes to the SVN repo.

### Merge latest code to trunk without reintegrate (if not a feature branch)

Once the code builds, if it's not a feature branch, but the latest code, this should be merged to trunk. In this case, we're going to use [old-style merges](http://svnbook.red-bean.com/en/1.4/svn.branchmerge.commonuses.html). In order to do so, we need to know the revision we copied from the trunk, and the revision that is latest on our branch:

`$ cd /path/to/svn/directory/branches/Ganymed-1_0_p5`  
`$ svn update`  
`At revision 86.`  
`$ svn log --stop-on-copy`  
`------------------------------------------------------------------------`  
`r86 | geos | 2013-02-01 13:11:30 -0500 (Fri, 01 Feb 2013) | 1 line`  
  
`geos: Merge latest changes from CVS Ganymed-1_0_p5 to Applications/GEOSgcm_App/gcm_setup`  
`------------------------------------------------------------------------`  
`r85 | geos | 2013-02-01 12:45:18 -0500 (Fri, 01 Feb 2013) | 1 line`  
  
`geos: commit additions to GEOS_Util/plots directory for Ganymed-1_0_p5`  
`------------------------------------------------------------------------`  
`r84 | geos | 2013-02-01 09:59:08 -0500 (Fri, 01 Feb 2013) | 1 line`  
  
`geos: Update to code from Ganymed-1_0_p5 CVS checkout as of 2013FEB01 0958`  
`------------------------------------------------------------------------`  
**`r83`**` | geos | 2013-02-01 07:50:19 -0500 (Fri, 01 Feb 2013) | 1 line`  
  
`geos: created Ganymed-1_0_p5 branch`  
`------------------------------------------------------------------------`

Note the value of the revision that was on trunk when we branched. Now we need to do the merge on the trunk and take all updates since that on our branch:

`$ cd /path/to/svn/directory/trunk`  
`$ svn update`  
`At `**`revision 86`**`.`  

So, we have to merge from revision 83 to revision 86:

`$ svn merge -r 83:86 `[`http://geos5.org/svn/branches/Ganymed-1_0_p5`](http://geos5.org/svn/branches/Ganymed-1_0_p5)  
`--- Merging r84 through r86 into '.':`  
`U    src/Config/protex`  
`U    src/Applications/GEOSgcm_App/gcm_run.j`  
`U    src/Applications/GEOSgcm_App/AGCM.rc.tmpl`  
`...`  
`$ diff -r --exclude='.svn' /path/to/svn/directory/trunk/src /path/to/svn/directory/branches/Ganymed-1_0_p5/src`

That diff should so no difference.

Now we need to commit with a **VERY SPECIFIC MESSAGE** so that if there are any updates on the branch, we can correctly merge them to trunk.

`$ svn commit -m "geos: Merged branches/Ganymed-1_0_p5 changes r83:86 into the trunk."`

Now the trunk and branches/Ganymed-1_0_p5 should be identical.

`$ svn diff `[`http://geos5.org/svn/trunk`](http://geos5.org/svn/trunk)` `[`http://geos5.org/svn/branches/Ganymed-1_0_p5`](http://geos5.org/svn/branches/Ganymed-1_0_p5)

### Create tag

`svn copy `[`http://geos5.org/svn/trunk`](http://geos5.org/svn/trunk)` `[`http://geos5.org/svn/tags/Ganymed-1_0_p5`](http://geos5.org/svn/tags/Ganymed-1_0_p5)` -m "geos: Create Ganymed-1_0_p5 tag from trunk at r87"`

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

## Miscellaneous SVN Activities

### Diffing Two Directories Excluding the .svn Directory

`diff -r --exclude=".svn" sub/dir/one sub/dir/two`

<a href="Category:SI_Team" class="wikilink" title="Category:SI Team">Category:SI Team</a> <a href="Category:SVN" class="wikilink" title="Category:SVN">Category:SVN</a>
