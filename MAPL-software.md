---
title: MAPL software
last_updated: 2014-03-25T17:22:18+00:00
---
Welcome to MAPL, the fastest route to ESMF integration.

MAPL is a software toolkit that allows developers to quickly create componentized software modules that adhere to a common set of standards. It is built on top of the Earth System Modeling Framework ([ESMF](http://earthsystemmodeling.org/)). MAPL is being developed as part of the NASA Modeling, Analysis and Prediciton Program ([MAP](http://map.nasa.gov/)).

MAPL is a software layer and set of conventions to standardize the use of the ESMF. Today, the most complete implementation of MAPL is the code used to create the GEOS-5 modeling and assimilation system. The component tree of GEOS-5 atmospheric model (AGCM) can be found <a href="GEOS-5_AGCM_Overview" class="wikilink" title="here">here</a>. The atmospheric model consists of a hierarchy of numerical and computational modules, each an ESMF Gridded Component. MAPL provides mechanisms to easily write new Gridded Components or to encapsulate, or "wrap", legacy codes as ESMF Gridded Components. It also provides the means to wire the components together into hierarchies. MAPL is mostly decoupled from the components' numerical and computational aspects and as such can be used with arbitrary codes as a simple way to generate an ESMF component interface.

For more details, please refer to the user's guide and tutorial:

- Version: Ganymed-4_0

1.  <a href="Media:MAPL_UsersGuide.pdf" class="wikilink" title="User&#39;s guide">User's guide</a>
2.  <a href="Media:MAPL_Tutorial.pdf" class="wikilink" title="Tutorial">Tutorial</a>
