---
title: Heracles 5.4 OGCM Structure
last_updated: 2016-09-29T12:28:39+00:00
---
The GEOS-5 OGCM consists of a hierarchy of ESMF gridded components constructed and connected using MAPL. The model's architecture is illustrated in the tree diagram below. Most of the calculations are done by components at the leafs of this tree. The composite components above the leafs serve as connectors, performing specialized connections between the children and producing combined outputs.

<mm><a href="h54p1_ogcm_tree.mm" class="wikilink" title="flash|700px|parameters startCollapsedToLevel=3">flash|700px|parameters startCollapsedToLevel=3</a></mm>
