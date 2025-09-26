---
title: The AGCM Gridded Component
last_updated: 2008-06-11T20:46:33+00:00
---
AGCM is the root component of the atmospheric model; it connects its two children, the <a href="The_Dynamics_Gridded_Component" class="wikilink" title="DYNAMICS">DYNAMICS</a> and the <a href="The_Physics_Gridded_Component" class="wikilink" title="COLUMN PHYSICS">COLUMN PHYSICS</a>. The COLUMN PHYSICS consists of components that compute radiative fluxes, turbulent fluxes and surface interactions, the effects of moist processes and of sub-grid scale gravity waves. It also includes chemistry and aerosol packages. The dynamics can use either if the two finite-volume cores.

The components only explicit imports are the analysis tendencies of its upper-air state variable: u, v, T, qv, O3, and p.
