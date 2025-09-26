---
title: GEOS-5 Documentation for Heracles 4.0
last_updated: 2015-08-19T17:38:23+00:00
---
This page lists pages with information on setting up and running GEOS-5 Heracles 4.0. Earlier and later versions of GEOS-5 may differ in details that, while minor, will require different steps for building and running, so *caveat utilitor*.

**Back to <a href="GEOS-5_User&#39;s_and_Developer&#39;s_Guides" class="wikilink" title="GEOS-5 User&#39;s and Developer&#39;s Guides">GEOS-5 User's and Developer's Guides</a>** ----

## ChangeLog Entry

In `src/Applications/GEOSgcm_App/ChangeLog`:

    ==========================================================================
    19Jun2015, Takacs,    CVS Tag: Heracles-4_0 (non-zero-diff to Heracles-3_0)
                           Module: GEOSagcm
    ------------------------------------------------------------------------------
    1) Added MERRA2-DD option within GOCART Chemistry
    2) Implemented CMPOPS (MERRA-1 and MERRA-2) within Quickplot, plus other plot updates
    3) Modified Constituent Scaling to Preserve Dry Mass Mixing Ratio
    4) Used REAL*8 selectively within Turbulence to preserve Constituent Mass during mixing
    5) Added option for Triangular Truncation within MKIAU
    6) Corrected subtle error related to REPLAY_Q = NO within MKIAU_GridComp
    7) Added feature to write AGCM_IMPORT files during Regular REPLAY.  
       This results in Zero-Diff when using those files to force an EXACT REPLAY.
    8) Merged updates from 2nd-Moment Microphysics, tag: t_HR051815_2M_updated
       Merged updates from branch: b_HR051815_donifan as of June 19, 2015
       (default, zero-diff when not used)
    9) GMIchem: ExtData.rc is now used to import emissions, replacing Chem_UtilMPread.  
       When GMICHEM is the AERO_PROVIDER, the aerosols now populate the AEROSOLS bundle in the AERO state. 
    10) B.Putman's updates to COSP Simulator 
    11) M2R12K FV3 Dynamics
    12) Convert to NC4 Restats automatically

    Restart Changes: none
               Note: Converts to NC4 Restats automatically

## Running Heracles 4.0

- <a href="Heracles_4.0_Quick_Start" class="wikilink" title="Heracles 4.0 Quick Start">Heracles 4.0 Quick Start</a>: This page describes the minimum steps required to build and run GEOS-5 Heracles 4.0 on NCCS discover and NAS pleiades. You should successfully complete the steps in these instructions before doing anything more complicated.

<!-- -->

- <a href="Heracles_4.0_User&#39;s_Guide" class="wikilink" title="Heracles 4.0 User&#39;s Guide">Heracles 4.0 User's Guide</a>

<!-- -->

- <a href="Running_a_Suite_of_Forecasts" class="wikilink" title="Running a Suite of Forecasts">Running a Suite of Forecasts</a>

<!-- -->

- <a href="Setting_up_to_create_an_experiment_page_on_GMAO_Intranet" class="wikilink" title="Setting up to create an experiment page on GMAO Intranet">Setting up to create an experiment page on GMAO Intranet</a>

<!-- -->

- <a href="Using_the_SatSim_Gridded_Component_in_Heracles_4.0" class="wikilink" title="Using the SatSim Gridded Component in Heracles 4.0">Using the SatSim Gridded Component in Heracles 4.0</a>

<!-- -->

- <a href="Heracles_4.0_Single_Column_Model" class="wikilink" title="Heracles 4.0 Single Column Model">Heracles 4.0 Single Column Model</a>

## Heracles 4.0 Documentation

- <a href="Media:GEOS5_doc.pdf" class="wikilink" title="GEOS 5 Developer&#39;s Guide">GEOS 5 Developer's Guide</a> (pdf)

<!-- -->

- <a href="Heracles_4.0_Boundary_Conditions" class="wikilink" title="Heracles 4.0 Boundary Conditions">Heracles 4.0 Boundary Conditions</a>

<!-- -->

- List of Export/Import/Internal states, generated with `src/GMAO_Shared/MAPL_Base/mapl_vlist.py`
  - <a href="Heracles_4.0_states_sorted_by_short_name" class="wikilink" title=" Sorted by short name"> Sorted by short name</a>
  - <a href="Heracles_4.0_states_sorted_by_component_name" class="wikilink" title=" Sorted by component name"> Sorted by component name</a>

<!-- -->

- <a href="Using_svn_with_the_trac_Repository" class="wikilink" title="Using svn with the trac Repository">Using svn with the trac Repository</a>

<!-- -->

- <a href="GEOS-5_Run-Time_Characteristics_for_Heracles_4.0" class="wikilink" title="GEOS-5 Run-Time Characteristics for Heracles 4.0">GEOS-5 Run-Time Characteristics for Heracles 4.0</a>

<!-- -->

- Hierarchical structure: Below is a (partially folded) view of the Ganymed-4_1 hierarchy where each node is a GridComp. Some of the nodes are folded (marked with a circle at the end) for clarity - clicking the composite node reveals the sub-nodes.

<mm><a href="G40_tree.mm" class="wikilink" title="flash|500px|parameters startCollapsedToLevel=4">flash|500px|parameters startCollapsedToLevel=4</a></mm>

---- **Back to <a href="GEOS-5_User&#39;s_and_Developer&#39;s_Guides" class="wikilink" title="GEOS-5 User&#39;s and Developer&#39;s Guides">GEOS-5 User's and Developer's Guides</a>**
