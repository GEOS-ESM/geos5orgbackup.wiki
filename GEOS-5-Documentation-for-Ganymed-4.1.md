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

- <a href="Ganymed-4.1-Quick-Start" class="wikilink" title="Ganymed 4.1 Quick Start">Ganymed 4.1 Quick Start</a>: This page describes the minimum steps required to build and run GEOS-5 Ganymed 4.1 on NCCS discover and NAS pleiades. You should successfully complete the steps in these instructions before doing anything more complicated.

<!-- -->

- <a href="Ganymed-4.1-User&#39;s-Guide" class="wikilink" title="Ganymed 4.1 User&#39;s Guide">Ganymed 4.1 User's Guide</a>

<!-- -->

- <a href="Running-a-Suite-of-Forecasts" class="wikilink" title="Running a Suite of Forecasts">Running a Suite of Forecasts</a>

<!-- -->

- <a href="Setting-up-to-create-an-experiment-page-on-GMAO-Intranet" class="wikilink" title="Setting up to create an experiment page on GMAO Intranet">Setting up to create an experiment page on GMAO Intranet</a>

<!-- -->

- <a href="Using-the-SatSim-Gridded-Component-in-Ganymed-4.1" class="wikilink" title="Using the SatSim Gridded Component in Ganymed 4.1">Using the SatSim Gridded Component in Ganymed 4.1</a>

<!-- -->

- <a href="Ganymed-4.1-Single-Column-Model" class="wikilink" title="Ganymed 4.1 Single Column Model">Ganymed 4.1 Single Column Model</a>

<!-- -->

- <a href="Run-GEOS-5-on-NCCS-Haswells" class="wikilink" title="Run GEOS-5 on NCCS Haswells">Run GEOS-5 on NCCS Haswells</a>

## Ganymed 4.1 Documentation

- <a href="Media:GEOS5-doc.pdf" class="wikilink" title="Ganymed 4.1 Developer&#39;s Guide">Ganymed 4.1 Developer's Guide</a> (pdf)

<!-- -->

- <a href="Ganymed-4.1-Boundary-Conditions" class="wikilink" title="Ganymed 4.1 Boundary Conditions">Ganymed 4.1 Boundary Conditions</a>

<!-- -->

- List of Export/Import/Internal states
  - <a href="Ganymed-4.1-states-sorted-by-short-name" class="wikilink" title=" Sorted by short name"> Sorted by short name</a>
  - <a href="Ganymed-4.1-states-sorted-by-component-name" class="wikilink" title=" Sorted by component name"> Sorted by component name</a>

<!-- -->

- <a href="Using-svn-with-the-trac-Repository" class="wikilink" title="Using svn with the trac Repository">Using svn with the trac Repository</a>

<!-- -->

- <a href="GEOS-5-Run-Time-Characteristics-for-Ganymed-4.1" class="wikilink" title="GEOS-5 Run-Time Characteristics for Ganymed 4.1">GEOS-5 Run-Time Characteristics for Ganymed 4.1</a>

<!-- -->

- Hierarchical structure: Below is a (partially folded) view of the Ganymed-4_1 hierarchy where each node is a GridComp. Some of the nodes are folded (marked with a circle at the end) for clarity - clicking the composite node reveals the sub-nodes.

<mm><a href="G40-tree.mm" class="wikilink" title="flash|500px|parameters startCollapsedToLevel=4">flash|500px|parameters startCollapsedToLevel=4</a></mm>
