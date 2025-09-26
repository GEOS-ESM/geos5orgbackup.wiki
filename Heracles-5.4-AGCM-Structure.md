---
title: Heracles 5.4 AGCM Structure
last_updated: 2016-09-29T12:28:17+00:00
---
The GEOS-5 AGCM consists of a hierarchy of ESMF gridded components constructed and connected using MAPL. The model's architecture is illustrated in the tree diagram below. Most of the calculations are done by components at the leafs of this tree. The composite components above the leafs serve as connectors, performing specialized connections between the children and producing combined outputs.

Components in green are those that run on the exchange grid. All other components currently run on the atmospheric grid used for the dynamics, except <a href="The_Surface_Gridded_Component" class="wikilink" title="SURFACE">SURFACE</a>, which acts as an interface between the two grids.

<mm><a href="h54p1_agcm_tree.mm" class="wikilink" title="flash|700px|parameters startCollapsedToLevel=3">flash|700px|parameters startCollapsedToLevel=3</a></mm>
