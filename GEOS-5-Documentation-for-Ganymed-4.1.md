---
title: GEOS-5 Documentation for Ganymed 4.1
last_updated: 2015-08-19T14:47:51+00:00
---
This page lists pages with information on setting up and running GEOS-5 Ganymed 4.1. Earlier and later versions of GEOS-5 may differ in details that, while minor, will require different steps for building and running, so *caveat utilitor*.

----

## ChangeLog Entry

    ==========================================================================
    11Dec2014, Takacs,    CVS Tag: Ganymed-4_1 (non-zero diffs from Ganymed-4_0_p1)
                           Module: GEOSagcm
    ------------------------------------------------------------------------------
    1) Modified default values for drag parameterizations:
          TURBULENCE_C_B: 1.02e-7
          EFFGWORO: 0.25
          SCALE4Z0: 2.
    2) Correction within REGULAR REPLAY now cycles OCEAN and ATMOSPHERE within PREDICTOR step. Previous versions only cycled ATMOSPHERE.

    Restart Changes: none

## Running Ganymed 4.1

- <a href="Ganymed_4.1_Quick_Start" class="wikilink" title="Ganymed 4.1 Quick Start">Ganymed 4.1 Quick Start</a>: This page describes the minimum steps required to build and run GEOS-5 Ganymed 4.1 on NCCS discover and NAS pleiades. You should successfully complete the steps in these instructions before doing anything more complicated.

<!-- -->

- <a href="Ganymed_4.1_User&#39;s_Guide" class="wikilink" title="Ganymed 4.1 User&#39;s Guide">Ganymed 4.1 User's Guide</a>

<!-- -->

- <a href="Running_a_Suite_of_Forecasts" class="wikilink" title="Running a Suite of Forecasts">Running a Suite of Forecasts</a>

<!-- -->

- <a href="Setting_up_to_create_an_experiment_page_on_GMAO_Intranet" class="wikilink" title="Setting up to create an experiment page on GMAO Intranet">Setting up to create an experiment page on GMAO Intranet</a>

<!-- -->

- <a href="Using_the_SatSim_Gridded_Component_in_Ganymed_4.1" class="wikilink" title="Using the SatSim Gridded Component in Ganymed 4.1">Using the SatSim Gridded Component in Ganymed 4.1</a>

<!-- -->

- <a href="Ganymed_4.1_Single_Column_Model" class="wikilink" title="Ganymed 4.1 Single Column Model">Ganymed 4.1 Single Column Model</a>

<!-- -->

- <a href="Run_GEOS-5_on_NCCS_Haswells" class="wikilink" title="Run GEOS-5 on NCCS Haswells">Run GEOS-5 on NCCS Haswells</a>

## Ganymed 4.1 Documentation

- <a href="Media:GEOS5_doc.pdf" class="wikilink" title="Ganymed 4.1 Developer&#39;s Guide">Ganymed 4.1 Developer's Guide</a> (pdf)

<!-- -->

- <a href="Ganymed_4.1_Boundary_Conditions" class="wikilink" title="Ganymed 4.1 Boundary Conditions">Ganymed 4.1 Boundary Conditions</a>

<!-- -->

- List of Export/Import/Internal states
  - <a href="Ganymed_4.1_states_sorted_by_short_name" class="wikilink" title=" Sorted by short name"> Sorted by short name</a>
  - <a href="Ganymed_4.1_states_sorted_by_component_name" class="wikilink" title=" Sorted by component name"> Sorted by component name</a>

<!-- -->

- <a href="Using_svn_with_the_trac_Repository" class="wikilink" title="Using svn with the trac Repository">Using svn with the trac Repository</a>

<!-- -->

- <a href="GEOS-5_Run-Time_Characteristics_for_Ganymed_4.1" class="wikilink" title="GEOS-5 Run-Time Characteristics for Ganymed 4.1">GEOS-5 Run-Time Characteristics for Ganymed 4.1</a>

<!-- -->

- Hierarchical structure: Below is a (partially folded) view of the Ganymed-4_1 hierarchy where each node is a GridComp. Some of the nodes are folded (marked with a circle at the end) for clarity - clicking the composite node reveals the sub-nodes.

<mm><a href="G40_tree.mm" class="wikilink" title="flash|500px|parameters startCollapsedToLevel=4">flash|500px|parameters startCollapsedToLevel=4</a></mm>
