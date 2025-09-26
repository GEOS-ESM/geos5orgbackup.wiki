---
title: GEOS-5 Documentation for Icarus 3.1
last_updated: 2017-11-28T16:21:49+00:00
---
\_\_FORCETOC\_\_ This page lists pages with information on setting up and running GEOS-5 Icarus 3.1. Earlier and later versions of GEOS-5 may differ in details that, while minor, will require different steps for building and running, so *caveat utilitor*.

**Back to <a href="GEOS-5_User&#39;s_and_Developer&#39;s_Guides" class="wikilink" title="GEOS-5 User&#39;s and Developer&#39;s Guides">GEOS-5 User's and Developer's Guides</a>** ----

## ChangeLog Entry

In `src/Applications/GEOSgcm_App/ChangeLog`:

    ==========================================================================
    ---------, Takacs,    CVS Tag: Icarus-3_1 (zero-diff to Icarus-3_0 when NOT running NewLand)
                           Module: GEOSagcm
    ------------------------------------------------------------------------------
    1) Implement Code to enable option for running NewLand


    ==========================================================================
    04Oct2017, Takacs,    CVS Tag: Icarus-3_0 (non-zero diff to Icarus-2_0_p1)
                           Module: GEOSagcm
    ------------------------------------------------------------------------------
    1) Implement R8 version of FV3 VLAB p3 dynamics. Note, current R4 version loses Dry-Mass. R8 version conserves.
    2) Updated Single-Moment Physics (MOIST Processes)
    3) AGCM now runs RRTMG Shortwave Radiation and Chou-Suarez Longwave Radiation by default (NOTE: cannot use old solar_internal restarts)
    4) Implement cubic time-interpolation option for MKIAU in REPLAY (Default: Linear)
    5) Updates to MAPL_Base and MAPL_cfio
    6) Updates to QuickPlots
    7) Implement bugfix to cloudnew.F90 as in Icarus-1_0_p2
    8) Changed Dry-Mass value in rs_scale.F90 from 983.24 mb (MERRA-2 value) to 983.05 mb due to use of GMTED topography.
       Mean TOPO difference:  1.58436898227561 meters
       Note: 983.05 mb is very similar to value based on ERA-Interim data.
    9) Modified GEOS_TurbulenceGridComp.F90 with more REAL*8 code to improve Dry-Mass Conservation
    10) Due to updated FVCORE, GWD BGSTRESSMAX Default changed from 1.2 to 0.9 for 72-levels (Note: 132-levels probably requires re-tuning).

    NOTE:  Regular REPLAY to itself FAILS under certain Predictor/Corrector configurations.
          (Reason UNKNOWN)  P3_C6 and P0_C1 seem to work properly.

    Restart Changes: YES
                     RRTMG requires new solar_internal restart.
                     Simply delete old restart, and bootstrap new RRTMG restart.


    ==========================================================================
    24Aug2017, Takacs,    CVS Tag: Icarus-2_0_p1 (non-zero diff to Icarus-2_0)
                           Module: GEOSagcm
    ------------------------------------------------------------------------------
    1) Implement bugfix to cloudnew.F90.
       A "typo" error was introduced into Icarus-1_0 when incorporating Tag: mjs100__msuarez to inhibit SNOW during thunderstorms.
       The impact of the error directly affected cloud-liquid water and low-level optical depths.
    2) Changed Dry-Mass value in rs_scale.F90 from 983.24 mb (MERRA-2 value) to 983.05 mb due to use of GMTED topography.
       Mean TOPO difference:  1.58436898227561 meters
       Note: 983.05 mb is very similar to value based on ERA-Interim data.

    Restart Changes: none


    ==========================================================================
    12Jun2017, Takacs,    CVS Tag: Icarus-2_0 (non-zero diff to Icarus-1_0_p1)
                           Module: GEOSagcm
    ------------------------------------------------------------------------------
    1) Updates from E.Nielsen to remove TR dependence on GMI.
    2) GMI Updates to Stratospheric ICE fall speeds.
    3) Introduce new terminology for Regular REPLAY (REPLAY_PREDICTOR, REPLAY_CORRECTOR, etc.)
    4) Implement Anton's 2-Phase GOCART Tag: asd-Icarus-UNSTABLE-a3
    5) Modified PHYSICS dry-mass dwdt calculation to reduce roundoff error
    6) Implement Ensemble AMIP (EMIP) strategy within gcm_run.j
    7) Modified MKIAU to allow creating Increments on BKG grid.  Default is: GRIDINC = ANA

    Restart Changes: YES
            Additional IMPORT Restart: gocart_import_rst (Bootstrappable)


    ==========================================================================
    10Apr2017, Takacs,    CVS Tag: Icarus-1_0_p1 (non-zero diff to Icarus-1_0)
                           Module: GEOSagcm
    ------------------------------------------------------------------------------
    1) Implement fix to stop the convective transport of the NI tracers by RAS.
       RAS is producing negative constituents which may cause the Radiation to crash when GOCART is not called on the HeartBeat.
    2) Implement essentially zero-diff updates from Pete Colarco for CO.  (Anton's tag: asd-Icarus-UNSTABLE-a0)
       Differences arising from change in order-of-operations.
    3) Implement fix for the liquid radii limits as well as integrated Dongmin's ICEFLAG=4 changes for MODIS C6
    4) Move to using MPT.

    Restart Changes: none


    ==========================================================================
    28Mar2017, Takacs,    CVS Tag: Icarus-1_0 (non-zero diff to Heracles-5_4_p3)
                           Module: GEOSagcm
    ------------------------------------------------------------------------------
    1) Modified Constraints to NOT include QV updates from Chemistry
    2) Modified Constraints to act only where mass in layer has changed
    3) Update Eric Nielson's Chemistry to tag: Heracles-5_4_p3_JEN_GMI-r2 (-r3 for TR directory)
    4) Minor modification to GEOS_GcmGridComp.F90 to allow for Regular REPLAY of 4DIAU algorithm
    5) Zero-diff Update to Anton Tag: asd-Heracles-UNSTABLE+multi_dust-a3
    6) Implement Anton's Tag for GOCART Alarms: asd-Heracles-UNSTABLE+H2O2_HNO3_RECYCLE_ALARMS
    7) Hardwire SOLAR_DT, IRRAD_DT, GOCART_DT to 3600
    8) Implement Icarus Boundary Area to use GMTED TOPO data.
    9) Updated and re-tuned GWD and Turbulence for used with Icarus/GMTED TOPO variances.
    10) Added NUDGING option for Regular REPLAY.
    11) Incorporated EnADAS-5_16_7p1 updates for Chem_Aod.F90 and GOCART_GridComp.F90
    12) Updated Tag: mjs100__msuarez of cloudnew.F90 to inhibit SNOW during thunderstorms.
    13) Modified AREAMEAN calls to use fast method. This regresses correctly, but needs testing for 
        dry mass conservation.
    14) Modified defaults for GWD Parameters: BGSTRESSMAX=2.25 and PGWV=8 for LM=132 case.
    15) Modified CAPE diagnostic and Bouyancy calculation in MOIST.
    16) Re-introduce code in GOCART to compute GOCART_REFERENCE_TIME based on GOCART_DT and HEARTBEAT.

    Restart Changes: YES. ALL RESTARTS require require REGRIDDING (or BOOTSTRAP) to new Topography


    ==========================================================================
    Nov092016, Takacs,    CVS Tag: Heracles-5_4_p3 (non-zero diff to Heracles-5_4_p2)
                           Module: GEOSagcm
    ------------------------------------------------------------------------------
    1) Added emission factors for sea salt and dust at C720 and finer resolutions
    2) A variety of fixes for memory leaks.
    3) Update StratChem to tag: Heracles-5_4_p2_JEN_SC
    4) Updates to QUICKPLOT

    Restart Changes: none

## Running Icarus 3.1

- <a href="Icarus_3.1_Quick_Start" class="wikilink" title="Icarus 3.1 Quick Start">Icarus 3.1 Quick Start</a>: This page describes the minimum steps required to build and run GEOS-5 Icarus 3.1 on NCCS discover and NAS pleiades. You should successfully complete the steps in these instructions before doing anything more complicated.

<!-- -->

- <a href="Icarus_3.1_User&#39;s_Guide" class="wikilink" title="Icarus 3.1 User&#39;s Guide">Icarus 3.1 User's Guide</a>

<!-- -->

- <a href="Regridding_Restarts_for_Icarus_3.1" class="wikilink" title="Regridding Restarts for Icarus 3.1">Regridding Restarts for Icarus 3.1</a>

<!-- -->

- <a href="Using_the_ExtData_component" class="wikilink" title="Using the ExtData component">Using the ExtData component</a>

<!-- -->

- <a href="Running_a_Suite_of_Forecasts" class="wikilink" title="Running a Suite of Forecasts">Running a Suite of Forecasts</a>

<!-- -->

- <a href="Setting_up_to_create_an_experiment_page_on_GMAO_Intranet" class="wikilink" title="Setting up to create an experiment page on GMAO Intranet">Setting up to create an experiment page on GMAO Intranet</a>

<!-- -->

- <a href="Using_the_SatSim_Gridded_Component_in_Icarus" class="wikilink" title="Using the SatSim Gridded Component in Icarus">Using the SatSim Gridded Component in Icarus</a>

<!-- -->

- <a href="Icarus_Single_Column_Model" class="wikilink" title="Icarus Single Column Model">Icarus Single Column Model</a>

## Icarus 3.1 Documentation

- <a href="Media:GEOS5_doc.pdf" class="wikilink" title="GEOS 5 Developer&#39;s Guide">GEOS 5 Developer's Guide</a> (pdf)
- List of Export/Import/Internal states, generated with `src/GMAO_Shared/MAPL_Base/mapl_vlist.py`
  - <a href="Icarus_3.1_states_sorted_by_short_name" class="wikilink" title=" Sorted by short name"> Sorted by short name</a>
  - <a href="Icarus_3.1_states_sorted_by_component_name" class="wikilink" title=" Sorted by component name"> Sorted by component name</a>

<!-- -->

- <a href="Using_svn_with_the_trac_Repository" class="wikilink" title="Using svn with the trac Repository">Using svn with the trac Repository</a>

<!-- -->

- <a href="GEOS-5_Run-Time_Characteristics" class="wikilink" title="GEOS-5 Run-Time Characteristics">GEOS-5 Run-Time Characteristics</a>

<!-- -->

- Hierarchical structure: Below is a (partially folded) view of the Icarus 3.1 hierarchy where each node is a GridComp. Some of the nodes are folded (marked with a circle at the end) for clarity - clicking the composite node reveals the sub-nodes.

<mm><a href="i31_tree.mm" class="wikilink" title="flash|500px|parameters startCollapsedToLevel=4">flash|500px|parameters startCollapsedToLevel=4</a></mm>

---- **Back to <a href="GEOS-5_User&#39;s_and_Developer&#39;s_Guides" class="wikilink" title="GEOS-5 User&#39;s and Developer&#39;s Guides">GEOS-5 User's and Developer's Guides</a>**
