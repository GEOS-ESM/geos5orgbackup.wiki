---
title: GEOS-5 Earth System Modeling and Data Assimilation
last_updated: 2021-03-19T14:47:01+00:00
---
The Goddard Earth Observing System Model, Version 5 (GEOS-5) is a system of models integrated using the Earth System Modeling Framework (ESMF). The GEOS-5 Data Assimilation System (GEOS-5 DAS) integrates the GEOS-5 Atmospheric Global Climate Model (GEOS-5 AGCM) with the Gridpoint Statistical Interpolation (GSI) atmospheric analysis developed jointly with NOAA/NCEP/EMC. The GEOS-5 systems are being developed in the GMAO to support NASA's earth science research in data analysis, observing system modeling and design, climate and weather prediction, and basic research.

*GEOS-5 is supported by NASA's Modeling Analysis and Prediction (MAP) Program.*

## News

- **7 October 2010**. GEOS5 AGCM can now be downloaded through geos5.org subversion repository. <a href="GEOS-5_public_AGCM_Documentation_and_Access" class="wikilink" title="GEOS-5 public AGCM Documentation and Access">GEOS-5 public AGCM Documentation and Access</a>.

<!-- -->

- **2 April 2009**. Documentation section now has an entry describing GEOS-5 configurations used to support specific missions.

<!-- -->

- **16 November 2007**. The GEOS-5 Forecasting System, including a wealth of meteorological and chemical constituents/aerosols, will be supporting the [Arctic Research of the Composition of the Troposphere from Aircraft and Satellites](http://www.espo.nasa.gov/arctas/) (ARCTAS) during the Spring and Summer of 2008. A description of the <a href="GEOS-5_Configuration_for_ARCTAS" class="wikilink" title="GEOS-5 Configuration for ARCTAS">GEOS-5 Configuration for ARCTAS</a> is available.

<!-- -->

- **1 November 2006.** GEOS-5 AGCM Release 1.0 is now available from the MAP Software Repository. This is the first component released from the GEOS-5 System. Climate simulations and DAS integrations have been undertaken with this release and some results are presented in the Results section of this page. See the Release notes for details of this release.

## GEOS-5 Systems

### GEOS Advanced ADAS: Hybrid Ensemble-Variational Data Assimilation System

In its Forward Processing application, the GMAO atmospheric data assimilation system is configured to exercise a hybrid 4D ensemble-variational (4DEnVar) strategy. This system combines the GMAO atmospheric general circulation model <a href="http://geos5.org/wiki/index.php?title=AGCM_Structure_AGCM" class="wikilink" title="http://geos5.org/wiki/index.php?title=AGCM_Structure AGCM">http://geos5.org/wiki/index.php?title=AGCM_Structure AGCM</a> with the jointly-developed GMAO/NCEP Grid-point Statistical Interpolation [GSI](http://www.dtcenter.org/com-GSI/users/) analysis for its hybrid high-resolution analysis. Its supporting ensemble DA relies on the ensemble square-root filter <a href="http://journals.ametsoc.org/doi/abs/10.1175/2007MWR2018.1_EnSRF" class="wikilink" title="http://journals.ametsoc.org/doi/abs/10.1175/2007MWR2018.1 EnSRF">http://journals.ametsoc.org/doi/abs/10.1175/2007MWR2018.1 EnSRF</a> of NOAA/ESRL with adaptations to the software and its science to serve its GMAO-GEOS application.

Further details on the GMAO atmospheric DAS can be found below:

1.  <a href="https://gmao.gsfc.nasa.gov/pubs/docs/Todling1019.pdf_GEOS_Hybrid_ADAS" class="wikilink" title="https://gmao.gsfc.nasa.gov/pubs/docs/Todling1019.pdf GEOS Hybrid ADAS">https://gmao.gsfc.nasa.gov/pubs/docs/Todling1019.pdf GEOS Hybrid ADAS</a>
2.  <a href="GEOS_ADAS_Radiance_Monitoring" class="wikilink" title="GEOS ADAS Radiance Monitoring">GEOS ADAS Radiance Monitoring</a>

## Documentation for Users and Developers

1.  <a href="GEOS_GCM_Documentation_and_Access" class="wikilink" title="GEOS GCM Documentation and Access">GEOS GCM Documentation and Access</a>
2.  <a href="GEOS_User&#39;s_and_Developer&#39;s_Guides" class="wikilink" title="GEOS User&#39;s and Developer&#39;s Guides">GEOS User's and Developer's Guides</a> for GEOS GCM
    - *Current Version*: <a href="Documentation_for_GEOS_GCM_v10" class="wikilink" title="Documentation for GEOS GCM v10">Documentation for GEOS GCM v10</a>
3.  <a href="MAPL_software" class="wikilink" title="MAPL software">MAPL software</a>
4.  <a href="GEOS-5_AGCM_Overview" class="wikilink" title="GEOS-5 AGCM Overview">GEOS-5 AGCM Overview</a>

<!-- -->

1.  <a href="GEOS-5_Brown_Bag_Seminars" class="wikilink" title="GEOS-5 Brown Bag Seminars">GEOS-5 Brown Bag Seminars</a>

<!-- -->

1.  <a href="GEOS-5_Software_Engineering" class="wikilink" title="GEOS-5 Software Engineering">GEOS-5 Software Engineering</a>

<!-- -->

1.  <a href="GEOS-5_Design_Documents" class="wikilink" title="GEOS-5 Design Documents">GEOS-5 Design Documents</a>
2.  **GEOS-5 Configurations for Mission Support**
    - <a href="GEOS-5_Configuration_for_ARCTAS" class="wikilink" title="GEOS-5 Configuration for ARCTAS">GEOS-5 Configuration for ARCTAS</a>
    - <a href="GEOS-5_Configuration_for_GloPac" class="wikilink" title="GEOS-5 Configuration for GloPac">GEOS-5 Configuration for GloPac</a>
    - <a href="GEOS-5_Configuration_for_DISCOVER-AQ" class="wikilink" title="GEOS-5 Configuration for DISCOVER-AQ">GEOS-5 Configuration for DISCOVER-AQ</a>
    - <a href="GEOS-5_Configuration_for_PIESA" class="wikilink" title="GEOS-5 Configuration for PIESA">GEOS-5 Configuration for PIESA</a>
    - <a href="GEOS-5_Configuration_for_AR5" class="wikilink" title="GEOS-5 Configuration for AR5">GEOS-5 Configuration for AR5</a>
3.  **GEOS-5 Configuration for Nature Runs**
    - <a href="Configuration_for_GEOS-5.12_Nature_Run_(Non-hydrostatic,_7km)" class="wikilink" title="Configuration for GEOS-5.12 Nature Run (Non-hydrostatic, 7km)">Configuration for GEOS-5.12 Nature Run (Non-hydrostatic, 7km)</a>
4.  **GEOS-5 Web Services**
    - <a href="GEOS-5_GrADS_Data_Server_(GDS)" class="wikilink" title="GEOS-5 GrADS Data Server (GDS)">GEOS-5 GrADS Data Server (GDS)</a>
5.  **GEOS-5 Validation/Assimilation Data**
    - <a href="GEOS-5_Aerosol_Observations_(AeroObs)" class="wikilink" title="GEOS-5 Aerosol Observations (AeroObs)">GEOS-5 Aerosol Observations (AeroObs)</a>
6.  **GEOS-5 Aerosol Group**
    - <a href="Overview" class="wikilink" title="Overview">Overview</a>
    - <a href="Preliminary_Integrated_Earth_System_Analysis_(PIESA)" class="wikilink" title="Preliminary Integrated Earth System Analysis (PIESA)">Preliminary Integrated Earth System Analysis (PIESA)</a>
    - <a href="GEOS-5_Checkout_and_Build_Instructions" class="wikilink" title="GEOS-5 Checkout and Build Instructions">GEOS-5 Checkout and Build Instructions</a> for PIESA

\#\* <a href="Quick_Fire_Emission_Dataset_(QFED)" class="wikilink" title="Quick Fire Emission Dataset (QFED)">Quick Fire Emission Dataset (QFED)</a>

\#\* <a href="GEOS-5_Modal_Aerosol_Model_(MAM)" class="wikilink" title="GEOS-5 Modal Aerosol Model (MAM)">GEOS-5 Modal Aerosol Model (MAM)</a>

\#\* <a href="Publications" class="wikilink" title="Publications">Publications</a>

1.  **Tools**
    - <a href="RadApp" class="wikilink" title="RadApp">RadApp</a> -- An offline instance of the GEOS-5 radiative transfer module
2.  **General Settings**
    - <a href="History_Control" class="wikilink" title="History Control">History Control</a> -- How to control output from GEOS-5 GCM
3.  <a href="Setting_up_S2Sv3_model" class="wikilink" title="Setting up S2Sv3 model">Setting up S2Sv3 model</a>

## System Validation and Evaluation

1.  <a href="The_September_2010_PIESA/Aerosol_Experiments" class="wikilink" title="The September 2010 PIESA/Aerosol Experiments">The September 2010 PIESA/Aerosol Experiments</a>

## Glossary
