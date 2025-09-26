---
title: Jason 3.0 states sorted by component name
last_updated: 2019-05-20T18:34:53+00:00
---
\_\_FORCETOC\_\_

### Import States (1543)

| Name | Component | Units | Dim | Long name |
|----|----|----|----|----|
| OHSTRAT | AChem | mol mol-1 | xyz | Hydroxyl radical |
| O3P | AChem | mol mol-1 | xyz | O triplet P |
| OCS_JRATE | AChem | s-1 | xyz | OCS photolysis rates |
| AREA | AChem | m2 | xy | Cell area |
| AIRDENS | AChem | kg m-3 | xyz | Air density |
| T | AChem | K | xyz | Air Temperature (from Dynamics) |
| DELP | AChem | Pa | xyz | Pressure Thickness |
| PLE | AChem | Pa | xyz | Edge pressure |
| ZLE | AChem | m | xyz | Edge heights |
| RH2 | AChem | 1 | xyz | Relative humidity after moist |
| Q | AChem | kg kg-1 | xyz | Specific humidity |
| QLTOT | AChem | kg kg-1 | xyz | Mass fraction of cloud liquid water |
| QCTOT | AChem | kg kg-1 | xyz | Mass fraction of total cloud water |
| FCLD | AChem | 1 | xyz | Cloud fraction for radiation |
| QL | AChem | kg kg-1 | xyz | Cloud liquid for radiation |
| TROPP | AChem | Pa | xy | Tropopause pressure based on blended estimate |
| TS | AChem | K | xy | Surface skin temperature |
| U10N | AChem | m s-1 | xy | Equivalent neutral 10 meter eastward wind |
| V10N | AChem | m s-1 | xy | Equivalent neutral 10 meter northward wind |
| FROCEAN | AChem | 1 | xy | Fraction of ocean |
| FRLAND | AChem | 1 | xy | Fraction of land |
| FRLAKE | AChem | 1 | xy | Fraction of lake |
| FRLANDICE | AChem | 1 | xy | Fraction of land ice |
| LWI | AChem | 1 | xy | Land-water-ice flags |
| USTAR | AChem | m s-1 | xy | Surface (friction) velocity scale |
| SH | AChem | Wm2 | xy | Sensible heat flux |
| Z0H | AChem | m | xy | Surface roughness for heat |
| ZPBL | AChem | m | xy | Height of PBL |
| OH | AChem | mol mol-1 | xyz | Hydroxyl radical (OH) |
| NO3 | AChem | mol mol-1 | xyz | Nitrogen trixide (NO3) |
| H2O2 | AChem | mol mol-1 | xyz | Hydrogen peroxide (H2O2) |
| O3 | AChem | kg kg-1 | xyz | Ozone (mass mixing ratio) |
| DMS_CONC_OCEAN | AChem | nmol L-1-1 | xy | Surface seawater concentration of DMS |
| SO2_EMIS_FIRES | AChem | kg m-2 s-1 | xy | SO2 emissions from biomass burning |
| SO2_EMIS_NONENERGY | AChem | kg m-2 s-1 | xy | SO2 emissions from non-energy sectors |
| SO2_EMIS_ENERGY | AChem | kg m-2 s-1 | xy | SO2 emissions from energy sector |
| SO2_EMIS_SHIPPING | AChem | kg m-2 s-1 | xy | SO2 emissions from shipping sector |
| SO2_EMIS_AIRCRAFT_LTO | AChem | kg m-2 s-1 | xy | SO2 emissions from aviation (LTO layer) |
| SO2_EMIS_AIRCRAFT_CDS | AChem | kg m-2 s-1 | xy | SO2 emissions from aviation (CDS layer) |
| SO2_EMIS_AIRCRAFT_CRS | AChem | kg m-2 s-1 | xy | SO2 emissions from aviation (CRS layer) |
| NH3_EMIS | AChem | kg m-2 s-1 | xy | NH3 emissions - all sectors excluding biomass burning |
| NH3_EMIS_FIRE | AChem | kg m-2 s-1 | xy | NH3 emissions - biomass burning |
| SOAG_EMIS | AChem | m-2 s-1 | xy | SOA(gas) surface emissions |
| CO_BIOMASS | AChem | kg m-2 s-1 | xy | CO Biomass Burning Emissions |
| CO_BF | AChem | kg m-2 s-1 | xy | CO Biofuel Emissions |
| CO_FS | AChem | kg m-2 s-1 | xy | CO Fossil Fuel Emissions |
| DUDT | ARIESg3 | m s-2 | xyz | eastward wind tendency |
| DVDT | ARIESg3 | m s-2 | xyz | northward wind tendency |
| DTDT | ARIESg3 | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DQVANA | ARIESg3 | kg kg-1 | xyz | specific humidity vapor increment from analysis |
| DQLANA | ARIESg3 | kg kg-1 | xyz | specific humidity liquid increment from analysis |
| DQIANA | ARIESg3 | kg kg-1 | xyz | specific humidity ice increment from analysis |
| DOXANA | ARIESg3 | kg kg-1 | xyz | ozone increment from analysis |
| DPEDT | ARIESg3 | Pa s-1 | xyz | edge pressure tendency |
| PHIS | ARIESg3 | m+2 s-2 | xy | surface geopotential height |
| TRADV | ARIESg3 | unknown | xy | advected quantities |
| MFX | AdvCore | Pa m+2 s-1 | xyz | pressure weighted eastward mass flux |
| MFY | AdvCore | Pa m+2 s-1 | xyz | pressure weighted northward mass flux |
| CX | AdvCore |  | xyz | eastward accumulated courant number |
| CY | AdvCore |  | xyz | northward accumulated courant number |
| PLE0 | AdvCore | Pa | xyz | pressure at layer edges before advection |
| PLE1 | AdvCore | Pa | xyz | pressure at layer edges after advection |
| TRADV | AdvCore | unknown | xyz | advected quantities |
| DUDT | Agcm | m s-1 | xyz | eastward wind analysis increment |
| DVDT | Agcm | m s-1 | xyz | northward wind analysis increment |
| DTDT | Agcm | K | xyz | temperature analysis increment |
| DPEDT | Agcm | Pa | xyz | edge pressure analysis increment |
| DQVDT | Agcm | kg kg-1 | xyz | specific humidity analysis increment |
| DO3DT | Agcm | mol mol-1 | xyz | ozone analysis increment |
| DTSDT | Agcm | K | xy | skin temperature increment |
| UNKNOWN | BC | 1 | xy | source species |
| UNKNOWN | BC | 1 | xy | source species |
| UNKNOWN | BC | 1 | xy | source species |
| UNKNOWN | BC | 1 | xy | source species |
| UNKNOWN | BC | 1 | xy | source species |
| UNKNOWN | BC | 1 | xy | bc aviation lto |
| UNKNOWN | BC | 1 | xy | bc aviation cds |
| UNKNOWN | BC | 1 | xy | bc aviation crs |
| UNKNOWN | BC | 1 | xy | bc nei bot |
| UNKNOWN | BC | 1 | xy | bc nei top |
| UNKNOWN | BRC | 1 | xy | source species |
| UNKNOWN | BRC | 1 | xy | source species |
| UNKNOWN | BRC | 1 | xy | source species |
| UNKNOWN | BRC | 1 | xy | source species |
| UNKNOWN | BRC | 1 | xy | source species |
| UNKNOWN | BRC | 1 | xy | source species |
| UNKNOWN | BRC | 1 | xy | brc aviation lto |
| UNKNOWN | BRC | 1 | xy | brc aviation cds |
| UNKNOWN | BRC | 1 | xy | brc aviation crs |
| UNKNOWN | BRC | kg m-3 s-1 | xyz | SOA from Anthropogenic and biomass burning VOC |
| UNKNOWN | BRC | 1 | xy | brc nei bot |
| UNKNOWN | BRC | 1 | xy | brc nei top |
| ZLE | CARMA | m | xyz | Layer interface geopot height |
| PLE | CARMA | Pa | xyz | Layer interface pressure |
| Q | CARMA | kg kg-1 | xyz | Specific Humidity |
| RH2 | CARMA | 1 | xyz | Relative Humidity after Moist |
| T | CARMA | K | xyz | Air Temperature (from Dynamics) |
| AIRDENS | CARMA | kg m-3 | xyz | Air density |
| USTAR | CARMA | m s-1 | xy | Friction Speed |
| U10M | CARMA | m s-1 | xy | EW 10-meter wind speed |
| V10M | CARMA | m s-1 | xy | NS 10-meter wind speed |
| ZPBL | CARMA | m | xy | PBL Height |
| Z0H | CARMA | m | xy | Roughness Length for Heat |
| SH | CARMA | W m-2 | xy | Sensible Heat Flux |
| NCN_PRCP | CARMA | kg m-2 s-1 | xy | Non-convective Precipitation |
| CN_PRCP | CARMA | kg m-2 s-1 | xy | Surface Conv. rain flux needed by land |
| LWI | CARMA | 1 | xy | Land Ocean Ice Mask |
| FROCEAN | CARMA | 1 | xy | Ocean fraction |
| FRLAKE | CARMA | 1 | xy | Lake fraction |
| FRLAND | CARMA | 1 | xy | Land fraction |
| FRACI | CARMA | 1 | xy | Ice fraction |
| WET1 | CARMA | 1 | xy | Surface Soil Wetness |
| AREA | CARMA | m2 | xy | agrid cell area |
| CNV_MFD | CARMA | kg m-2 s-1 | xyz | detraining mass flux |
| CNV_MFC | CARMA | kg m-2 s-1 | xyz | cumulative mass flux |
| CNV_QC | CARMA | kg kg-1 | xyz | grid mean convective condensate |
| U | CARMA | m s-1 | xyz | Eastward (EW) wind |
| V | CARMA | m s-1 | xyz | Northward (NS) wind |
| PFI_LSAN | CARMA | kg m-2 s-1 | xyz | 3D flux of ice nonconvective precipitation |
| PFL_LSAN | CARMA | kg m-2 s-1 | xyz | 3D flux of liquid nonconvective precipitation |
| CARMA_DU_SRC | CARMA | 1 | xy | dust source efficiency |
| CARMA_SM_BIOMASS | CARMA | 1 | xy | smoke biomass burning |
| CARMA_SM_BIOFUEL | CARMA | 1 | xy | smoke biofuel |
| CARMA_SM_ANTEOC1 | CARMA | 1 | xy | smoke anthro (1) |
| CARMA_SM_ANTEOC2 | CARMA | 1 | xy | smoke anthro (2) |
| CARMA_SM_SHIP | CARMA | 1 | xy | smoke ship |
| CARMA_OC_TERPENE | CARMA | kg m-2 s-1 | xy | monoterpene emissions |
| pSOA_ANTHRO_VOC | CARMA | kg m-3 s-1 | xyz | SOA production anthropogenic VOC |
| pSOA_BIOB_VOC | CARMA | kg m-3 s-1 | xyz | SOA production biomass burning VOC |
| PSO4TOT | CARMA | kg m-2 s-1 | xyz | so4- production from chemistry |
| CFC12 | CFC | kg s-1 m-2 | xy | CFC 12 Emissions |
| CH4_regionMask | CH4 | 1 | xy | source species |
| CH4_sfcFluxiname | CH4 | 1 | xy | source species |
| CH4_ohiname | CH4 | 1 | xyz | source species |
| ALW | CICE4ColumnPhys | W m-2 | tile | linearization of surface upwelling longwave flux |
| BLW | CICE4ColumnPhys | W m-2 K-1 | tile | linearization of surface upwelling longwave flux |
| LWDNSRF | CICE4ColumnPhys | W m-2 | tile | surface downwelling longwave flux |
| DRPAR | CICE4ColumnPhys | W m-2 | tile | surface downwelling par beam flux |
| DFPAR | CICE4ColumnPhys | W m-2 | tile | surface downwelling par diffuse flux |
| DRNIR | CICE4ColumnPhys | W m-2 | tile | surface downwelling nir beam flux |
| DFNIR | CICE4ColumnPhys | W m-2 | tile | surface downwelling nir diffuse flux |
| DRUVR | CICE4ColumnPhys | W m-2 | tile | surface downwelling uvr beam flux |
| DFUVR | CICE4ColumnPhys | W m-2 | tile | surface downwelling uvr diffuse flux |
| EVAP | CICE4ColumnPhys | kg m-2 s-1 | tile | evaporation |
| SH | CICE4ColumnPhys | W m-2 | tile | upward sensible heat flux |
| TAUX | CICE4ColumnPhys | N m-2 | tile | eastward surface stress |
| TAUY | CICE4ColumnPhys | N m-2 | tile | northward surface stress |
| DEVAP | CICE4ColumnPhys | kg m-2 s-1 | tile | derivative of evaporation |
| DSH | CICE4ColumnPhys | W m-2 | tile | derivative of upward sensible heat flux |
| SNO | CICE4ColumnPhys | kg m-2 s-1 | tile | snowfall |
| TA | CICE4ColumnPhys | K | tile | surface air temperature |
| QA | CICE4ColumnPhys | kg kg-1 | tile | surface air specific humidity |
| UU | CICE4ColumnPhys | m s-1 | tile | surface wind speed |
| UWINDLMTILE | CICE4ColumnPhys | m s-1 | tile | levellm uwind |
| VWINDLMTILE | CICE4ColumnPhys | m s-1 | tile | levellm vwind |
| DZ | CICE4ColumnPhys | m | tile | surface layer height |
| PS | CICE4ColumnPhys | Pa | tile | surface pressure |
| PCU | CICE4ColumnPhys | kg m-2 s-1 | tile | liquid water convective precipitation |
| PLS | CICE4ColumnPhys | kg m-2 s-1 | tile | liquid water large scale precipitation |
| THATM | CICE4ColumnPhys | K | tile | effective surface skin temperature |
| QHATM | CICE4ColumnPhys | kg kg-1 | tile | effective surface specific humidity |
| UHATM | CICE4ColumnPhys | m s-1 | tile | effective surface zonal velocity |
| VHATM | CICE4ColumnPhys | m s-1 | tile | effective surface meridional velocity |
| CTATM | CICE4ColumnPhys | kg m-2 s-1 | tile | surface exchange coefficient for heat |
| CQATM | CICE4ColumnPhys | kg m-2 s-1 | tile | surface exchange coefficient for moisture |
| CMATM | CICE4ColumnPhys | kg m-2 s-1 | tile | surface exchange coefficient for momentum |
| FRACICE | CICE4ColumnPhys | 1 | tile | ice covered fraction of tile |
| UW | CICE4ColumnPhys | m s-1 | tile | zonal velocity of surface water |
| UI | CICE4ColumnPhys | m s-1 | tile | zonal velocity of surface ice |
| VW | CICE4ColumnPhys | m s-1 | tile | meridional velocity of surface water |
| VI | CICE4ColumnPhys | m s-1 | tile | meridional velocity of surface ice |
| SS_FOUND | CICE4ColumnPhys | psu | tile | foundation salinity for interface layer |
| TS_FOUND | CICE4ColumnPhys | K | tile | foundation temperature for interface layer |
| FRZMLT | CICE4ColumnPhys | W m-2 | tile | freeze melt potential |
| TAUXBOT | CICE4ColumnPhys | N m-2 | tile | eastward stress at base of ice |
| TAUYBOT | CICE4ColumnPhys | N m-2 | tile | northward stress at base of ice |
| UUA | CICE4ColumnPhys | m s-1 | tile | interpolated effective surface zonal velocity |
| VVA | CICE4ColumnPhys | m s-1 | tile | interpolated effective surface meridional velocity |
| FRACICE | CICEDyna | 1 | xy | fractional cover of seaice |
| TI | CICEDyna | K | xy | seaice skin temperature |
| SI | CICEDyna | psu | xy | seaice skin salinity |
| VOLICE | CICEDyna | m | xy | ice category volume per unit area of grid cell |
| VOLSNO | CICEDyna | m | xy | sno category volume per unit area of grid cell |
| ERGICE | CICEDyna | J m-2 | xy | ice category layer internal energy |
| ERGSNO | CICEDyna | J m-2 | xy | snow category layer internal energy |
| MPOND | CICEDyna | m | xy | melt pond volume |
| TAUAGE | CICEDyna | s | xy | volume weighted mean ice age |
| TAUX | CICEDyna | N m-2 | xy | eastward stress on ice |
| TAUY | CICEDyna | N m-2 | xy | northward stress on ice |
| UW | CICEDyna | m s-1 | xy | water skin eastward velocity |
| VW | CICEDyna | m s-1 | xy | water skin northward velocity |
| UWB | CICEDyna | m s-1 | xy | water skin eastward velocity |
| VWB | CICEDyna | m s-1 | xy | water skin northward velocity |
| SLV | CICEDyna | m | xy | sea level with ice loading |
| FROCEAN | CICEDyna | 1 | xy | fraction of gridbox covered by skin |
| HI | CICEDyna | m | xy | seaice skin layer depth |
| FRESH | CICEDyna | kg m-2 s-1 | xy | fresh water flux due to thermodynamics |
| FSALT | CICEDyna | kg m-2 s-1 | xy | salt flux due to thermodynamics |
| FHOCN | CICEDyna | W m-2 | xy | heat flux due to thermodynamics |
| CO_OHiname | CO | 1 | xyz | source species |
| CO_CH4iname | CO | 1 | xyz | source species |
| CO_BFiname | CO | 1 | xy | source species |
| CO_FSiname | CO | 1 | xy | source species |
| CO_ISOPiname | CO | 1 | xy | source species |
| CO_NVOCiname | CO | 1 | xy | source species |
| CO_TERPiname | CO | 1 | xy | source species |
| CO_BIOMASSiname& | CO | 1 | xy | source species |
| CO2_regionMask | CO2 | 1 | xy | source species |
| CO2_BIOMASS | CO2 | kg CO2 m-2 s-1 | xy | source species |
| CO2_FF | CO2 | kg C m-2 s-1 | xy | source species |
| CO2_NEP | CO2 | kg C m-2 s-1 | xy | source species |
| CO2_OCN | CO2 | kg C m-2 s-1 | xy | source species |
| CO2_CMS_BIOMASS | CO2 | kg C m-2 s-1 | xy | source species |
| CO2_CMS_FF | CO2 | kg C m-2 s-1 | xy | source species |
| CO2_CMS_NEP | CO2 | kg C m-2 s-1 | xy | source species |
| CO2_CMS_T | CO2 | 1 | xy | source species |
| CO2_CMS_S | CO2 | 1 | xy | source species |
| CO2_CMS_PICE | CO2 | 1 | xy | source species |
| CO2_CMS_PCO2 | CO2 | 1 | xy | source species |
| CO2_CMS_OCN | CO2 | kg C m-2 s-1 | xy | source species |
| PS | Catch | Pa | tile | surface pressure |
| TA | Catch | K | tile | surface air temperature |
| QA | Catch | kg kg-1 | tile | surface air specific humidity |
| UU | Catch | m s-1 | tile | surface wind speed |
| UWINDLMTILE | Catch | m s-1 | tile | levellm uwind |
| VWINDLMTILE | Catch | m s-1 | tile | levellm vwind |
| PCU | Catch | kg m-2 s-1 | tile | liquid water convective precipitation |
| PLS | Catch | kg m-2 s-1 | tile | liquid water large scale precipitation |
| SNO | Catch | kg m-2 s-1 | tile | snowfall |
| ICE | Catch | kg m-2 s-1 | tile | icefall |
| FRZR | Catch | kg m-2 s-1 | tile | freezing rain fall |
| DRPAR | Catch | W m-2 | tile | surface downwelling par beam flux |
| DFPAR | Catch | W m-2 | tile | surface downwelling par diffuse flux |
| DRNIR | Catch | W m-2 | tile | surface downwelling nir beam flux |
| DFNIR | Catch | W m-2 | tile | surface downwelling nir diffuse flux |
| DRUVR | Catch | W m-2 | tile | surface downwelling uvr beam flux |
| DFUVR | Catch | W m-2 | tile | surface downwelling uvr diffuse flux |
| LWDNSRF | Catch | W m-2 | tile | surface downwelling longwave flux |
| ALW | Catch | W m-2 | tile | linearization of surface upwelling longwave flux |
| BLW | Catch | W_m-2 K-1 | tile | linearization of surface upwelling longwave flux |
| LAI | Catch | 1 | tile | leaf area index |
| GRN | Catch | 1 | tile | greeness fraction |
| EVAP | Catch | kg m-2 s-1 | tile | evaporation |
| DEVAP | Catch | kg m-2 s-1 | tile | derivative of evaporation wrt QS |
| SH | Catch | W m-2 | tile | upward sensible heat flux |
| DSH | Catch | W m-2 K-1 | tile | derivative of sensible heat wrt Ts |
| DZ | Catch | m | tile | surface layer height |
| ROOTL | Catch | m | tile | vegetation root length |
| Z2CH | Catch | m | tile | canopy height |
| THATM | Catch | K | tile | effective surface skin temperature |
| QHATM | Catch | kg kg-1 | tile | effective surface specific humidity |
| CTATM | Catch | kg m-2 s-1 | tile | surface exchange coefficient for heat |
| CQATM | Catch | kg m-2 s-1 | tile | surface exchange coefficient for moisture |
| ITY | Catch | 1 | tile | vegetation type |
| ASCATZ0 | Catch | m | tile | ASCAT roughness length |
| NDVI | Catch | 1 | tile | normalized difference vegetation index |
| DUDP | Catch | kg m-2 s-1 | tile | dust dry depos all bins |
| DUSV | Catch | kg m-2 s-1 | tile | dust wet depos conv scav all bins |
| DUWT | Catch | kg m-2 s-1 | tile | dust wet depos ls scav all bins |
| DUSD | Catch | kg m-2 s-1 | tile | dust gravity sett all bins |
| BCDP | Catch | kg m-2 s-1 | tile | black carbon dry depos all bins |
| BCSV | Catch | kg m-2 s-1 | tile | black carbon wet depos conv scav all bins |
| BCWT | Catch | kg m-2 s-1 | tile | black carbon wet depos ls scav all bins |
| BCSD | Catch | kg m-2 s-1 | tile | black carbon gravity sett all bins |
| OCDP | Catch | kg m-2 s-1 | tile | organic carbon dry depos all bins |
| OCSV | Catch | kg m-2 s-1 | tile | organic carbon wet depos conv scav all bins |
| OCWT | Catch | kg m-2 s-1 | tile | organic carbon wet depos ls scav all bins |
| OCSD | Catch | kg m-2 s-1 | tile | organic carbon gravity sett all bins |
| SUDP | Catch | kg m-2 s-1 | tile | sulfate dry depos all bins |
| SUSV | Catch | kg m-2 s-1 | tile | sulfate wet depos conv scav all bins |
| SUWT | Catch | kg m-2 s-1 | tile | sulfate wet depos ls scav all bins |
| SUSD | Catch | kg m-2 s-1 | tile | sulfate gravity sett all bins |
| SSDP | Catch | kg m-2 s-1 | tile | sea salt dry depos all bins |
| SSSV | Catch | kg m-2 s-1 | tile | sea salt wet depos conv scav all bins |
| SSWT | Catch | kg m-2 s-1 | tile | sea salt wet depos ls scav all bins |
| SSSD | Catch | kg m-2 s-1 | tile | sea salt gravity sett all bins |
| PS | CatchCN | Pa | tile | surface pressure |
| TA | CatchCN | K | tile | surface air temperature |
| QA | CatchCN | kg kg-1 | tile | surface air specific humidity |
| UU | CatchCN | m s-1 | tile | surface wind speed |
| UWINDLMTILE | CatchCN | m s-1 | tile | levellm uwind |
| VWINDLMTILE | CatchCN | m s-1 | tile | levellm vwind |
| PCU | CatchCN | kg m-2 s-1 | tile | liquid water convective precipitation |
| PLS | CatchCN | kg m-2 s-1 | tile | liquid water large scale precipitation |
| SNO | CatchCN | kg m-2 s-1 | tile | snowfall |
| ICE | CatchCN | kg m-2 s-1 | tile | icefall |
| FRZR | CatchCN | kg m-2 s-1 | tile | freezing rain fall |
| DRPAR | CatchCN | W m-2 | tile | surface downwelling par beam flux |
| DFPAR | CatchCN | W m-2 | tile | surface downwelling par diffuse flux |
| DRNIR | CatchCN | W m-2 | tile | surface downwelling nir beam flux |
| DFNIR | CatchCN | W m-2 | tile | surface downwelling nir diffuse flux |
| DRUVR | CatchCN | W m-2 | tile | surface downwelling uvr beam flux |
| DFUVR | CatchCN | W m-2 | tile | surface downwelling uvr diffuse flux |
| LWDNSRF | CatchCN | W m-2 | tile | surface downwelling longwave flux |
| ALW | CatchCN | W m-2 | tile | linearization of surface upwelling longwave flux |
| BLW | CatchCN | W_m-2 K-1 | tile | linearization of surface upwelling longwave flux |
| CO2SC | CatchCN | 1e-6 | tile | CO2 Surface Concentration Bin 001 |
| LAI | CatchCN | 1 | tile | leaf area index |
| GRN | CatchCN | 1 | tile | greeness fraction |
| EVAP | CatchCN | kg m-2 s-1 | tile | evaporation |
| DEVAP | CatchCN | kg m-2 s-1 | tile | derivative of evaporation wrt QS |
| SH | CatchCN | W m-2 | tile | upward sensible heat flux |
| DSH | CatchCN | W m-2 K-1 | tile | derivative of sensible heat wrt Ts |
| DZ | CatchCN | m | tile | surface layer height |
| ROOTL | CatchCN | m | tile | vegetation root length |
| Z2CH | CatchCN | m | tile | canopy height |
| THATM | CatchCN | K | tile | effective surface skin temperature |
| QHATM | CatchCN | kg kg-1 | tile | effective surface specific humidity |
| CTATM | CatchCN | kg m-2 s-1 | tile | surface exchange coefficient for heat |
| CQATM | CatchCN | kg m-2 s-1 | tile | surface exchange coefficient for moisture |
| ASCATZ0 | CatchCN | m | tile | ASCAT roughness length |
| NDVI | CatchCN | 1 | tile | normalized difference vegetation index |
| DUDP | CatchCN | kg m-2 s-1 | tile | dust dry depos all bins |
| DUSV | CatchCN | kg m-2 s-1 | tile | dust wet depos conv scav all bins |
| DUWT | CatchCN | kg m-2 s-1 | tile | dust wet depos ls scav all bins |
| DUSD | CatchCN | kg m-2 s-1 | tile | dust gravity sett all bins |
| BCDP | CatchCN | kg m-2 s-1 | tile | black carbon dry depos all bins |
| BCSV | CatchCN | kg m-2 s-1 | tile | black carbon wet depos conv scav all bins |
| BCWT | CatchCN | kg m-2 s-1 | tile | black carbon wet depos ls scav all bins |
| BCSD | CatchCN | kg m-2 s-1 | tile | black carbon gravity sett all bins |
| OCDP | CatchCN | kg m-2 s-1 | tile | organic carbon dry depos all bins |
| OCSV | CatchCN | kg m-2 s-1 | tile | organic carbon wet depos conv scav all bins |
| OCWT | CatchCN | kg m-2 s-1 | tile | organic carbon wet depos ls scav all bins |
| OCSD | CatchCN | kg m-2 s-1 | tile | organic carbon gravity sett all bins |
| SUDP | CatchCN | kg m-2 s-1 | tile | sulfate dry depos all bins |
| SUSV | CatchCN | kg m-2 s-1 | tile | sulfate wet depos conv scav all bins |
| SUWT | CatchCN | kg m-2 s-1 | tile | sulfate wet depos ls scav all bins |
| SUSD | CatchCN | kg m-2 s-1 | tile | sulfate gravity sett all bins |
| SSDP | CatchCN | kg m-2 s-1 | tile | sea salt dry depos all bins |
| SSSV | CatchCN | kg m-2 s-1 | tile | sea salt wet depos conv scav all bins |
| SSWT | CatchCN | kg m-2 s-1 | tile | sea salt wet depos ls scav all bins |
| SSSD | CatchCN | kg m-2 s-1 | tile | sea salt gravity sett all bins |
| ARCHIVED_PFI_CN | Chem | kg m-2 s-1 | xyz | archived PFI CN |
| ARCHIVED_PFL_CN | Chem | kg m-2 s-1 | xyz | archived PFL CN |
| ARCHIVED_CNV_MFC | Chem | kg m-2 s-1 | xyz | archived CNV MFC |
| ARCHIVED_CNV_MFD | Chem | kg m-2 s-1 | xyz | archived CNV MFD |
| ARCHIVED_CNV_CVW | Chem | hPa s-1 | xyz | archived CNV CVW |
| ARCHIVED_DQRC | Chem | kg kg-1 s-1 | xyz | archived DQRC |
| ARCHIVED_REV_CN | Chem | kg kg-1 s-1 | xyz | archived REV CN |
| ARCHIVED_T | Chem | K | xyz | archived T |
| PLE | ChemEnv | Pa | xyz | air pressure |
| TH | ChemEnv | K | xyz | potential temperature |
| Q | ChemEnv | kg kg-1 | xyz | specific humidity |
| CN_PRCP | ChemEnv | kg m-2 s-1 | xy | Surface Conv. rain flux needed by land |
| TPREC | ChemEnv | kg m-2 s-1 | xy | total precipitation |
| FRLAND | ChemEnv | 1 | xy | fraction of land |
| FRLANDICE | ChemEnv | 1 | xy | fraction of land ice |
| FROCEAN | ChemEnv | 1 | xy | fraction of ocean |
| FRACI | ChemEnv | 1 | xy | ice covered fraction of tile |
| TS | ChemEnv | K | xy | TS |
| U_DGRID | DFI | m s-1 | xyz | eastward wind |
| V_DGRID | DFI | m s-1 | xyz | northward wind |
| PT | DFI | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | DFI | Pa | xyz | air pressure |
| Q | DFI | kg kg^\${-1}\$ | xyz | specific humidity |
| OX | DFI | ppmv | xyz | molecular oxigen |
| UNKNOWN | DNA |  | xyz | UNKNOWN |
| UNKNOWN | DNA |  | xyz | UNKNOWN |
| UNKNOWN | DNA |  | xyz | UNKNOWN |
| UNKNOWN | DU | 1 | xy | erod |
| KPAR | DataAtm | m-1 | tile | kpar for surface layer |
| UW | DataAtm | m s-1 | tile | zonal velocity of surface water |
| VW | DataAtm | m s-1 | tile | meridional velocity of surface water |
| UI | DataAtm | m s-1 | tile | zonal velocity of surface seaice |
| VI | DataAtm | m s-1 | tile | meridional velocity of surface seaice |
| TAUXBOT | DataAtm | N m-2 | tile | eastward stress at base of ice |
| TAUYBOT | DataAtm | N m-2 | tile | northward stress at base of ice |
| FRACICE | DataSea | 1 | xy | fractional cover of seaice |
| HI | DataSeaIce | m | xy | seaice skin layer depth |
| TI | DataSeaIce | K | xy | seaice skin temperature |
| SI | DataSeaIce | psu | xy | seaice skin salinity |
| FRACICE | DataSeaIce | 1 | xy | fractional cover of seaice |
| TI | DataSeaIce | K | xy | seaice skin temperature |
| VOLICE | DataSeaIce | m | xy | ice category volume per unit area of grid cell |
| VOLSNO | DataSeaIce | m | xy | sno category volume per unit area of grid cell |
| ERGICE | DataSeaIce | J m-2 | xy | ice category layer internal energy |
| ERGSNO | DataSeaIce | J m-2 | xy | snow category layer internal energy |
| MPOND | DataSeaIce | m | xy | melt pond volume |
| TAUAGE | DataSeaIce | s | xy | volume weighted mean ice age |
| DTDT | DatmoDyn | K s-1 | xyz | T tendency |
| DUDT | DatmoDyn | m s-1 s-1 | xyz | later |
| DVDT | DatmoDyn | m s-1 s-1 | xyz | later |
| DWDT | DatmoDyn | m s-1 s-1 | xyz | later |
| DPEDT | DatmoDyn | Pa | xyz | air pressure |
| DQVANA | DatmoDyn | kg kg-1 | xyz | specific humidity vapor increment from analysis |
| DQLANA | DatmoDyn | kg kg-1 | xyz | specific humidity liquid increment from analysis |
| DQIANA | DatmoDyn | kg kg-1 | xyz | specific humidity ice increment from analysis |
| DQRANA | DatmoDyn | kg kg-1 | xyz | specific humidity rain increment from analysis |
| DQSANA | DatmoDyn | kg kg-1 | xyz | specific humidity snow increment from analysis |
| DQGANA | DatmoDyn | kg kg-1 | xyz | specific humidity graupel increment from analysis |
| DOXANA | DatmoDyn | kg kg-1 | xyz | ozone increment from analysis |
| PHIS | DatmoDyn | m+2 sec-2 | xy | surface geopotential height |
| TRADV | DatmoDyn | unknown | xy | advected quantities |
| DUDT | DynVec | m s-1 | xyz | eastward wind analysis increment |
| DVDT | DynVec | m s-1 | xyz | northward wind analysis increment |
| DTDT | DynVec | K | xyz | temperature analysis increment |
| DPEDT | DynVec | Pa | xyz | edge pressure analysis increment |
| QTOT | DynVec | kg kg-1 | xyz | total specific humidity |
| DUDT | FVdycore | m s-2 | xyz | eastward wind tendency |
| DVDT | FVdycore | m s-2 | xyz | northward wind tendency |
| DTDT | FVdycore | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DQVANA | FVdycore | kg kg-1 | xyz | specific humidity vapor increment from analysis |
| DQLANA | FVdycore | kg kg-1 | xyz | specific humidity liquid increment from analysis |
| DQIANA | FVdycore | kg kg-1 | xyz | specific humidity ice increment from analysis |
| DOXANA | FVdycore | kg kg-1 | xyz | ozone increment from analysis |
| DPEDT | FVdycore | Pa s-1 | xyz | edge pressure tendency |
| PHIS | FVdycore | m+2 s-2 | xy | surface geopotential height |
| TRADV | FVdycore | unknown | xy | advected quantities |
| DUDT | FVdycoreCubed\_ | m s-2 | xyz | eastward wind tendency |
| DVDT | FVdycoreCubed\_ | m s-2 | xyz | northward wind tendency |
| DWDT | FVdycoreCubed\_ | m s-2 | xyz | vertical velocity tendency |
| DTDT | FVdycoreCubed\_ | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DQVANA | FVdycoreCubed\_ | kg kg-1 | xyz | specific humidity increment from analysis |
| DQLANA | FVdycoreCubed\_ | kg kg-1 | xyz | specific humidity liquid increment from analysis |
| DQIANA | FVdycoreCubed\_ | kg kg-1 | xyz | specific humidity ice increment from analysis |
| DQRANA | FVdycoreCubed\_ | kg kg-1 | xyz | specific humidity rain increment from analysis |
| DQSANA | FVdycoreCubed\_ | kg kg-1 | xyz | specific humidity snow increment from analysis |
| DQGANA | FVdycoreCubed\_ | kg kg-1 | xyz | specific humidity graupel increment from analysis |
| DOXANA | FVdycoreCubed\_ | kg kg-1 | xyz | ozone increment from analysis |
| DPEDT | FVdycoreCubed\_ | Pa s-1 | xyz | edge pressure tendency |
| PHIS | FVdycoreCubed\_ | m+2 s-2 | xy | surface geopotential height |
| TRADV | FVdycoreCubed\_ | unknown | xy | advected quantities |
| DELP | GAAS | Pa | xyz | Pressure Thickness |
| RH2 | GAAS | 1 | xyz | Relative Humidity |
| du001 | GAAS | kgkg | xyz | Dust Mixing Ratio Bin 1 |
| du002 | GAAS | kgkg | xyz | Dust Mixing Ratio Bin 2 |
| du003 | GAAS | kgkg | xyz | Dust Mixing Ratio Bin 3 |
| du004 | GAAS | kgkg | xyz | Dust Mixing Ratio Bin 4 |
| du005 | GAAS | kgkg | xyz | Dust Mixing Ratio Bin 5 |
| ss001 | GAAS | kgkg | xyz | Sea Salt Mixing Ratio Bin 1 |
| ss002 | GAAS | kgkg | xyz | Sea Salt Mixing Ratio Bin 2 |
| ss003 | GAAS | kgkg | xyz | Sea Salt Mixing Ratio Bin 3 |
| ss004 | GAAS | kgkg | xyz | Sea Salt Mixing Ratio Bin 4 |
| ss005 | GAAS | kgkg | xyz | Sea Salt Mixing Ratio Bin 5 |
| ni001 | GAAS | kgkg | xyz | Nitrate Mixing Ratio Bin 1 |
| ni002 | GAAS | kgkg | xyz | Nitrate Mixing Ratio Bin 3 |
| ni003 | GAAS | kgkg | xyz | Nitrate Mixing Ratio Bin 4 |
| SO4 | GAAS | kgkg | xyz | SO4 Mixing Ratio |
| OCphobic | GAAS | kgkg | xyz | Hydrophobic Organic Carbon Mixing Ratio |
| OCphilic | GAAS | kgkg | xyz | Hydrophilic Organic Carbon Mixing Ratio |
| BCphobic | GAAS | kgkg | xyz | Hydrophobic Black Carbon Mixing Ratio |
| BCphilic | GAAS | kgkg | xyz | Hydrophilic Black Carbon Mixing Ratio |
| AIRDENS | GEOSCHEMCHEM | kgm3 | xyz | air density |
| AREA | GEOSCHEMCHEM | m2 | xy | agrid cell area |
| FRLAKE | GEOSCHEMCHEM | 1 | xy | fraction of lake |
| FRLAND | GEOSCHEMCHEM | 1 | xy | fraction of land |
| FRLANDICE | GEOSCHEMCHEM | 1 | xy | fraction of land ice |
| FROCEAN | GEOSCHEMCHEM | 1 | xy | fraction of ocean |
| LAI | GEOSCHEMCHEM | 1 | xy | leaf area index |
| SNOMAS | GEOSCHEMCHEM | kgm2 | xy | snow mass |
| TAUCLI | GEOSCHEMCHEM | 1 | xyz | optical thickness for ice clouds |
| TAUCLW | GEOSCHEMCHEM | 1 | xyz | optical thickness for liquid clouds |
| TROPP | GEOSCHEMCHEM | hPa | xy | tropopause pressure based on blended estimate |
| TS | GEOSCHEMCHEM | K | xy | surface skin temperature |
| U10M | GEOSCHEMCHEM | ms | xy | 10-meter eastward wind |
| USTAR | GEOSCHEMCHEM | ms | xy | surface velocity scale |
| V10M | GEOSCHEMCHEM | ms | xy | 10-meter northward wind |
| OMEGA | GEOSCHEMCHEM | Pas-1 | xyz | vertical pressure velocity |
| ALBVF | GEOSCHEMCHEM | 1 | xy | surface albedo for visible diffuse |
| CLDTT | GEOSCHEMCHEM | 1 | xy | total cloud area fraction |
| ASNOW | GEOSCHEMCHEM | 1 | xy | fractional area of land snowcover |
| WET1 | GEOSCHEMCHEM | 1 | xy | surface soil wetness |
| WET2 | GEOSCHEMCHEM | 1 | xy | root soil wetness |
| SH | GEOSCHEMCHEM | Wm2 | xy | sensible heat flux from turbulence |
| LHFX | GEOSCHEMCHEM | Wm2 | xy | latent heat flux from turbulence |
| LWI | GEOSCHEMCHEM | 1 | xy | land-ocean-ice mask |
| ITY | GEOSCHEMCHEM | 1 | xy | land type index |
| DRPAR | GEOSCHEMCHEM | Wm2 | xy | surface downwelling par beam flux |
| DFPAR | GEOSCHEMCHEM | Wm2 | xy | surface downwelling par diffuse flux |
| ZPBL | GEOSCHEMCHEM | m | xy | planetary boundary layer height |
| PPBL | GEOSCHEMCHEM | Pa | xy | pbltop pressure |
| PS | GEOSCHEMCHEM | Pa | xy | surface ressure |
| SWNDSRF | GEOSCHEMCHEM | Wm2 | xy | surface net downward shortwave flux |
| SNOWDP | GEOSCHEMCHEM | m | xy | snow depth |
| T2M | GEOSCHEMCHEM | K | xy | 2-meter-air temperature |
| T10M | GEOSCHEMCHEM | K | xy | 10-meter-air temperature |
| Z0H | GEOSCHEMCHEM | m | xy | surface roughness for heat |
| ZLE | GEOSCHEMCHEM | m | xyz | geopotential height |
| FCLD | GEOSCHEMCHEM | 1 | xyz | cloud fraction for radiation |
| CNV_MFC | GEOSCHEMCHEM | kgm2s | xyz | cumulative mass flux |
| CNV_CVW | GEOSCHEMCHEM | hPas | xyz | updraft vertical velocity |
| DQIDT | GEOSCHEMCHEM | kgkgs | xyz | total ice water tendency due to moist |
| DQLDT | GEOSCHEMCHEM | kgkgs | xyz | total liq water tendency due to moist |
| DQDT | GEOSCHEMCHEM | kgkgs | xyz | specific humidity tendency due to moist |
| DQRL | GEOSCHEMCHEM | kgkgs | xyz | large scale rainwater source |
| PFL_LSAN | GEOSCHEMCHEM | kgm2s | xyz | 3D flux of liquid nonconvective precipitation |
| PFI_LSAN | GEOSCHEMCHEM | kgm2s | xyz | 3D flux of ice nonconvective precipitation |
| CNV_MFD | GEOSCHEMCHEM | kgm2s | xyz | detraining mass flux |
| PLE | GEOSCHEMCHEM | Pa | xyz | air pressure layer interfaces |
| DELP | GEOSCHEMCHEM | Pa | xyz | pressure thickness |
| RH2 | GEOSCHEMCHEM | 1 | xyz | Rel Hum after moist |
| Q | GEOSCHEMCHEM | kgkg | xyz | specific humidity |
| QITOT | GEOSCHEMCHEM | kgkg | xyz | ice mixing ratio |
| QLTOT | GEOSCHEMCHEM | kgkg | xyz | water mixing ratio |
| T | GEOSCHEMCHEM | K | xyz | air temperature |
| REV_CN | GEOSCHEMCHEM | kgkgs | xyz | evaporation of convective precipitation |
| REV_LS | GEOSCHEMCHEM | kgkgs | xyz | evaporation of nonanvil large scale precipitation |
| REV_AN | GEOSCHEMCHEM | kgkgs | xyz | evaporation of anvil precipitation |
| DQRC | GEOSCHEMCHEM | kgkgs | xyz | convective rainwater source |
| PFI_CN | GEOSCHEMCHEM | kgm2s | xyz | 3D flux of ice convective precipitation |
| PFL_CN | GEOSCHEMCHEM | kgm2s | xyz | 3D flux of liquid convective precipitation |
| U | GEOSCHEMCHEM | ms-1 | xyz | eastward wind |
| V | GEOSCHEMCHEM | ms-1 | xyz | northward wind |
| CNV_FRC | GEOSCHEMCHEM | 1 | xy | convective fraction |
| BYNCY | GEOSCHEMCHEM | 1 | xyz | buoyancy |
| LFR | GEOSCHEMCHEM | s-1km-2 | xy | lightning flash rate |
| Q10M | GEOSCHEMCHEM | kgkg | xy | 10m specific humidity |
| Q2M | GEOSCHEMCHEM | kgkg | xy | 2m specific humidity |
| PCHEM_O3 | GEOSCHEMchem | kgkg | xyz | PCHEM ozone |
| DELP | GMICHEM | Pa | xyz | pressure tickness |
| PLE | GMICHEM | Pa | xyz | air pressure |
| Q | GMICHEM | kg kg-1 | xyz | specific humidity |
| QCTOT | GMICHEM | kg kg-1 | xyz | mass fraction of total cloud water |
| T | GMICHEM | K | xyz | air temperature |
| AIRDENS | GMICHEM | kg m-3 | xyz | air density |
| ZLE | GMICHEM | m | xyz | geopotential height |
| FCLD | GMICHEM | fraction | xyz | cloud fraction for radiation |
| TAUCLW | GMICHEM | 1 | xyz | optical thickness for liquid clouds |
| TAUCLI | GMICHEM | 1 | xyz | optical thickness for ice clouds |
| QL | GMICHEM | kg kg-1 | xyz | cloud liquid for radiation |
| CNV_MFC | GMICHEM | kg m-2 s-1 | xyz | cumulative mass flux |
| CNV_MFD | GMICHEM | kg m-2 s-1 | xyz | detraining mass flux |
| RH2 | GMICHEM | 1 | xyz | relative humidity after moist |
| DQDT | GMICHEM | s-1 | xyz | specific humidity tendency due to moist |
| PFL_CN | GMICHEM | kg m-2 s-1 | xyz | 3D flux of liquid convective precipitation |
| PFL_LSAN | GMICHEM | kg m-2 s-1 | xyz | 3D flux of liquid nonconvective precipitation |
| CN_PRCP | GMICHEM | kg m-2 s-1 | xy | convective precipitation |
| TPREC | GMICHEM | kg m-2 s-1 | xy | total precipitation |
| TA | GMICHEM | K | xy | surface air temperature |
| T2M | GMICHEM | K | xy | 2-meter air temperature |
| ALBVF | GMICHEM | 1 | xy | surface albedo for visible diffuse |
| LWI | GMICHEM | 1 | xy | land-ocean-ice mask |
| ZPBL | GMICHEM | m | xy | planetary boundary layer height |
| LAI | GMICHEM | 1 | xy | leaf area index |
| U10M | GMICHEM | m s-1 | xy | 10-meter eastward wind |
| V10M | GMICHEM | m s-1 | xy | 10-meter northward wind |
| USTAR | GMICHEM | m s-1 | xy | surface velocity scale |
| Z0H | GMICHEM | m | xy | surface roughness for heat |
| SWNDSRF | GMICHEM | W m-2 | xy | surface net downward shortwave flux |
| CLDTT | GMICHEM | 1 | xy | total cloud area fraction |
| WET1 | GMICHEM | 1 | xy | surface soil wetness |
| TROPP | GMICHEM | Pa | xy | tropopause pressure based on blended estimate |
| DFPAR | GMICHEM | W m-2 | xy | surface downwelling par diffuse flux |
| DRPAR | GMICHEM | W m-2 | xy | surface downwelling par beam flux |
| FRLAND | GMICHEM | 1 | xy | fraction of land |
| FRLANDICE | GMICHEM | 1 | xy | fraction of land ice |
| ASNOW | GMICHEM | 1 | xy | fractional area of land snowcover |
| AREA | GMICHEM | m^2 | xy | agrid cell area |
| LFR | GMICHEM | km-2 s-1 | xy | lightning flash rate |
| ACET_FIXED | GMICHEM | mol mol-1 | xyz | acetone |
| SAD | GMICHEM | cm+2 cm-3 | xyz | sulfate surface area density |
| SOILFERT | GMICHEM | ng N m-2 s-1 | xy | fertilizers |
| SOILPRECIP | GMICHEM | mm d-1 | xy | precipitation |
| ALD2_biof | GMICHEM | kg m-2 s-1 | xy | ALD2 Biofuel Emissions |
| ALD2_biom | GMICHEM | kg m-2 s-1 | xy | ALD2 Biomass Burning Emissions |
| ALK4_fosf | GMICHEM | kg m-2 s-1 | xy | ALK4 Fossil Fuel Emissions |
| ALK4_biof | GMICHEM | kg m-2 s-1 | xy | ALK4 Biofuel Emissions |
| ALK4_biom | GMICHEM | kg m-2 s-1 | xy | ALK4 Biomass Burning Emissions |
| C2H6_fosf | GMICHEM | kg m-2 s-1 | xy | C2H6 Fossil Fuel Emissions |
| C2H6_biof | GMICHEM | kg m-2 s-1 | xy | C2H6 Biofuel Emissions |
| C2H6_biom | GMICHEM | kg m-2 s-1 | xy | C2H6 Biomass Burning Emissions |
| PRPE_fosf | GMICHEM | kg m-2 s-1 | xy | C3H6 Fossil Fuel Emissions |
| PRPE_biof | GMICHEM | kg m-2 s-1 | xy | C3H6 Biofuel Emissions |
| PRPE_biom | GMICHEM | kg m-2 s-1 | xy | C3H6 Biomass Burning Emissions |
| C3H8_fosf | GMICHEM | kg m-2 s-1 | xy | C3H8 Fossil Fuel Emissions |
| C3H8_biof | GMICHEM | kg m-2 s-1 | xy | C3H8 Biofuel Emissions |
| C3H8_biom | GMICHEM | kg m-2 s-1 | xy | C3H8 Biomass Burning Emissions |
| CH2O_biof | GMICHEM | kg m-2 s-1 | xy | CH2O Fossil Fuel Emissions |
| CH2O_biom | GMICHEM | kg m-2 s-1 | xy | CH2O Biofuel Burning Emissions |
| CH4_biom | GMICHEM | kg CH4 m-2 s-1 | xy | CH4 Biomass Emissions |
| CH4_aggr | GMICHEM | kg CH4 m-2 s-1 | xy | CH4 Emissions aggregated |
| MEK_fosf | GMICHEM | kg m-2 s-1 | xy | MEK Fossil Fuel Emissions |
| MEK_biof | GMICHEM | kg m-2 s-1 | xy | MEK Biofuel Emissions |
| MEK_biom | GMICHEM | kg m-2 s-1 | xy | MEK Biomass Burning Emissions |
| CO_fosf | GMICHEM | kg CO m-2 s-1 | xy | CO fossil fuel emissions |
| CO_biof | GMICHEM | kg CO m-2 s-1 | xy | CO biofuel emissions |
| CO_biom | GMICHEM | kg CO m-2 s-1 | xy | CO biomass burning emissions |
| NO_air | GMICHEM | kg NO m-2 s-1 | xyz | NO aircraft emissions |
| NO_lgt | GMICHEM | kg NO m-2 s-1 | xyz | NO lightning emissions |
| NO_fosf | GMICHEM | kg NO m-2 s-1 | xy | NO fossil fuel emissions (non-PP) |
| NO_biof | GMICHEM | kg NO m-2 s-1 | xy | NO biofuel emissions |
| NO_biom | GMICHEM | kg NO m-2 s-1 | xy | NO biomass burning emissions |
| NO_pwrp | GMICHEM | kg NO m-2 s-1 | xy | NO power plant emissions |
| NO_ship | GMICHEM | kg NO m-2 s-1 | xy | NO shipping emissions |
| MEGAN_ISOP | GMICHEM | mg C m-2 h-1 | xy | biogenic source isoprene |
| MEGAN_MBO | GMICHEM | mg C m-2 h-1 | xy | biogenic source mbo |
| MEGAN_MPE | GMICHEM | mg C m-2 h-1 | xy | biogenic source monoterpene |
| MEGAN_OVOC | GMICHEM | mg C m-2 h-1 | xy | biogenic source other VOC |
| MEGAN_LAI_001 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index jan 2000 |
| MEGAN_LAI_002 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index feb 2000 |
| MEGAN_LAI_003 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index mar 2000 |
| MEGAN_LAI_004 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index apr 2000 |
| MEGAN_LAI_005 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index may 2000 |
| MEGAN_LAI_006 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index jun 2000 |
| MEGAN_LAI_007 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index jul 2000 |
| MEGAN_LAI_008 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index aug 2000 |
| MEGAN_LAI_009 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index sep 2000 |
| MEGAN_LAI_010 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index oct 2000 |
| MEGAN_LAI_011 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index nov 2000 |
| MEGAN_LAI_012 | GMICHEM | cm cm-2 | xy | AVHRR leaf area index dec 2000 |
| BC1 | GMICHEM | kg m-3 | xyz | hydrophobic black carbon |
| BC2 | GMICHEM | kg m-3 | xyz | hydrophilic black carbon |
| OC1 | GMICHEM | kg m-3 | xyz | hydrophobic organic carbon |
| OC2 | GMICHEM | kg m-3 | xyz | hydrophilic organic carbon |
| SS1 | GMICHEM | kg m-3 | xyz | sea salt |
| SS2 | GMICHEM | kg m-3 | xyz | sea salt |
| SS3 | GMICHEM | kg m-3 | xyz | sea salt |
| SS4 | GMICHEM | kg m-3 | xyz | sea salt |
| SO4 | GMICHEM | kg m-3 | xyz | sulfate |
| SO4v | GMICHEM | kg m-3 | xyz | sulfate from volcanos |
| MDUST1 | GMICHEM | kg m-3 | xyz | dust |
| MDUST2 | GMICHEM | kg m-3 | xyz | dust |
| MDUST3 | GMICHEM | kg m-3 | xyz | dust |
| MDUST4 | GMICHEM | kg m-3 | xyz | dust |
| MDUST5 | GMICHEM | kg m-3 | xyz | dust |
| MDUST6 | GMICHEM | kg m-3 | xyz | dust |
| MDUST7 | GMICHEM | kg m-3 | xyz | dust |
| VEG_FRAC | GMICHEM | mil | xyz | Olson land type fraction mils |
| LAI_FRAC | GMICHEM | 1 | xyz | GMI leaf area index |
| UNKNOWN | GMIchem | state%chemReg%vunits(n) | xyz | state%chemReg%vtitle(n) |
| UNKNOWN | GMIchem | state%chemReg%vunits(n) | xyz | state%chemReg%vtitle(n) |
| AERO | GMIchem | kg kg-1 | xyz | aerosol mass mixing ratios |
| OCS_CLIMO | GMIchem | mol mol-1 | xyz | Carbonyl Sulfide (OCS gas) |
| PLE | GOCART | Pa | xyz | air pressure |
| DELP | GOCART | Pa | xyz | pressure thickness |
| RH2 | GOCART | 1 | xyz | Rel Hum after moist |
| T | GOCART | K | xyz | air temperature |
| UNKNOWN | GOCART | r%vunits(n) | xyz | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| climfield_name | GOCART | r%vunits(n) | xy | r%vtitle(n) |
| OH | GOCART | molmol | xyz | Hydroxyl radical |
| CH4 | GOCART | molmol | xyz | Methane |
| H2O2 | GOCART | molmol | xyz | Hydrogen peroxide |
| NO3 | GOCART | molmol | xyz | Nitrogen trioxide |
| PLE | GOCART | Pa | xyz | air pressure |
| DELP | GOCART | Pa | xyz | pressure thickness |
| ZLE | GOCART | m | xyz | geopotential height |
| AIRDENS | GOCART | kgm^3 | xyz | moist air density |
| AIRDENS_DRYP | GOCART | kg dry m-3 tot | xyz | partial dry air density |
| FCLD | GOCART | 1 | xyz | Cloud fraction for radiation |
| T | GOCART | K | xyz | air temperature |
| U | GOCART | m s-1 | xyz | eastward wind |
| V | GOCART | m s-1 | xyz | northward wind |
| Q | GOCART | kg kg-1 | xyz | specific humidity |
| QCTOT | GOCART | kg kg-1 | xyz | mass fraction of total cloud water |
| RH2 | GOCART | 1 | xyz | Rel Hum after moist |
| PFI_LSAN | GOCART | kgm2s | xyz | 3D flux of ice nonconvective precipitation |
| PFL_LSAN | GOCART | kgm2s | xyz | 3D flux of liquid nonconvective precipitation |
| O3 | GOCART | kgkg | xyz | ozone mass mixing ratio |
| TROPP | GOCART | Pa | xy | tropopause pressure based on blended estimate |
| LWI | GOCART | 1 | xy | land-ocean-ice mask |
| ZPBL | GOCART | m | xy | Planetary boundary layer height |
| FRLAKE | GOCART | 1 | xy | fraction of lake |
| FROCEAN | GOCART | 1 | xy | fraction of ocean |
| FRACI | GOCART | 1 | xy | ice covered fraction of tile |
| WET1 | GOCART | 1 | xy | surface soil wetness |
| LAI | GOCART | 1 | xy | leaf area index |
| GRN | GOCART | 1 | xy | greeness fraction |
| CN_PRCP | GOCART | kgm^2s | xy | Surface Conv. rain flux needed by land |
| NCN_PRCP | GOCART | kgm^2s | xy | Non-convective precipitation |
| PS | GOCART | Pa | xy | surface pressure |
| SH | GOCART | W m-2 | xy | sensible heat flux from turbulence |
| TA | GOCART | K | xy | surface temperature from surface |
| DZ | GOCART | m | xy | surface layer height |
| TSOIL1 | GOCART | K | xy | soil temperatures layer 1 |
| U10M | GOCART | m s-1 | xy | 10-meter eastward wind |
| V10M | GOCART | m s-1 | xy | 10-meter northward wind |
| U10N | GOCART | m s-1 | xy | equivalent neutral 10-meter eastward wind |
| V10N | GOCART | m s-1 | xy | equivalent neutral 10-meter northward wind |
| USTAR | GOCART | m s-1 | xy | surface velocity scale |
| Z0H | GOCART | m | xy | surface roughness for heat |
| AREA | GOCART | m^2 | xy | agrid cell area |
| TS | GOCART | K | xy | surface skin temperature |
| CNV_MFD | GOCART | kg m-2 s-1 | xyz | detraining mass flux |
| CNV_MFC | GOCART | kg m-2 s-1 | xyz | cumulative mass flux |
| QLCN | GOCART | kg kg-1 | xyz | mass fraction of convective cloud liquid water |
| QICN | GOCART | kg kg-1 | xyz | mass fraction of convective cloud ice water |
| SWNDSRF | GOCART | W m^-2 | xy | surface net downward shortwave flux |
| CLDTT | GOCART | 1 | xy | total cloud area fraction |
| CNNEE | GOCART | kg m-2 s-1 | xy | CN net ecosystem exchange |
| FROCEAN | GuestOcean | 1 | xy | fraction of gridbox covered by ocean |
| TAUX | GuestOcean | N m-2 | xy | Agrid eastward stress on ocean |
| TAUY | GuestOcean | N m-2 | xy | Agrid northward stress on ocean |
| PENUVR | GuestOcean | W m-2 | xy | net downward penetrating direct UV flux |
| PENPAR | GuestOcean | W m-2 | xy | net downward penetrating direct PAR flux |
| PENUVF | GuestOcean | W m-2 | xy | net downward penetrating diffuse UV flux |
| PENPAF | GuestOcean | W m-2 | xy | net downward penetrating diffuse PAR flux |
| DRNIR | GuestOcean | W m-2 | xy | net surface downwelling nir beam flux |
| DFNIR | GuestOcean | W m-2 | xy | net surface downwelling nir diffuse flux |
| SWHEAT | GuestOcean | W m-2 | xyz | solar heating rate |
| DISCHARGE | GuestOcean | kg m-2 s-1 | xy | river discharge at ocean points |
| LWFLX | GuestOcean | W m-2 | xy | surface net downward longwave flux |
| SHFLX | GuestOcean | W m-2 | xy | upward sensible heat flux |
| QFLUX | GuestOcean | kg m-2 s-1 | xy | evaporation |
| SNOW | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| RAIN | GuestOcean | kg m-2 s-1 | xy | ocean rainfall |
| FRESH | GuestOcean | kg m-2 s-1 | xy | fresh water flux due to ice dynamics |
| FSALT | GuestOcean | kg m-2 s-1 | xy | salt flux due to ice dynamics |
| FHOCN | GuestOcean | W m-2 | xy | heat flux due to ice dynamics |
| PLE | Gwd | Pa | xyz | air pressure |
| T | Gwd | K | xyz | air temperature |
| Q | Gwd | kg kg-1 | xyz | specific humidity |
| U | Gwd | m s-1 | xyz | eastward wind |
| V | Gwd | m s-1 | xyz | northward wind |
| SGH | Gwd | m | xy | standard deviation of topography |
| PREF | Gwd | Pa | z | reference air pressure |
| KPBL | Gwd | 1 | xy | planetary boundary layer level |
| DTDT_moist | Gwd | K s-1 | xyz | T tendency due to moist |
| CNV_FRC | Gwd | 1 | xy | convective fraction |
| DXC | Gwd | m | xy | cgrid delta x |
| AIRDENS | HEMCO | kgm-3 | xyz | air density |
| ZLE | HEMCO | m | xyz | geopotential height |
| PS | HEMCO | Pa | xy | surface pressure |
| AREA | HEMCO | m2 | xy | grid cell area |
| U10M | HEMCO | ms | xy | 10-meter eastward wind |
| V10M | HEMCO | ms | xy | 10-meter northward wind |
| FRLAND | HEMCO | 1 | xy | fraction of land |
| FRLANDICE | HEMCO | 1 | xy | fraction of land ice |
| FRLAKE | HEMCO | 1 | xy | fraction of lake |
| FROCEAN | HEMCO | 1 | xy | fraction of ocean |
| TS | HEMCO | K | xy | surface skin temperature |
| T2M | HEMCO | K | xy | 2-meter air temperature |
| ALBVF | HEMCO | 1 | xy | surface albedo for visible diffuse |
| PLE | HEMCO | Pa | xyz | air pressure layer interfaces |
| TROPP | HEMCO | Pa | xy | tropopause pressure based on blended estimate |
| T | HEMCO | K | xyz | air temperature |
| Z0H | HEMCO | m | xy | surface roughness |
| USTAR | HEMCO | ms | xy | surface velocity scale |
| WET1 | HEMCO | 1 | xy | surface soil wetness |
| WET2 | HEMCO | 1 | xy | root soil wetness |
| Q | HEMCO | kgkg | xyz | specific humidity |
| SNOMAS | HEMCO | kg m-2 | xy | snow mass |
| SNOWDP | HEMCO | m | xy | snow depth |
| LWI | HEMCO | 1 | xy | land-ocean-ice mask |
| LAI | HEMCO | 1 | xy | leaf area index |
| CNV_MFC | HEMCO | kgm2s | xyz | cumulative mass flux |
| DRPAR | HEMCO | Wm2 | xy | surface downwelling par beam flux |
| DFPAR | HEMCO | Wm2 | xy | surface downwelling par diffuse flux |
| SWNDSRF | HEMCO | Wm2 | xy | surface net downward shortwave flux |
| CLDTT | HEMCO | 1 | xy | total cloud area fraction |
| DUDT | IAU | m s-1 | xyz | eastward wind analysis increment |
| DVDT | IAU | m s-1 | xyz | northward wind analysis increment |
| DTDT | IAU | K | xyz | temperature analysis increment |
| DPEDT | IAU | Pa | xyz | edge pressure analysis increment |
| DQVDT | IAU | kg kg-1 | xyz | specific humidity analysis increment |
| DO3DT | IAU | ppmv | xyz | ozone analysis increment |
| DTSDT | IAU | K | xy | skin temparature increment |
| AGCM_Exports | IAU | X | xy | export iau increments |
| PLE | Irrad | Pa | xyz | air pressure |
| T | Irrad | K | xyz | air temperature |
| QV | Irrad | kg kg-1 | xyz | specific humidity |
| QL | Irrad | kg kg-1 | xyz | mass fraction of cloud liquid water in air |
| QI | Irrad | kg kg-1 | xyz | mass fraction of cloud ice in air |
| QR | Irrad | kg kg-1 | xyz | mass fraction of rain water in air |
| QS | Irrad | kg kg-1 | xyz | mass fraction of snow in air |
| RL | Irrad | m | xyz | effective radius of cloud liquid water particles |
| RI | Irrad | m | xyz | effective radius of cloud ice particles |
| RR | Irrad | m | xyz | effective radius of rain particles |
| RS | Irrad | m | xyz | effective radius of snow particles |
| O3 | Irrad | kg kg-1 | xyz | ozone mass mixing ratio |
| CH4 | Irrad | pppv | xyz | methane concentration |
| N2O | Irrad | pppv | xyz | nitrous oxide concentration |
| CFC11 | Irrad | pppv | xyz | CFC11 concentration |
| CFC12 | Irrad | pppv | xyz | CFC12 concentration |
| HCFC22 | Irrad | pppv | xyz | HCFC22 concentration |
| FCLD | Irrad | 1 | xyz | cloud area fraction in atmosphere layer |
| TS | Irrad | K | xy | surface skin temperature |
| EMIS | Irrad | 1 | xy | surface emissivity |
| PREF | Irrad | Pa | z | reference air pressure |
| TSINST | Irrad | K | xy | surface skin temperature |
| AERO | Irrad | kg kg-1 | xyz | aerosols |
| ALW | Lake | W m-2 | tile | linearization of surface upwelling longwave flux |
| BLW | Lake | W m-2 K-1 | tile | linearization of surface upwelling longwave flux |
| DRPAR | Lake | W m-2 | tile | surface downwelling par beam flux |
| DFPAR | Lake | W m-2 | tile | surface downwelling par diffuse flux |
| DRNIR | Lake | W m-2 | tile | surface downwelling nir beam flux |
| DFNIR | Lake | W m-2 | tile | surface downwelling nir diffuse flux |
| DRUVR | Lake | W m-2 | tile | surface downwelling uvr beam flux |
| DFUVR | Lake | W m-2 | tile | surface downwelling uvr diffuse flux |
| LWDNSRF | Lake | W m-2 | tile | surface downwelling longwave flux |
| EVAP | Lake | kg m-2 s-1 | tile | evaporation |
| SH | Lake | W m-2 | tile | upward sensible heat flux |
| DEVAP | Lake | kg m-2 s-1 | tile | derivative of evaporation |
| DSH | Lake | W m-2 | tile | derivative of upward sensible heat flux |
| SNO | Lake | kg m-2 s-1 | tile | snowfall |
| PCU | Lake | kg m-2 s-1 | tile | liquid water convective precipitation |
| PLS | Lake | kg m-2 s-1 | tile | liquid water large scale precipitation |
| TA | Lake | K | tile | surface air temperature |
| QA | Lake | kg kg-1 | tile | surface air specific humidity |
| UU | Lake | m s-1 | tile | surface wind speed |
| UWINDLMTILE | Lake | m s-1 | tile | levellm uwind |
| VWINDLMTILE | Lake | m s-1 | tile | levellm vwind |
| DZ | Lake | m | tile | surface layer height |
| PS | Lake | Pa | tile | surface pressure |
| THATM | Lake | K | tile | effective surface skin temperature |
| QHATM | Lake | kg kg-1 | tile | effective surface specific humidity |
| CTATM | Lake | kg m-2 s-1 | tile | surface exchange coefficient for heat |
| CQATM | Lake | kg m-2 s-1 | tile | surface exchange coefficient for moisture |
| ALW | Landice | W m-2 | tile | linearization of surface upwelling longwave flux |
| BLW | Landice | W m-2 K-1 | tile | linearization of surface upwelling longwave flux |
| DRPAR | Landice | W m-2 | tile | surface downwelling par beam flux |
| DFPAR | Landice | W m-2 | tile | surface downwelling par diffuse flux |
| DRNIR | Landice | W m-2 | tile | surface downwelling nir beam flux |
| DFNIR | Landice | W m-2 | tile | surface downwelling nir diffuse flux |
| DRUVR | Landice | W m-2 | tile | surface downwelling uvr beam flux |
| DFUVR | Landice | W m-2 | tile | surface downwelling uvr diffuse flux |
| LWDNSRF | Landice | W m-2 | tile | surface downwelling longwave flux |
| EVAP | Landice | kg m-2 s-1 | tile | evaporation |
| SH | Landice | W m-2 | tile | upward sensible heat flux |
| DEVAP | Landice | kg m-2 s-1 | tile | derivative of evaporation |
| DSH | Landice | W m-2 | tile | derivative of upward sensible heat flux |
| SNO | Landice | kg m-2 s-1 | tile | snowfall |
| TA | Landice | K | tile | surface air temperature |
| QA | Landice | kg kg-1 | tile | surface air specific humidity |
| UU | Landice | m s-1 | tile | surface wind speed |
| UWINDLMTILE | Landice | m s-1 | tile | levellm uwind |
| VWINDLMTILE | Landice | m s-1 | tile | levellm vwind |
| DZ | Landice | m | tile | surface layer height |
| PS | Landice | Pa | tile | surface pressure |
| PCU | Landice | kg m-2 s-1 | tile | liquid water convective precipitation |
| PLS | Landice | kg m-2 s-1 | tile | liquid water large scale precipitation |
| THATM | Landice | K | tile | effective surface skin temperature |
| QHATM | Landice | kg kg-1 | tile | effective surface specific humidity |
| CTATM | Landice | kg m-2 s-1 | tile | surface exchange coefficient for heat |
| CQATM | Landice | kg m-2 s-1 | tile | surface exchange coefficient for moisture |
| DUDP | Landice | kg m-2 s-1 | tile | dust dry depos all bins |
| DUSV | Landice | kg m-2 s-1 | tile | dust wet depos conv scav all bins |
| DUWT | Landice | kg m-2 s-1 | tile | dust wet depos ls scav all bins |
| DUSD | Landice | kg m-2 s-1 | tile | dust gravity sett all bins |
| BCDP | Landice | kg m-2 s-1 | tile | black carbon dry depos all bins |
| BCSV | Landice | kg m-2 s-1 | tile | black carbon wet depos conv scav all bins |
| BCWT | Landice | kg m-2 s-1 | tile | black carbon wet depos ls scav all bins |
| BCSD | Landice | kg m-2 s-1 | tile | black carbon gravity sett all bins |
| OCDP | Landice | kg m-2 s-1 | tile | organic carbon dry depos all bins |
| OCSV | Landice | kg m-2 s-1 | tile | organic carbon wet depos conv scav all bins |
| OCWT | Landice | kg m-2 s-1 | tile | organic carbon wet depos ls scav all bins |
| OCSD | Landice | kg m-2 s-1 | tile | organic carbon gravity sett all bins |
| SUDP | Landice | kg m-2 s-1 | tile | sulfate dry depos all bins |
| SUSV | Landice | kg m-2 s-1 | tile | sulfate wet depos conv scav all bins |
| SUWT | Landice | kg m-2 s-1 | tile | sulfate wet depos ls scav all bins |
| SUSD | Landice | kg m-2 s-1 | tile | sulfate gravity sett all bins |
| SSDP | Landice | kg m-2 s-1 | tile | sea salt dry depos all bins |
| SSSV | Landice | kg m-2 s-1 | tile | sea salt wet depos conv scav all bins |
| SSWT | Landice | kg m-2 s-1 | tile | sea salt wet depos ls scav all bins |
| SSSD | Landice | kg m-2 s-1 | tile | sea salt gravity sett all bins |
| SH | MAMchem | Wm2 | xy | Sensible heat flux |
| Z0H | MAMchem | m | xy | Surface roughness for heat |
| LAI | MAMchem | 1 | xy | Leaf area index |
| LWI | MAMchem | 1 | xy | Land-water-ice flags |
| ZPBL | MAMchem | m | xy | PBL depth |
| FRLAND | MAMchem | 1 | xy | Land fraction |
| FRLAKE | MAMchem | 1 | xy | Lake fraction |
| FROCEAN | MAMchem | 1 | xy | Ocean fraction |
| FRACI | MAMchem | 1 | xy | Ice fraction |
| TS | MAMchem | K | xy | Surface skin temperature |
| CN_PRCP | MAMchem | kg m-2 s-1 | xy | Conv precip at the ground |
| NCN_PRCP | MAMchem | kg m-2 s-1 | xy | Non-convective precipitation |
| TROPP | MAMchem | Pa | xy | Tropopause pressure |
| USTAR | MAMchem | m s-1 | xy | Surface (friction) velocity scale |
| U10M | MAMchem | m s-1 | xy | EW 10-meter wind speed |
| V10M | MAMchem | m s-1 | xy | NS 10-meter wind speed |
| U10N | MAMchem | m s-1 | xy | Equivalent neutral 10-meter eastward wind speed |
| V10N | MAMchem | m s-1 | xy | Equivalent neutral 10-meter northward wind speed |
| WET1 | MAMchem | 1 | xy | Surface Soil Wetness |
| FCLD | MAMchem | 1 | xyz | Cloud fraction |
| RH2 | MAMchem | 1 | xyz | Relative humidity |
| Q | MAMchem | kg kg-1 | xyz | Specific Humidity |
| T | MAMchem | K | xyz | Air Temperature (from Dynamics) |
| AIRDENS | MAMchem | kg m-3 | xyz | Air density |
| PFL_LSAN | MAMchem | kg m-2 s-1 | xyz | 3D flux of liquid nonconvective precipitation |
| PFI_LSAN | MAMchem | kg m-2 s-1 | xyz | 3D flux of ice nonconvective precipitation |
| CNV_MFC | MAMchem | kg m-2 s-1 | xyz | Cumulative mass flux |
| CNV_MFD | MAMchem | kg m-2 s-1 | xyz | Detraining mass flux |
| DELP | MAMchem | Pa | xyz | Pressure thickness |
| PLE | MAMchem | Pa | xyz | Edge pressure |
| ZLE | MAMchem | m | xyz | Edge heights |
| U | MAMchem | m s-1 | xyz | Eastward (EW) wind |
| V | MAMchem | m s-1 | xyz | Northward (NS) wind |
| SO2 | MAMchem | mol mol-1 | xyz | Sulfur dioxide (SO2 gas) |
| H2SO4 | MAMchem | mol mol-1 | xyz | Sulfuric acid (H2SO4 gas) |
| NH3 | MAMchem | mol mol-1 | xyz | Ammonia (NH3 gas) |
| SOA_GAS | MAMchem | mol mol-1 | xyz | Secondary Organic Aerosols (SOA gas) |
| pSO4_aq | MAMchem | mol mol-1 s-1 | xyz | Production rate of sulfate (SO4) in aqueous phase |
| pNH4_aq | MAMchem | mol mol-1 s-1 | xyz | Production rate of ammonium (NH4) in aqueous phase |
| DDT_DMS_gas | MAMchem | mol mol-1 s-1 | xyz | Dimethyl sulfide (DMS gas) tendency due to gas phase chemistry |
| DDT_MSA_gas | MAMchem | mol mol-1 s-1 | xyz | Methanesulfonic acid (MSA gas) tendency due to gas phase chemistry |
| DDT_SO2_gas | MAMchem | mol mol-1 s-1 | xyz | Sulfur dioxide (SO2 gas) tendency due to gas phase chemistry |
| DDT_H2SO4_gas | MAMchem | mol mol-1 s-1 | xyz | Sulfuric acid (H2SO4 gas) tendency due to gas phase chemistry |
| DDT_NH3_gas | MAMchem | mol mol-1 s-1 | xyz | Ammonia (NH3 gas) tendency due to gas phase chemistry |
| DDT_SOA_GAS_gas | MAMchem | mol mol-1 s-1 | xyz | Secondary Organic Aerosols (SOA gas) tendency due to gas phase chemistry |
| \_DMS_gas | MAMchem | mol mol-1 s-1 | xyz | Dimethyl sulfide (DMS) before gas phase chemistry |
| \_MSA_gas | MAMchem | mol mol-1 s-1 | xyz | Methanesulfonic acid (MSA) befoe gas phase chemistry |
| \_SO2_gas | MAMchem | mol mol-1 s-1 | xyz | Sulfur dioxide (SO2) before gas phase chemistry |
| \_H2SO4_gas | MAMchem | mol mol-1 s-1 | xyz | Sulfuric acid (H2SO4 gas) before gas phase chemistry |
| \_NH3_gas | MAMchem | mol mol-1 s-1 | xyz | Ammonia (NH3) before gas phase chemistry |
| \_SOA_GAS_gas | MAMchem | mol mol-1 s-1 | xyz | Secondary Organic Aerosols (SOA gas) before gas phase chemistry |
| DDT_DMS_aq | MAMchem | mol mol-1 s-1 | xyz | Dimethyl sulfide (DMS gas) tendency due to aqueous phase chemistry |
| DDT_MSA_aq | MAMchem | mol mol-1 s-1 | xyz | Methanesulfonic acid (MSA gas) tendency due to aqueous phase chemistry |
| DDT_SO2_aq | MAMchem | mol mol-1 s-1 | xyz | Sulfur dioxide (SO2 gas) tendency due to aqueous phase chemistry |
| DDT_H2SO4_aq | MAMchem | mol mol-1 s-1 | xyz | Sulfuric acid (H2SO4 gas) tendency due to aqueous phase chemistry |
| DDT_NH3_aq | MAMchem | mol mol-1 s-1 | xyz | Ammonia (NH3 gas) tendency due to aqueous phase chemistry |
| DDT_SOA_GAS_aq | MAMchem | mol mol-1 s-1 | xyz | Secondary Organic Aerosols (SOA gas) tendency due to aqueous phase chemistry |
| \_DMS_aq | MAMchem | mol mol-1 s-1 | xyz | Dimethyl sulfide (DMS gas) before aqueous phase chemistry |
| \_MSA_aq | MAMchem | mol mol-1 s-1 | xyz | Methanesulfonic acid (MSA gas) before aqueous phase chemistry |
| \_SO2_aq | MAMchem | mol mol-1 s-1 | xyz | Sulfur dioxide (SO2 gas) before aqueous phase chemistry |
| \_H2SO4_aq | MAMchem | mol mol-1 s-1 | xyz | Sulfuric acid (H2SO4 gas) before aqueous phase chemistry |
| \_NH3_aq | MAMchem | mol mol-1 s-1 | xyz | Ammonia (NH3 gas) tendency before aqueous phase chemistry |
| \_SOA_GAS_aq | MAMchem | mol mol-1 s-1 | xyz | Secondary Organic Aerosols (SOA gas) before aqueous phase chemistry |
| BC_EMIS_FIRE | MAMchem | kg m-2 s-1 | xy | BC emissions - biomass burning |
| BC_EMIS_BIOFUEL | MAMchem | kg m-2 s-1 | xy | BC emissions - biofuel |
| BC_EMIS_FOSSILFUEL | MAMchem | kg m-2 s-1 | xy | BC emissions - fossil fuels |
| BC_EMIS_SHIP | MAMchem | kg m-2 s-1 | xy | BC emissions - ships |
| OC_EMIS_FIRE | MAMchem | kg m-2 s-1 | xy | OC emissions - biomass burning |
| OC_EMIS_BIOFUEL | MAMchem | kg m-2 s-1 | xy | OC emissions - biofuel |
| OC_EMIS_FOSSILFUEL | MAMchem | kg m-2 s-1 | xy | OC emissions - fossil fuels |
| OC_EMIS_SHIP | MAMchem | kg m-2 s-1 | xy | OC emissions - ships |
| SO4_EMIS_SHIP | MAMchem | kg m-2 s-1 | xy | SO4 emissions - ships |
| GINOUX_DU | MAMchem | 1 | xy | Ginoux dust source |
| SH | MATRIXchem | Wm2 | xy | Sensible heat flux |
| Z0H | MATRIXchem | m | xy | Surface roughness for heat |
| LAI | MATRIXchem | 1 | xy | Leaf area index |
| LWI | MATRIXchem | 1 | xy | Land-water-ice flags |
| ZPBL | MATRIXchem | m | xy | PBL depth |
| FRLAND | MATRIXchem | 1 | xy | Land fraction |
| FRLAKE | MATRIXchem | 1 | xy | Lake fraction |
| FRACI | MATRIXchem | 1 | xy | Ice fraction |
| TROPP | MATRIXchem | Pa | xy | Tropopause pressure |
| USTAR | MATRIXchem | m s-1 | xy | Surface (friction) velocity scale |
| U10M | MATRIXchem | m s-1 | xy | EW 10-meter wind speed |
| V10M | MATRIXchem | m s-1 | xy | NS 10-meter wind speed |
| U10N | MATRIXchem | m s-1 | xy | Equivalent neutral 10-meter eastward wind speed |
| V10N | MATRIXchem | m s-1 | xy | Equivalent neutral 10-meter northward wind speed |
| WET1 | MATRIXchem | 1 | xy | Surface Soil Wetness |
| FCLD | MATRIXchem | 1 | xyz | Cloud fraction |
| RH2 | MATRIXchem | 1 | xyz | Relative humidity |
| Q | MATRIXchem | kg kg-1 | xyz | Specific Humidity |
| T | MATRIXchem | K | xyz | Air Temperature (from Dynamics) |
| AIRDENS | MATRIXchem | kg m-3 | xyz | Air density |
| DQDT | MATRIXchem | kg kg-1 s-1 | xyz | Q tendency - moist physics |
| DELP | MATRIXchem | Pa | xyz | Pressure thickness |
| PLE | MATRIXchem | Pa | xyz | Edge pressure |
| ZLE | MATRIXchem | m | xyz | Edge heights |
| U | MATRIXchem | m s-1 | xyz | Eastward (EW) wind |
| V | MATRIXchem | m s-1 | xyz | Northward (NS) wind |
| SO2 | MATRIXchem | mol mol-1 | xyz | Sulfur dioxide (SO2 gas) |
| H2SO4 | MATRIXchem | mol mol-1 | xyz | Sulfuric acid (H2SO4 gas) |
| NH3 | MATRIXchem | mol mol-1 | xyz | Ammonia (NH3 gas) |
| SOA_GAS | MATRIXchem | mol mol-1 | xyz | Secondary Organic Aerosols (SOA gas) |
| pSO4_aq | MATRIXchem | mol mol-1 s-1 | xyz | Production rate of sulfate (SO4) in aqueous phase |
| pNH4_aq | MATRIXchem | mol mol-1 s-1 | xyz | Production rate of ammonium (NH4) in aqueous phase |
| SO2_EMIS_FIRES | MATRIXchem | kg m-2 s-1 | xy | SO2 emissions from biomass burning |
| SO2_EMIS_NONENERGY | MATRIXchem | kg m-2 s-1 | xy | SO2 emissions from non-energy sectors |
| SO2_EMIS_ENERGY | MATRIXchem | kg m-2 s-1 | xy | SO2 emissions from energy sector |
| SO2_EMIS_SHIPPING | MATRIXchem | kg m-2 s-1 | xy | SO2 emissions from shipping sector |
| SO2_EMIS_AVIATION_LTO | MATRIXchem | kg m-2 s-1 | xy | SO2 emissions from aviation (LTO layer) |
| SO2_EMIS_AVIATION_CDS | MATRIXchem | kg m-2 s-1 | xy | SO2 emissions from aviation (CDS layer) |
| SO2_EMIS_AVIATION_CRS | MATRIXchem | kg m-2 s-1 | xy | SO2 emissions from aviation (CRS layer) |
| BC_EMIS_FIRE | MATRIXchem | kg m-2 s-1 | xy | BC emissions - biomass burning |
| BC_EMIS_BIOFUEL | MATRIXchem | kg m-2 s-1 | xy | BC emissions - biofuel |
| BC_EMIS_FOSSILFUEL | MATRIXchem | kg m-2 s-1 | xy | BC emissions - fossil fuels |
| BC_EMIS_SHIP | MATRIXchem | kg m-2 s-1 | xy | BC emissions - ships |
| OC_EMIS_FIRE | MATRIXchem | kg m-2 s-1 | xy | OC emissions - biomass burning |
| OC_EMIS_BIOFUEL | MATRIXchem | kg m-2 s-1 | xy | OC emissions - biofuel |
| OC_EMIS_FOSSILFUEL | MATRIXchem | kg m-2 s-1 | xy | OC emissions - fossil fuels |
| OC_EMIS_SHIP | MATRIXchem | kg m-2 s-1 | xy | OC emissions - ships |
| SO4_EMIS_SHIP | MATRIXchem | kg m-2 s-1 | xy | SO4 emissions - ships |
| GINOUX_DU | MATRIXchem | 1 | xy | Ginoux dust source |
| TAUX | MOM_GEOS5Plug | N m-2 | xy | Agrid eastward stress on ocean |
| TAUY | MOM_GEOS5Plug | N m-2 | xy | Agrid northward stress on ocean |
| PS | MOM_GEOS5Plug | Pa | xy | Surface Atmospheric Pressure |
| PICE | MOM_GEOS5Plug | Pa | xy | pressure due to ice weight |
| SWHEAT | MOM_GEOS5Plug | W m-2 | xyz | solar heating rate |
| LWFLX | MOM_GEOS5Plug | W m-2 | xy | surface net downward longwave flux |
| SHFLX | MOM_GEOS5Plug | W m-2 | xy | upward sensible heat flux |
| QFLUX | MOM_GEOS5Plug | kg m-2 s-1 | xy | evaporation |
| RAIN | MOM_GEOS5Plug | kg m-2 s-1 | xy | ocean rainfall |
| SNOW | MOM_GEOS5Plug | kg m-2 s-1 | xy | ocean snowfall |
| SFLX | MOM_GEOS5Plug | kg m-2 s-1 | xy | salt flux from sea ice to ocean |
| PENUVR | MOM_GEOS5Plug | W m-2 | xy | net downward penetrating direct UV flux |
| PENPAR | MOM_GEOS5Plug | W m-2 | xy | net downward penetrating direct PAR flux |
| PENUVF | MOM_GEOS5Plug | W m-2 | xy | net downward penetrating diffuse UV flux |
| PENPAF | MOM_GEOS5Plug | W m-2 | xy | net downward penetrating diffuse PAR flux |
| DRNIR | MOM_GEOS5Plug | W m-2 | xy | net surface downwelling nir beam flux |
| DFNIR | MOM_GEOS5Plug | W m-2 | xy | net surface downwelling nir diffuse flux |
| TR | MOM_GEOS5Plug | 1 | xyz | tracer mixing ratios |
| DISCHARGE | MOM_GEOS5Plug | kg m-2 s-1 | xy | river discharge at ocean points |
| STROCNXB | MOM_GEOS5Plug | N m-2 | xy | x stress at base of ice weighted by aiu |
| STROCNYB | MOM_GEOS5Plug | N m-2 | xy | y stress at base of ice weighted by aiu |
| AICEU | MOM_GEOS5Plug | 1 | xy | ice concentration of grid cell Bgrid |
| PLE | Moist | Pa | xyz | air pressure |
| PKE | Moist | Pa\$^\kappa\$ | xyz | edge p\$^\kappa\$ |
| PLK | Moist | Pa\$^\kappa\$ | xyz | mid-layer p\$^\kappa\$ |
| PREF | Moist | Pa | z | reference air pressure |
| KH | Moist | m+2 s-1 | xyz | scalar diffusivity |
| TKE | Moist | m+2 s-2 | xyz | turbulent kinetic energy |
| TH | Moist | K | xyz | potential temperature |
| U | Moist | m s-1 | xyz | eastward wind |
| V | Moist | m s-1 | xyz | northward wind |
| W | Moist | m s-1 | xyz | vertical velocity |
| TS | Moist | K | xy | surface temperature |
| SNOMAS | Moist | kgm2 | xy | snow mass |
| FRLANDICE | Moist | 1 | xy | areal landice fraction |
| FRLAND | Moist | 1 | xy | areal land fraction |
| FROCEAN | Moist | 1 | xy | areal ocean fraction |
| MTR | Moist | X | xyz | tracers for moist |
| KPBL | Moist | 1 | xy | planetary boundary layer level |
| KPBL_SC | Moist | 1 | xy | boundary layer level for UW shlw |
| AERO_ACI | Moist | 1 | xyz | aerosol cloud interaction |
| TAUGWX | Moist | N m-2 | xy | surface eastward gravity wave stress |
| TAUGWY | Moist | N m-2 | xy | surface northward gravity wave stress |
| TAUX | Moist | N m-2 | xy | eastward surface stress on air |
| TAUY | Moist | N m-2 | xy | northward surface stress on air |
| TAUOROX | Moist | N m-2 | xy | surface eastward orographic gravity wave stress |
| TAUOROY | Moist | N m-2 | xy | surface northward orographic gravity wave stress |
| OMEGA | Moist | Pa s-1 | xyz | vertical pressure velocity |
| ALH | Moist | m | xyz | Blackadar length scale for scalars |
| RADLW | Moist | K s-1 | xyz | air temperature tendency due to longwave |
| RADSW | Moist | K s-1 | xyz | air temperature tendency due to longwave |
| WSUB_NATURE | Moist | m2 s-2 | xyz | variance in wsub from the nature run |
| TROPP | Moist | Pa | xy | tropopause pressure based on blended estimate |
| QVAINC | Moist | kg kg-1 | xyz | specific humidity analysis increment |
| T | Moist | K | xyz | air temperature |
| DTDTDYN | Moist | K s-1 | xyz | tendency of air temperature due to dynamics |
| DQVDTDYN | Moist | kgkgs | xyz | tendency of specific humidity due to dynamics |
| QV_DYN_IN | Moist | kg kg-1 | xyz | spec humidity at begin of time step |
| T_DYN_IN | Moist | K | xyz | temperature at begin of time step |
| U_DYN_IN | Moist | m s-1 | xyz | u wind at begin of time step |
| V_DYN_IN | Moist | m s-1 | xyz | v wind at begin of time step |
| PLE_DYN_IN | Moist | Pa | xyz | edge pressure at begin of time step |
| AREA | Moist | m+2 | xy | agrid cell area |
| USTAR | Moist | m s-1 | xy | surface velocity scale |
| TSTAR | Moist | K | xy | surface temperature scale |
| QSTAR | Moist | kg kg-1 | xy | surface moisture scale |
| T2M | Moist | K | xy | 2-meter air temperature |
| Q2M | Moist | kg kg-1 | xy | 2-meter specific humidity |
| TA | Moist | K | xy | surface air temperature |
| QA | Moist | kg kg-1 | xy | surface air specific humidity |
| SH | Moist | W m-2 | xy | sensible heat flux |
| EVAP | Moist | kg m-2 s-1 | xy | evaporation |
| PHIS | Moist | m+2 s-2 | xy | surface geopotential height |
| DTDT_BL | Moist | K s-1 | xyz | tendency of air temperature due to bound layer |
| DQDT_BL | Moist | kg kg-1 s-1 | xyz | tendency of spec humidity due to bound layer |
| NI_regionMask | NI | 1 | xy | source species |
| UNKNOWN | NI | kg m-2 s-1 | xy |  |
| UNKNOWN | NI | kg m-2 s-1 | xy |  |
| UNKNOWN | NI | kg m-2 s-1 | xy |  |
| UNKNOWN | NI | kg m-2 s-1 | xy |  |
| UNKNOWN | NI | kg m-2 s-1 | xy |  |
| UNKNOWN | NI | kg m-2 s-1 | xy |  |
| UNKNOWN | NI | kg m-2 s-1 | xy |  |
| UNKNOWN | NI |  | xyz |  |
| O3_ireg | O3 | kg s-1 m-2 | xy | O3 emissions |
| UNKNOWN | O3 | kg s-1 m-2 | xy | O3 emissions |
| UNKNOWN | O3 | kg s-1 m-2 | xy | O3 emissions |
| UNKNOWN | O3 | kg s-1 m-2 | xy | O3 emissions |
| UNKNOWN | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | oc aviation lto |
| UNKNOWN | OC | 1 | xy | oc aviation cds |
| UNKNOWN | OC | 1 | xy | oc aviation crs |
| UNKNOWN | OC | kg m-3 s-1 | xyz | SOA from Anthropogenic and biomass burning VOC |
| UNKNOWN | OC | 1 | xy | oc nei bot |
| UNKNOWN | OC | 1 | xy | oc nei top |
| CHLOROPHYLLinc | Oceanbio | mg m-3 | xyz | chlorophyll concentration increment |
| DH | Oceanbio | dyn-m | xyz | Layer mass |
| TIRRQ | Oceanbiogeochem | umol quanta m-2 s-1 | xyz | total irradiance in quanta |
| PS | Oceanbiogeochem | Pa | xy | surface pressure |
| UU | Oceanbiogeochem | m s-1 | xy | surface wind speed |
| DH | Oceanbiogeochem | m | xyz | layer thickness |
| T | Oceanbiogeochem | K | xyz | potential temperature |
| S | Oceanbiogeochem | psu | xyz | Salinity |
| FRACICE | Oceanbiogeochem | 1 | xy | fractional cover of seaice |
| DUDP | Oceanbiogeochem | kg m-2 s-1 | xy | dry dust deposition |
| DUWT | Oceanbiogeochem | kg m-2 s-1 | xy | Wet Dust Deposition |
| DUSD | Oceanbiogeochem | kg m-2 s-1 | xy | Dust Sedimentation |
| BCDP | Oceanbiogeochem | kg m-2 s-1 | xy | Black Carbon Dry Deposition |
| BCWT | Oceanbiogeochem | kg m-2 s-1 | xy | Black Carbon Wet Deposition |
| OCDP | Oceanbiogeochem | kg m-2 s-1 | xy | Organic Carbon Dry Deposition |
| OCWT | Oceanbiogeochem | kg m-2 s-1 | xy | Organic Carbon Wet Deposition |
| CO2SC | Oceanbiogeochem | 1e-6 | xy | atmospheric co2 |
| CDOMABSQ | Oceanbiogeochem | umol quanta k-2 s-1 | xyz | quanta absorbed by CDOM |
| CHLOROPHYLLinc | Oceanbiogeochem | mg m-3 | xyz | chlorophyll concentration increment |
| TAUXW | Ogcm | N m-2 | tile | eastward stress on ocean |
| TAUYW | Ogcm | N m-2 | tile | northward stress on ocean |
| TAUXI | Ogcm | N m-2 | tile | eastward stress on ice |
| TAUYI | Ogcm | N m-2 | tile | northward stress on ice |
| OUSTAR3 | Ogcm | m+3 s-3 | tile | ocean ustar cubed |
| UU | Ogcm | m s-1 | tile | surface wind speed |
| PS | Ogcm | Pa | tile | surface air pressure |
| PENUVR | Ogcm | W m-2 | tile | net downward penetrating direct UV flux |
| PENPAR | Ogcm | W m-2 | tile | net downward penetrating direct PAR flux |
| PENUVF | Ogcm | W m-2 | tile | net downward penetrating diffuse UV flux |
| PENPAF | Ogcm | W m-2 | tile | net downward penetrating diffuse PAR flux |
| DRNIR | Ogcm | W m-2 | tile | net surface downwelling nir beam flux |
| DFNIR | Ogcm | W m-2 | tile | net surface downwelling nir diffuse flux |
| DISCHRG | Ogcm | kg m-2 s-1 | tile | river discharge at ocean points |
| CO2SC | Ogcm | 1e-6 | tile | CO2 Surface Concentration Bin 001 |
| DUDP | Ogcm | kg m-2 s-1 | tile | Dust Dry Deposition |
| DUWT | Ogcm | kg m-2 s-1 | tile | Dust Wet Deposition |
| DUSD | Ogcm | kg m-2 s-1 | tile | Dust Sedimentation |
| BCDP | Ogcm | kg m-2 s-1 | tile | Black Carbon Dry Deposition |
| BCWT | Ogcm | kg m-2 s-1 | tile | Black Carbon Wet Deposition |
| OCDP | Ogcm | kg m-2 s-1 | tile | Organic Carbon Dry Deposition |
| OCWT | Ogcm | kg m-2 s-1 | tile | Organic Carbon Wet Deposition |
| FSWBAND | Ogcm | W m-2 | tile | net surface downward shortwave flux per band in air |
| FSWBANDNA | Ogcm | W m-2 | tile | net surface downward shortwave flux per band in air assuming no aerosol |
| HI | Ogcm | kg | tile | seaice skin layer mass |
| SI | Ogcm | psu | tile | seaice skin salinity |
| FRACICE | Ogcm | 1 | tile | fractional cover of seaice |
| TI | Ogcm | K | tile | seaice skin temperature |
| VOLICE | Ogcm | m | tile | ice category volume per unit area of grid cell |
| VOLSNO | Ogcm | m | tile | sno category volume per unit area of grid cell |
| ERGICE | Ogcm | J m-2 | tile | ice category layer internal energy |
| ERGSNO | Ogcm | J m-2 | tile | snow category layer internal energy |
| TAUAGE | Ogcm | s | tile | volume weighted mean ice age |
| MPOND | Ogcm | m | tile | pond volume |
| TI | Ogcm | K | tile | seaice skin temperature |
| LWFLX | Ogcm | W m-2 | tile | surface net downward longwave flux |
| SHFLX | Ogcm | W m-2 | tile | upward sensible heat flux |
| QFLUX | Ogcm | kg m-2 s-1 | tile | evaporation |
| SNOW | Ogcm | kg m-2 s-1 | tile | ocean snowfall |
| RAIN | Ogcm | kg m-2 s-1 | tile | ocean rainfall |
| FRESH | Ogcm | kg m-2 s-1 | tile | fresh water flux due to thermodynamics |
| FSALT | Ogcm | kg m-2 s-1 | tile | salt flux due to thermodynamics |
| FHOCN | Ogcm | W m-2 | tile | heat flux due to thermodynamics |
| ALW | Openwater | W m-2 | tile | linearization of surface upwelling longwave flux |
| BLW | Openwater | W m-2 K-1 | tile | linearization of surface upwelling longwave flux |
| LWDNSRF | Openwater | W m-2 | tile | surface downwelling longwave flux |
| DRPAR | Openwater | W m-2 | tile | surface downwelling par beam flux |
| DFPAR | Openwater | W m-2 | tile | surface downwelling par diffuse flux |
| DRNIR | Openwater | W m-2 | tile | surface downwelling nir beam flux |
| DFNIR | Openwater | W m-2 | tile | surface downwelling nir diffuse flux |
| DRUVR | Openwater | W m-2 | tile | surface downwelling uvr beam flux |
| DFUVR | Openwater | W m-2 | tile | surface downwelling uvr diffuse flux |
| EVAP | Openwater | kg m-2 s-1 | tile | evaporation |
| SH | Openwater | W m-2 | tile | upward sensible heat flux |
| TAUX | Openwater | N m-2 | tile | eastward surface stress |
| TAUY | Openwater | N m-2 | tile | northward surface stress |
| DEVAP | Openwater | kg m-2 s-1 | tile | derivative of evaporation |
| DSH | Openwater | W m-2 | tile | derivative of upward sensible heat flux |
| SNO | Openwater | kg m-2 s-1 | tile | snowfall |
| TA | Openwater | K | tile | surface air temperature |
| QA | Openwater | kg kg-1 | tile | surface air specific humidity |
| UU | Openwater | m s-1 | tile | surface wind speed |
| UWINDLMTILE | Openwater | m s-1 | tile | levellm uwind |
| VWINDLMTILE | Openwater | m s-1 | tile | levellm vwind |
| DZ | Openwater | m | tile | surface layer height |
| PS | Openwater | Pa | tile | surface pressure |
| PCU | Openwater | kg m-2 s-1 | tile | liquid water convective precipitation |
| PLS | Openwater | kg m-2 s-1 | tile | liquid water large scale precipitation |
| THATM | Openwater | K | tile | effective surface skin temperature |
| QHATM | Openwater | kg kg-1 | tile | effective surface specific humidity |
| UHATM | Openwater | m s-1 | tile | effective surface zonal velocity |
| VHATM | Openwater | m s-1 | tile | effective surface meridional velocity |
| CTATM | Openwater | kg m-2 s-1 | tile | surface exchange coefficient for heat |
| CQATM | Openwater | kg m-2 s-1 | tile | surface exchange coefficient for moisture |
| CMATM | Openwater | kg m-2 s-1 | tile | surface exchange coefficient for momentum |
| FRACI | Openwater | 1 | tile | ice covered fraction of tile |
| FRACINEW | Openwater | 1 | tile | ice covered fraction of tile after update |
| UW | Openwater | m s-1 | tile | zonal velocity of surface water |
| VW | Openwater | m s-1 | tile | meridional velocity of surface water |
| KPAR | Openwater | m-1 | tile | PAR extinction coefficient |
| TS_FOUND | Openwater | K | tile | foundation temperature for interface layer |
| SS_FOUND | Openwater | PSU | tile | foundation salinity for interface layer |
| TFREEZE | Openwater | K | tile | freezing temperature for interface layer |
| DTSDT | Openwater | K s-1 | tile | skin temperature analysis tendency |
| DISCHARGE | Openwater | kg m-2 s-1 | tile | river discharge at ocean points |
| UUA | Openwater | m s-1 | tile | interpolated effective surface zonal velocity |
| VVA | Openwater | m s-1 | tile | interpolated effective surface meridional velocity |
| COSZ | Orad | 1 | xy | cosine of the solar zenith angle |
| PENUVR | Orad | W m-2 | xy | net downward penetrating direct UV flux |
| PENPAR | Orad | W m-2 | xy | net downward penetrating direct PAR flux |
| PENUVF | Orad | W m-2 | xy | net downward penetrating diffuse UV flux |
| PENPAF | Orad | W m-2 | xy | net downward penetrating diffuse PAR flux |
| DRNIR | Orad | W m-2 | xy | net surface downwelling nir beam flux |
| DFNIR | Orad | W m-2 | xy | net surface downwelling nir diffuse flux |
| FROCEAN | Orad | 1 | xy | ocean fraction of grid cell |
| DH | Orad | dyn-m | xyz | Layer mass |
| COSZ | OradBio | 1 | xy | cosine of the solar zenith angle |
| PENUVR | OradBio | W m-2 | xy | net downward penetrating direct UV flux |
| PENUVF | OradBio | W m-2 | xy | net downward penetrating diffuse UV flux |
| PENPAR | OradBio | W m-2 | xy | net downward penetrating direct PAR flux |
| PENPAF | OradBio | W m-2 | xy | net downward penetrating diffuse PAR flux |
| FROCEAN | OradBio | 1 | xy | ocean fraction of grid cell |
| DH | OradBio | m | xyz | layer thickness |
| DIATOM | OradBio | mg m-3 | xyz | diatom concentration |
| CHLORO | OradBio | mg m-3 | xyz | chlorophyte concentration |
| CYANO | OradBio | mg m-3 | xyz | cyano-bacteria concentration |
| COCCO | OradBio | mg m-3 | xyz | coccolithophore concentration |
| DINO | OradBio | mg m-3 | xyz | dinoflagellate concentration |
| PHAEO | OradBio | mg m-3 | xyz | phaeocystis concentration |
| CDET | OradBio | ugC l-1 | xyz | carbonnitrogen detritus concentration |
| PIC | OradBio | ugC l-1 | xyz | particulate inorganic carbon |
| CDC | OradBio | uM | xyz | Colored dissolved organic carbon |
| AVGQ | OradBio | umol m-2 s-1 | xyz | average quantum irradiance |
| PS | OradBio | Pa | xy | surface pressure |
| UU | OradBio | m s-1 | xy | surface wind speed |
| OZ | OradBio | Dobson units | xy | ozone thickness |
| WV | OradBio | cm | xy | water vapor |
| RH | OradBio | percent | xy | relative humidity |
| CCOVM | OradBio | percent | xy | cloud cover |
| CLDTCM | OradBio | dimensionless | xy | cloud optical thickness |
| RLWPM | OradBio | dimensionless | xy | cloud liquid water path |
| CDREM | OradBio | dimensionless | xy | cloud droplet effective radius |
| PLE | PChem | Pa | xyz | air pressure |
| Q | PChem | kg kg-1 | xyz | specific humidity |
| TROPP | PChem | Pa | xy | tropopause pressure |
| O3AINC | PChem | kg kg-1 | xyz | ozone analysis increment |
| U | Physics | m s-1 | xyz | eastward wind |
| V | Physics | m s-1 | xyz | northward wind |
| W | Physics | m s-1 | xyz | northward wind |
| DZ | Physics | m | xy | surface layer height |
| PLK | Physics | Pa\$^\kappa\$ | xyz | mid-layer p\$^\kappa\$ |
| PKE | Physics | Pa\$^\kappa\$ | xyz | edge p\$^\kappa\$ |
| TH | Physics | K | xyz | potential temperature |
| T | Physics | K | xyz | air temperature |
| S | Physics | m+2 s-2 | xyz | dry static energy |
| ZLE | Physics | m | xyz | geopotential height |
| PLE | Physics | Pa | xyz | air pressure |
| DTDTDYN | Physics | K s-1 | xyz | tendency of air temperature due to dynamics |
| DQVDTDYN | Physics | kgkgs | xyz | tendency of specific humidity due to dynamics |
| QV_DYN_IN | Physics | kg kg-1 | xyz | spec humidity at begin of time step |
| T_DYN_IN | Physics | K | xyz | temperature at begin of time step |
| U_DYN_IN | Physics | m s-1 | xyz | u wind at begin of time step |
| V_DYN_IN | Physics | m s-1 | xyz | v wind at begin of time step |
| PLE_DYN_IN | Physics | Pa | xyz | edge pressure at begin of time step |
| AREA | Physics | m+2 | xy | Grid-Cell Area |
| PLEINST | Radiation | Pa | xyz | air pressure |
| Rn_regionMask | Rn | 1 | xy | source species |
| Rn_EMISSIONiname | Rn | 1 | xy | source species |
| RUNOFF | Route | kg m-2 s-1 | tile | runoff flux |
| SU_regionMask | SU | 1 | xy | source species |
| pSO2_OCS | SU | 1 | xyz | source species |
| SU_NEI_SRC1 | SU | 1 | xy | source species |
| SU_NEI_SRC2 | SU | 1 | xy | source species |
| UNKNOWN | SU | 1 | xyz | source species |
| UNKNOWN | SU | 1 | xyz | source species |
| UNKNOWN | SU | 1 | xyz | source species |
| SU_BIOMASSiname | SU | 1 | xy | source species |
| SU_ANTHROL1iname | SU | 1 | xy | source species |
| SU_ANTHROL2iname | SU | 1 | xy | source species |
| SU_SHIPSO2iname | SU | 1 | xy | source species |
| SU_SHIPSO4iname | SU | 1 | xy | source species |
| SU_DMSOiname | SU | 1 | xy | source species |
| SU_AIRCRAFTiname | SU | 1 | xyz | source species |
| UNKNOWN | SU | 1 | xy | su aviation lto |
| UNKNOWN | SU | 1 | xy | su aviation cds |
| UNKNOWN | SU | 1 | xy | su aviation crs |
| UU | Saltwater | m s-1 | tile | surface wind speed |
| PS | Saltwater | Pa | tile | surface pressure |
| DISCHARGE | Saltwater | kg m-2 s-1 | tile | river discharge at ocean points |
| CO2SC | Saltwater | 1e-6 | tile | CO2 Surface Concentration Bin 001 |
| DUDP | Saltwater | kg m-2 s-1 | tile | Dust Dry Deposition |
| DUWT | Saltwater | kg m-2 s-1 | tile | Dust Wet Deposition |
| DUSD | Saltwater | kg m-2 s-1 | tile | Dust Sedimentation |
| BCDP | Saltwater | kg m-2 s-1 | tile | Black Carbon Dry Deposition |
| BCWT | Saltwater | kg m-2 s-1 | tile | Black Carbon Wet Deposition |
| OCDP | Saltwater | kg m-2 s-1 | tile | Organic Carbon Dry Deposition |
| OCWT | Saltwater | kg m-2 s-1 | tile | Organic Carbon Wet Deposition |
| FSWBAND | Saltwater | W m-2 | tile | net surface downward shortwave flux per band in air |
| FSWBANDNA | Saltwater | W m-2 | tile | net surface downward shortwave flux per band in air assuming no aerosol |
| T | Satsim | K | xyz | air temperature |
| QV | Satsim | 1 | xyz | specific humidity |
| FCLD | Satsim | 1 | xyz | cloud area fraction |
| RL | Satsim | m | xyz | liquid cloud particle effective radius |
| RI | Satsim | m | xyz | ice phase cloud particle effective radius |
| RS | Satsim | m | xyz | snow particle effective radius |
| RR | Satsim | m | xyz | rain cloud particle effective radius |
| PLE | Satsim | Pa | xyz | Edge pressures |
| ZLE | Satsim | m | xyz | Edge heights |
| QLLS | Satsim | 1 | xyz | mass fraction of large scale cloud liquid water |
| QLCN | Satsim | 1 | xyz | mass fraction of convective cloud liquid water |
| QILS | Satsim | 1 | xyz | mass fraction of large scale cloud ice water |
| QICN | Satsim | 1 | xyz | mass fraction of convective cloud ice water |
| QRTOT | Satsim | kg kg-1 | xyz | mass fraction of falling rain |
| QSTOT | Satsim | kg kg-1 | xyz | mass fraction of falling snow |
| TS | Satsim | K | xy | skin temperature |
| MCOSZ | Satsim | 1 | xy | mean cosine of the solar zenith angle |
| FRLAND | Satsim | 1 | xy | fraction of land |
| FROCEAN | Satsim | 1 | xy | fraction of ocean |
| SATORB | Satsim | days | xy | Satellite orbits |
| ALW | SimpleSeaice | W m-2 | tile | linearization of surface upwelling longwave flux |
| BLW | SimpleSeaice | W m-2 K-1 | tile | linearization of surface upwelling longwave flux |
| LWDNSRF | SimpleSeaice | W m-2 | tile | surface downwelling longwave flux |
| DRPAR | SimpleSeaice | W m-2 | tile | surface downwelling par beam flux |
| DFPAR | SimpleSeaice | W m-2 | tile | surface downwelling par diffuse flux |
| DRNIR | SimpleSeaice | W m-2 | tile | surface downwelling nir beam flux |
| DFNIR | SimpleSeaice | W m-2 | tile | surface downwelling nir diffuse flux |
| DRUVR | SimpleSeaice | W m-2 | tile | surface downwelling uvr beam flux |
| DFUVR | SimpleSeaice | W m-2 | tile | surface downwelling uvr diffuse flux |
| EVAP | SimpleSeaice | kg m-2 s-1 | tile | evaporation |
| SH | SimpleSeaice | W m-2 | tile | upward sensible heat flux |
| TAUX | SimpleSeaice | N m-2 | tile | eastward surface stress |
| TAUY | SimpleSeaice | N m-2 | tile | northward surface stress |
| DEVAP | SimpleSeaice | kg m-2 s-1 | tile | derivative of evaporation |
| DSH | SimpleSeaice | W m-2 | tile | derivative of upward sensible heat flux |
| SNO | SimpleSeaice | kg m-2 s-1 | tile | snowfall |
| TA | SimpleSeaice | K | tile | surface air temperature |
| QA | SimpleSeaice | kg kg-1 | tile | surface air specific humidity |
| UU | SimpleSeaice | m s-1 | tile | surface wind speed |
| UWINDLMTILE | SimpleSeaice | m s-1 | tile | levellm uwind |
| VWINDLMTILE | SimpleSeaice | m s-1 | tile | levellm vwind |
| DZ | SimpleSeaice | m | tile | surface layer height |
| PS | SimpleSeaice | Pa | tile | surface pressure |
| PCU | SimpleSeaice | kg m-2 s-1 | tile | liquid water convective precipitation |
| PLS | SimpleSeaice | kg m-2 s-1 | tile | liquid water large scale precipitation |
| THATM | SimpleSeaice | K | tile | effective surface skin temperature |
| QHATM | SimpleSeaice | kg kg-1 | tile | effective surface specific humidity |
| UHATM | SimpleSeaice | m s-1 | tile | effective surface zonal velocity |
| VHATM | SimpleSeaice | m s-1 | tile | effective surface meridional velocity |
| CTATM | SimpleSeaice | kg m-2 s-1 | tile | surface exchange coefficient for heat |
| CQATM | SimpleSeaice | kg m-2 s-1 | tile | surface exchange coefficient for moisture |
| CMATM | SimpleSeaice | kg m-2 s-1 | tile | surface exchange coefficient for momentum |
| FRACICE | SimpleSeaice | 1 | tile | ice covered fraction of tile |
| UI | SimpleSeaice | m s-1 | tile | zonal velocity of surface ice |
| VI | SimpleSeaice | m s-1 | tile | meridional velocity of surface ice |
| DTSDT | SimpleSeaice | K s-1 | tile | skin temperature analysis tendency |
| UUA | SimpleSeaice | m s-1 | tile | interpolated effective surface zonal velocity |
| VVA | SimpleSeaice | m s-1 | tile | interpolated effective surface meridional velocity |
| TAUXBOT | SimpleSeaice | N m-2 | tile | eastward stress at base of ice |
| TAUYBOT | SimpleSeaice | N m-2 | tile | northward stress at base of ice |
| SS_FOUND | SimpleSeaice | psu | tile | foundation salinity for interface layer |
| TS_FOUND | SimpleSeaice | K | tile | foundation temperature for interface layer |
| TFREEZE | SimpleSeaice | K | tile | freezing temperature for interface layer |
| PLE | Solar | Pa | xyz | air pressure |
| TS | Solar | K | xy | surface skin temperature |
| CH4 | Solar | pppv | xyz | methane concentration |
| N2O | Solar | pppv | xyz | nitrous oxide concentration |
| T | Solar | K | xyz | air temperature |
| QV | Solar | kg kg-1 | xyz | specific humidity |
| QL | Solar | kg kg-1 | xyz | mass fraction of cloud liquid water in air |
| QI | Solar | kg kg-1 | xyz | mass fraction of cloud ice in air |
| QR | Solar | kg kg-1 | xyz | mass fraction of rain water in air |
| QS | Solar | kg kg-1 | xyz | mass fraction of snow in air |
| RL | Solar | m | xyz | effective radius of cloud liquid water particles |
| RI | Solar | m | xyz | effective radius of cloud ice particles |
| RR | Solar | m | xyz | effective radius of rain particles |
| RS | Solar | m | xyz | effective radius of snow particles |
| OX | Solar | mol mol-1 | xyz | odd-oxygen volume mixing ratio |
| FCLD | Solar | 1 | xyz | cloud area fraction |
| AERO | Solar | kg kg-1 | xyz | aerosols |
| ALBVR | Solar | 1 | xy | surface albedo for visible beam |
| ALBVF | Solar | 1 | xy | surface albedo for visible diffuse |
| ALBNR | Solar | 1 | xy | surface albedo for near infrared beam |
| ALBNF | Solar | 1 | xy | surface albedo for near infrared diffuse |
| PREF | Solar | Pa | z | reference air pressure |
| SO4SAREAvolc | StratChem | m2 m-3 | xyz | SO4 aerosol surface area (Volcanic) |
| SO4SAREA | StratChem | m2 m-3 | xyz | SO4 aerosol surface area (non-Volcanic) |
| DELP | StratChem | Pa | xyz | pressure thickness |
| PLE | StratChem | Pa | xyz | air pressure |
| LWI | StratChem | 1 | xy | Land-water-ice flags |
| Q | StratChem | kg kg-1 | xyz | specific humidity |
| QCTOT | StratChem | kg kg-1 | xyz | mass fraction of total cloud water |
| T | StratChem | K | xyz | air temperature |
| AIRDENS | StratChem | kg m-3 | xyz | air density |
| AIRDENS_DRYP | StratChem | kg m-3 | xyz | dry air density |
| TROPP | StratChem | Pa | xy | tropopause pressure based on blended estimate |
| AREA | StratChem | m^2 | xy | agrid cell area |
| LFR | StratChem | km-2 s-1 | xy | lightning flash rate |
| CN_PRCP | StratChem | kg m-2 s-1 | xy | convective precipitation |
| NCN_PRCP | StratChem | kg m-2 s-1 | xy | nonconvective precipitation |
| ZPBL | StratChem | m | xy | PBL height |
| FCLD | StratChem | 1 | xyz | Cloud fraction for radiation |
| ZLE | StratChem | m | xyz | geopotential height |
| FRLAKE | StratChem | 1 | xy | fraction of lake |
| FROCEAN | StratChem | 1 | xy | fraction of ocean |
| FRACI | StratChem | 1 | xy | ice covered fraction of tile |
| CNV_QC | StratChem | kg kg-1 | xyz | grid mean convective condensate |
| CNV_MFC | StratChem | kg m-2 s-1 | xyz | cumulative mass flux |
| CNV_MFD | StratChem | kg m-2 s-1 | xyz | detraining mass flux |
| PFL_LSAN | StratChem | kg m-2 s-1 | xyz | 3D flux of liquid nonconvective precipitation |
| PFI_LSAN | StratChem | kg m-2 s-1 | xyz | 3D flux of ice nonconvective precipitation |
| TPREC | StratChem | kg m-2 s-1 | xy | total precipitation |
| DQDT | StratChem | s-1 | xyz | specific humidity tendency due to moist |
| F11FLUX | StratChem | kg m-2 s-1 | xy | flux of cfc11 |
| F12FLUX | StratChem | kg m-2 s-1 | xy | flux of cfc11 |
| F113FLUX | StratChem | kg m-2 s-1 | xy | flux of cfc11 |
| MCFFLUX | StratChem | kg m-2 s-1 | xy | flux of ch3ccl3 |
| CCL4FLUX | StratChem | kg m-2 s-1 | xy | flux of ccl4 |
| HCFC22FLUX | StratChem | kg m-2 s-1 | xy | flux of hcfc22 |
| CHBR3FLUX | StratChem | kg m-2 s-1 | xy | flux of chbr3 |
| CH2BR2FLUX | StratChem | kg m-2 s-1 | xy | flux of ch2br2 |
| OH3DClim | StratChem | molec cm-3 | xyz | hydroxyl radical |
| DUDT | Superdyn | m s-2 | xyz | eastward wind tendency |
| DVDT | Superdyn | m s-2 | xyz | northward wind tendency |
| DWDT | Superdyn | m s-2 | xyz | vertical velocity tendency |
| DTDT | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PS | Surface | Pa | xy | surface pressure |
| TA | Surface | K | xy | surface air temperature |
| QA | Surface | kg kg-1 | xy | surface air specific humidity |
| SPEED | Surface | m s-1 | xy | surface wind speed |
| UA | Surface | m s-1 | xy | eastward wind bottom level |
| VA | Surface | m s-1 | xy | northward wind bottom level |
| DZ | Surface | m | xy | surface layer height |
| PHIS | Surface | m+2 s-2 | xy | surface geopotential height |
| SH | Surface | W m-2 | xy | sensible heat flux |
| TAUX | Surface | N m-2 | xy | eastward surface stress on air |
| TAUY | Surface | N m-2 | xy | northward surface stress on air |
| EVAP | Surface | kg m-2 s-1 | xy | evaporation |
| DEWL | Surface | kg m-2 s-1 | xy | dewfall |
| FRSL | Surface | kg m-2 s-1 | xy | frostfall |
| DSH | Surface | m s-1 | xy | derivative of sensible heat wrt dry static energy |
| DFU | Surface | N s m-3 | xy | derivative of eastward surface stress wrt Us |
| DFV | Surface | N s m-3 | xy | derivative of northward surface stress wrt Us |
| DEVAP | Surface | kg m-2 s-1 | xy | derivative of evaporation wrt QS |
| DDEWL | Surface | kg m-2 s-1 | xy | derivative of dewfall wrt QS |
| DFRSL | Surface | kg m-2 s-1 | xy | derivative of frostfall wrt QS |
| PCU | Surface | kg m-2 s-1 | xy | liquid water convective precipitation |
| PLS | Surface | kg m-2 s-1 | xy | liquid water large scale precipitation |
| SNO | Surface | kg m-2 s-1 | xy | snowfall |
| ICE | Surface | kg m-2 s-1 | xy | icefall |
| FRZR | Surface | kg m-2 s-1 | xy | freezing rain fall |
| DRPARN | Surface | 1 | xy | normalized surface downwelling par beam flux |
| DFPARN | Surface | 1 | xy | normalized surface downwelling par diffuse flux |
| DRNIRN | Surface | 1 | xy | normalized surface downwelling nir beam flux |
| DFNIRN | Surface | 1 | xy | normalized surface downwelling nir diffuse flux |
| DRUVRN | Surface | 1 | xy | normalized surface downwelling uvr beam flux |
| DFUVRN | Surface | 1 | xy | normalized surface downwelling uvr diffuse flux |
| LWDNSRF | Surface | W m-2 | xy | surface downwelling longwave flux |
| ALW | Surface | W m-2 | xy | linearization of surface upwelling longwave flux |
| BLW | Surface | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| CO2SC | Surface | 1e-6 | xy | CO2 Surface Concentration Bin 001 |
| FSWBAND | Surface | W m-2 | xy | net surface downward shortwave flux per band in air |
| FSWBANDNA | Surface | W m-2 | xy | net surface downward shortwave flux per band in air assuming no aerosol |
| AERO_DP | Surface | kg m-2 s-1 | xy | aerosol depositions |
| DTSDT | Surface | K s-1 | xy | skin temperature analysis tendency |
| CLDTT | TR | 1 | xy | total cloud area fraction |
| TROPP | TR | Pa | xy | tropopause pressure based on blended estimate |
| PLE | TR | Pa | xyz | air pressure |
| ZLE | TR | m | xyz | geopotential height |
| T | TR | K | xyz | air temperature |
| DELP | TR | Pa | xyz | pressure thickness |
| AIRDENS | TR | kg m-3 | xyz | air density |
| AIRDENS_DRYP | TR | kg dry m-3 tot | xyz | partial dry air density |
| AREA | TR | m+2 | xy | agrid cell area |
| Q | TR | kg kg-1 | xyz | specific humidity |
| LWI | TR | 1 | xy | land-ocean-ice mask |
| T2M | TR | K | xy | 2-meter air temperature |
| Z0H | TR | m | xy | surface roughness for heat |
| SWNDSRF | TR | W m-2 | xy | surface net downward shortwave flux |
| USTAR | TR | m s-1 | xy | surface velocity scale |
| FRLAKE | TR | 1 | xy | fraction of lake |
| FROCEAN | TR | 1 | xy | fraction of ocean |
| FRACI | TR | 1 | xy | ice covered fraction of tile |
| TSOIL1 | TR | K | xy | soil temperatures layer 1 |
| DQDT | TR | s-1 | xyz | specific humidity tendency due to moist |
| PFL_CN | TR | kg m-2 s-1 | xyz | 3D flux of liquid convective precipitation |
| PFL_LSAN | TR | kg m-2 s-1 | xyz | 3D flux of liquid nonconvective precipitation |
| PFI_LSAN | TR | kg m-2 s-1 | xyz | 3D flux of ice nonconvective precipitation |
| ASNOW | TR | 1 | xy | fractional area of land snowcover |
| FRLANDICE | TR | 1 | xy | fraction of land ice |
| CN_PRCP | TR | kg m-2 s-1 | xy | Surface Conv. rain flux needed by land |
| NCN_PRCP | TR | kg m-2 s-1 | xy | Non-convective precipitation |
| CNV_MFD | TR | kg m-2 s-1 | xyz | detraining mass flux |
| CNV_MFC | TR | kg m-2 s-1 | xyz | cumulative mass flux |
| QLCN | TR | kg kg-1 | xyz | mass fraction of convective cloud liquid water |
| QICN | TR | kg kg-1 | xyz | mass fraction of convective cloud ice water |
| RH2 | TR | 1 | xyz | Rel Hum after moist |
| ZPBL | TR | m | xy | Planetary boundary layer height |
| SH | TR | W m-2 | xy | sensible heat flux from turbulence |
| OX | TR | mol mol-1 | xyz | Ozone |
| QQK007 | TR | mole m-3 s-1 | xyz | reaction rate H2O + O1D |
| QQK027 | TR | mole m-3 s-1 | xyz | reaction rate O3 + OH |
| QQK028 | TR | mole m-3 s-1 | xyz | reaction rate HO2 + O3 |
| DD_OX | TR | kg m-2 s-1 | xy | dry deposition of OX |
| QQK005 | TR | mole m-3 s-1 | xyz | reaction rate O1D + O3 |
| QQK235 | TR | mole m-3 s-1 | xyz | reaction rate O3 + PRPE |
| QQK170 | TR | mole m-3 s-1 | xyz | reaction rate ISOP + O3 |
| QQK216 | TR | mole m-3 s-1 | xyz | reaction rate MVK + O3 |
| QQK179 | TR | mole m-3 s-1 | xyz | reaction rate MACR + O3 |
| QQK150 | TR | mole m-3 s-1 | xyz | reaction rate IALD + O3 |
| UNKNOWN | TR | mole m-3 s-1 | xy | UNKNOWN |
| UNKNOWN | TR | kg m-2 s-1 | xyz | UNKNOWN |
| TR_VEG_FRAC | TR | kg m-2 s-1 | xyz | vegetation fraction |
| TR_LAI_FRAC | TR | kg m-2 s-1 | xyz | leaf area index |
| str_array(n) | TR | kg m-2 s-1 | xy | TR Region Mask |
| PLE | Turbulence | Pa | xyz | air pressure |
| T | Turbulence | K | xyz | air temperature |
| TH | Turbulence | K | xyz | potential temperature |
| QV | Turbulence | kg kg-1 | xyz | specific humidity |
| QLLS | Turbulence | kg kg-1 | xyz | liquid condensate mixing ratio |
| QILS | Turbulence | kg kg-1 | xyz | frozen condensate mixing ratio |
| CLLS | Turbulence | 1 | xyz | cloud fraction |
| QLCN | Turbulence | kg kg-1 | xyz | liquid condensate mixing ratio |
| QICN | Turbulence | kg kg-1 | xyz | frozen condensate mixing ratio |
| CLCN | Turbulence | 1 | xyz | cloud fraction |
| U | Turbulence | m s-1 | xyz | eastward wind |
| V | Turbulence | m s-1 | xyz | northward wind |
| CT | Turbulence | kg m-2 s-1 | xy | surface heat exchange coefficient |
| CQ | Turbulence | kg m-2 s-1 | xy | surface moisture exchange coefficient |
| CM | Turbulence | kg m-2 s-1 | xy | surface momentum exchange coefficient |
| BSTAR | Turbulence | m s-2 | xy | surface bouyancy scale |
| USTAR | Turbulence | m s-1 | xy | surface velocity scale |
| FRLAND | Turbulence | 1 | xy | land fraction |
| RADLW | Turbulence | K s-1 | xyz | air temperature tendency due to longwave |
| RADLWC | Turbulence | K s-1 | xyz | clearsky air temperature tendency lw |
| PREF | Turbulence | Pa | z | reference air pressure |
| VARFLT | Turbulence | m+2 | xy | variance of filtered topography |
| TR | Turbulence | X | xyz | diffused quantities |
| TRG | Turbulence | X | xy | surface values of diffused quantity |
| DTG | Turbulence | X | xy | change of surface values of diffused quantity |
| OMEGA | Turbulence | Pa s-1 | xyz | vertical pressure velocity |
| EVAP | Turbulence | kg m-2 s-1 | xy | surface evaporation |
| SH | Turbulence | W m-2 | xy | surface sensible heat flux |
| AREA | ctmEnv | m+2 | xy | agrid cell area |
| PS0 | ctmEnv | hPa | xy | pressure at surface before advection |
| PS1 | ctmEnv | hPa | xy | pressure at surface after advection |
| UC | ctmEnv | m s-1 | xyz | eastward wind on C-Grid |
| VC | ctmEnv | m s-1 | xyz | northward wind on C-Grid |
| PHIS | mkiau | m2 sec-2 | xy | surface geopotential height |
| AK | mkiau | Pa | z | hybrid sigma pressure a |
| BK | mkiau | Pa | z | hybrid sigma pressure b |
| PS | mkiau | Pa | xy | surface air pressure |
| DELP | mkiau | Pa | xyz | air pressure thickness |
| TV | mkiau | K | xyz | virtual air temperature |
| U | mkiau | m s-1 | xyz | eastward wind |
| V | mkiau | m s-1 | xyz | northward wind |
| O3PPMV | mkiau | ppmv | xyz | ozone volume mixing ratio |
| TS | mkiau | K | xy | skin temperature |
| QV | mkiau | kgkg | xyz | water vapor specific humdity |
| TROPP_BLENDED | mkiau | Pa | xy | tropopause pressure based on blended estimate |

List of GEOS-5 \[IM\] State variables

\_\_FORCETOC\_\_

### Export States (5277)

| Name | Component | Units | Dim | Long name |
|----|----|----|----|----|
| OH | AChem | mol mol-1 | xyz | OH with imposed diurnal cycle |
| NO3 | AChem | mol mol-1 | xyz | NO3 with imposed diurnal cycle |
| EMIS_S_DMS | AChem | kg m-2 s-1 | xy | DMS emissions in kg-S m-2 s-1 |
| EMIS_S_SO2 | AChem | kg m-2 s-1 | xy | SO2 emissions in kg-S m-2 s-1 |
| EMIS_DMS | AChem | kg m-2 s-1 | xy | DMS emissions |
| EMIS_SO2 | AChem | kg m-2 s-1 | xy | SO2 emissions from biomass burning and anthropogenic sources |
| EMIS_SO2_EXV | AChem | kg m-2 s-1 | xy | SO2 emissions from explosive volcanoes |
| EMIS_SO2_NXV | AChem | kg m-2 s-1 | xy | SO2 emissions from non-explosive volcanoes |
| EMIS_SO2_VOLC | AChem | kg m-2 s-1 | xy | SO2 emissions from explosive and non-explosive volcanoes |
| SFC_CONC_DMS | AChem | m-3 | xy | Near-surface concentration of DMS in molecules-DMS m-3 |
| SFC_CONC_MSA | AChem | m-3 | xy | Near-surface concentration of MSA in molecules-MSA m-3 |
| SFC_CONC_SO2 | AChem | m-3 | xy | Near-surface concentration of SO2 in molecules-SO2 m-3 |
| SFC_CONC_H2SO4 | AChem | m-3 | xy | Near-surface concentration of H2SO4 in molecules-H2SO4 m-3 |
| SFC_CONC_NH3 | AChem | m-3 | xy | Near-surface concentration of NH3 in molecules-NH3 m-3 |
| SFC_CONC_SOAG | AChem | m-3 | xy | Near-surface concentration of SOA(gas) in molecules-SOA m-3 |
| CONC_DMS | AChem | m-3 | xyz | Concentration of DMS in molecules-DMS m-3 |
| CONC_MSA | AChem | m-3 | xyz | Concentration of MSA in molecules-MSA m-3 |
| CONC_SO2 | AChem | m-3 | xyz | Concentration of SO2 in molecules-SO2 m-3 |
| CONC_H2SO4 | AChem | m-3 | xyz | Concentration of H2SO4 in molecules-H2SO4 m-3 |
| CONC_NH3 | AChem | m-3 | xyz | Concentration of NH3 in molecules-NH3 m-3 |
| CONC_SOAG | AChem | m-3 | xyz | Concentration of SOA(gas) in molecules-SOA m-3 |
| CMD_S_DMS | AChem | kg m-2 | xy | Column mass density of DMS in kg-S m-2 |
| CMD_S_MSA | AChem | kg m-2 | xy | Column mass density of MSA in kg-S m-2 |
| CMD_S_SO2 | AChem | kg m-2 | xy | Column mass density of SO2 in kg-S m-2 |
| CMD_S_H2SO4 | AChem | kg m-2 | xy | Column mass density of H2SO4 in kg-S m-2 |
| CMD_S_GAS | AChem | kg m-2 | xy | Column mass density of sulfur in gas phase in kg-S m-2 |
| CMD_N_NH3 | AChem | kg m-2 | xy | Column mass density of NH3 in kg-N m-2 |
| CMD_N_GAS | AChem | kg m-2 | xy | Column mass density of nitrogen in kg-N m-2 |
| CMD_DMS | AChem | kg m-2 | xy | Column mass density of DMS |
| CMD_MSA | AChem | kg m-2 | xy | Column mass density of MSA |
| CMD_SO2 | AChem | kg m-2 | xy | Column mass density of SO2 |
| CMD_H2SO4 | AChem | kg m-2 | xy | Column mass density of H2SO4 |
| CMD_NH3 | AChem | kg m-2 | xy | Column mass density of NH3 |
| CMD_SOAG | AChem | kg m-2 | xy | Column mass density of SOA(gas) |
| DRY_DEP_SO2 | AChem | kg m-2 s-1 | xy | Dry deposition flux of sulfur dioxide (SO2) |
| DRY_DEP_H2SO4 | AChem | kg m-2 s-1 | xy | Dry deposition flux of sulfuric acid (H2SO4 gas) |
| DRY_DEP_DMS | AChem | kg m-2 s-1 | xy | Dry deposition flux of DMS |
| DRY_DEP_MSA | AChem | kg m-2 s-1 | xy | Dry deposition flux of MSA |
| DRY_DEP_NH3 | AChem | kg m-2 s-1 | xy | Dry deposition flux of NH3 |
| DRY_DEP_SOAG | AChem | kg m-2 s-1 | xy | Dry deposition flux of SOA(gas) |
| DDT_DMS_gas | AChem | mol mol-1 s-1 | xyz | Dimethyl sulfide (DMS) tendency due to gas phase chemistry |
| DDT_MSA_gas | AChem | mol mol-1 s-1 | xyz | Methanesulfonic acid (MSA) tendency due to gas phase chemistry |
| DDT_SO2_gas | AChem | mol mol-1 s-1 | xyz | Sulfur dioxide (SO2) tendency due to gas phase chemistry |
| DDT_H2SO4_gas | AChem | mol mol-1 s-1 | xyz | Sulfuric acid (H2SO4 gas) tendency due to gas phase chemistry |
| DDT_NH3_gas | AChem | mol mol-1 s-1 | xyz | Ammonia (NH3) tendency due to gas phase chemistry |
| DDT_SOAG_gas | AChem | mol mol-1 s-1 | xyz | Secondary Organic Aerosols (SOA gas) tendency due to gas phase chemistry |
| \_DMS_gas | AChem | mol mol-1 s-1 | xyz | Dimethyl sulfide (DMS) before gas phase chemistry |
| \_MSA_gas | AChem | mol mol-1 s-1 | xyz | Methanesulfonic acid (MSA) befoe gas phase chemistry |
| \_SO2_gas | AChem | mol mol-1 s-1 | xyz | Sulfur dioxide (SO2) before gas phase chemistry |
| \_H2SO4_gas | AChem | mol mol-1 s-1 | xyz | Sulfuric acid (H2SO4 gas) before gas phase chemistry |
| \_NH3_gas | AChem | mol mol-1 s-1 | xyz | Ammonia (NH3) before gas phase chemistry |
| \_SOAG_gas | AChem | mol mol-1 s-1 | xyz | Secondary Organic Aerosols (SOA gas) before gas phase chemistry |
| CPL_DMS_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of dimethyl sulfide (DMS) due to gas phase chemistry |
| CPL_MSA_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of methanesulfonic acid (MSA) due to gas phase chemistry |
| CPL_SO2_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of sulfur dioxide (SO2) due to gas phase chemistry |
| CPL_H2SO4_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of sulfuric acid (H2SO4 gas) due to gas phase chemistry |
| CPL_NH3_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of ammonia (NH3) due to gas phase chemistry |
| CPL_SOAG_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of Secondary Organic Aerosols (SOA gas) due to gas phase chemistry |
| CPL_S_DMS_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of dimethyl sulfide (DMS) due to gas phase chemistry |
| CPL_S_MSA_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of methanesulfonic acid (MSA) due to gas phase chemistry |
| CPL_S_SO2_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of sulfur dioxide (SO2) due to gas phase chemistry |
| CPL_S_H2SO4_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of sulfuric acid (H2SO4 gas) due to gas phase chemistry |
| CPL_S_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of total sulfur due to gas phase chemistry |
| CPL_N_NH3_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of ammonia (NH3) due to gas phase chemistry |
| CPL_N_gas | AChem | kg m-2 s-1 | xy | Column integrated tendency of total nitrogen due to gas phase chemistry |
| DDT_DMS_aq | AChem | mol mol-1 s-1 | xyz | Dimethyl sulfide (DMS gas) tendency due to aqueous phase chemistry |
| DDT_MSA_aq | AChem | mol mol-1 s-1 | xyz | Methanesulfonic acid (MSA gas) tendency due to aqueous phase chemistry |
| DDT_SO2_aq | AChem | mol mol-1 s-1 | xyz | Sulfur dioxide (SO2 gas) tendency due to aqueous phase chemistry |
| DDT_H2SO4_aq | AChem | mol mol-1 s-1 | xyz | Sulfuric acid (H2SO4 gas) tendency due to aqueous phase chemistry |
| DDT_NH3_aq | AChem | mol mol-1 s-1 | xyz | Ammonia (NH3 gas) tendency due to aqueous phase chemistry |
| DDT_SOAG_aq | AChem | mol mol-1 s-1 | xyz | Secondary Organic Aerosols (SOA gas) tendency due to aqueous phase chemistry |
| \_DMS_aq | AChem | mol mol-1 s-1 | xyz | Dimethyl sulfide (DMS gas) before aqueous phase chemistry |
| \_MSA_aq | AChem | mol mol-1 s-1 | xyz | Methanesulfonic acid (MSA gas) before aqueous phase chemistry |
| \_SO2_aq | AChem | mol mol-1 s-1 | xyz | Sulfur dioxide (SO2 gas) before aqueous phase chemistry |
| \_H2SO4_aq | AChem | mol mol-1 s-1 | xyz | Sulfuric acid (H2SO4 gas) before aqueous phase chemistry |
| \_NH3_aq | AChem | mol mol-1 s-1 | xyz | Ammonia (NH3 gas) tendency before aqueous phase chemistry |
| \_SOAG_aq | AChem | mol mol-1 s-1 | xyz | Secondary Organic Aerosols (SOA gas) before aqueous phase chemistry |
| pSO4_aq | AChem | kg kg-1 s-1 | xyz | production rate of sulfate in aqueous phase |
| pNH4_aq | AChem | kg kg-1 s-1 | xyz | production rate of ammonium in aqueous phase |
| pSO4_aq_SO2 | AChem | kg kg-1 s-1 | xyz | production rate of sulfate from sulfur dioxide (SO2) in aqueous phase |
| pSO4_aq_H2SO4 | AChem | kg kg-1 s-1 | xyz | production rate of sulfate from irreversible uptake of sulfuric acid vapor (H2SO4) in aqueous phase |
| pNH4_aq_NH3 | AChem | kg kg-1 s-1 | xyz | production rate of ammonium from dissociation of ammonia (NH3) in aqueous phase |
| pSOA_ANTHRO_VOC | AChem | kg m-3 s-1 | xyz | Production of SOA from Anthropogenic + Biofuel Burning VOC |
| pSOA_ANTHRO_VOC_MMRday | AChem | kg m-3 d-1 | xyz | Production of SOA from Anthropogenic + Biofuel Burning VOC |
| pSOA_BIOB_VOC | AChem | kg m-3 s-1 | xyz | Production of SOA from Biomass Burning VOC |
| pSOA_BIOB_VOC_MMRday | AChem | kg m-3 d-1 | xyz | Production of SOA from Biomass Burning VOC |
| pSO2_OCS | AChem | kg kg-1 s-1 | xyz | Production of SO2 from OCS |
| pSO2_OCS_OH | AChem | kg kg-1 s-1 | xyz | Production of SO2 from OCS+OH |
| pSO2_OCS_O3p | AChem | kg kg-1 s-1 | xyz | Production of SO2 from OCS+O3p |
| pSO2_OCS_jOCS | AChem | kg kg-1 s-1 | xyz | Production of SO2 from OCS photolysis |
| lOCS | AChem | cm-3 s-1 | xyz | Loss rate of OCS (molec cm-3 s-1) |
| lOCS_OH | AChem | cm-3 s-1 | xyz | Loss rate of OCS from OCS+OH(molec cm-3 s-1) |
| lOCS_O3p | AChem | cm-3 s-1 | xyz | Loss rate of OCS from OCS+O3p(molec cm-3 s-1) |
| lOCS_jOCS | AChem | cm-3 s-1 | xyz | Loss rate of OCS from photolysis (molec cm-3 s-1) |
| pScl_OCS | AChem | kg m-2 | xy | Production of SO2 from OCS (column integrated) |
| KE | ARIESg3 | J m-2 | xy | vertically integrated kinetic energy |
| TAVE | ARIESg3 | K | xy | vertically averaged dry temperature |
| UAVE | ARIESg3 | m s-1 | xy | vertically averaged zonal wind |
| KEPHY | ARIESg3 | W m-2 | xy | vertically integrated kinetic energy tendency due to physics |
| PEPHY | ARIESg3 | W m-2 | xy | total potential energy tendency due to physics |
| TEPHY | ARIESg3 | W m-2 | xy | mountain work tendency due to physics |
| KEANA | ARIESg3 | W m-2 | xy | total kinetic energy tendency due to analysis |
| PEANA | ARIESg3 | W m-2 | xy | total potential energy tendency due to analysis |
| TEANA | ARIESg3 | W m-2 | xy | mountain work tendency due to analysis |
| KEHOT | ARIESg3 | W m-2 | xy | vertically integrated kinetic energy tendency due to HOT |
| KEDP | ARIESg3 | W m-2 | xy | vertically integrated kinetic energy tendency due to pressure change |
| KEADV | ARIESg3 | W m-2 | xy | vertically integrated kinetic energy tendency due to dynamics advection |
| KEPG | ARIESg3 | W m-2 | xy | vertically integrated kinetic energy tendency due to pressure gradient |
| KEDYN | ARIESg3 | W m-2 | xy | vertically integrated kinetic energy tendency due to dynamics |
| PEDYN | ARIESg3 | W m-2 | xy | vertically integrated potential energy tendency due to dynamics |
| TEDYN | ARIESg3 | W m-2 | xy | mountain work tendency due to dynamics |
| KECDCOR | ARIESg3 | W m-2 | xy | vertically integrated kinetic energy tendency due to cdcore |
| PECDCOR | ARIESg3 | W m-2 | xy | vertically integrated potential energy tendency due to cdcore |
| TECDCOR | ARIESg3 | W m-2 | xy | mountain work tendency due to cdcore |
| QFIXER | ARIESg3 | W m-2 | xy | vertically integrated potential energy tendency due to CONSV |
| KEREMAP | ARIESg3 | W m-2 | xy | vertically integrated kinetic energy tendency due to remap |
| PEREMAP | ARIESg3 | W m-2 | xy | vertically integrated potential energy tendency due to remap |
| TEREMAP | ARIESg3 | W m-2 | xy | mountain work tendency due to remap |
| KEGEN | ARIESg3 | W m-2 | xy | vertically integrated generation of kinetic energy |
| DKERESIN | ARIESg3 | W m-2 | xy | vertically integrated kinetic energy residual from inertial terms |
| DKERESPG | ARIESg3 | W m-2 | xy | vertically integrated kinetic energy residual from PG terms |
| DMDTANA | ARIESg3 | kg m-2 s-1 | xy | vertically integrated mass tendency due to analysis |
| DOXDTANAINT | ARIESg3 | kg m-2 s-1 | xy | vertically integrated ozone tendency due to analysis |
| DQVDTANAINT | ARIESg3 | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to analysis |
| DQLDTANAINT | ARIESg3 | kg m-2 s-1 | xy | vertically integrated liquid water tendency due to analysis |
| DQIDTANAINT | ARIESg3 | kg m-2 s-1 | xy | vertically integrated ice water tendency due to analysis |
| DMDTDYN | ARIESg3 | kg m-2 s-1 | xy | vertically integrated mass tendency due to dynamics |
| DOXDTDYNINT | ARIESg3 | kg m-2 s-1 | xy | vertically integrated ozone tendency due to dynamics |
| DTHVDTDYNINT | ARIESg3 | K kg m-2 s-1 | xy | vertically integrated THV tendency due to dynamics |
| DTHVDTREMAP | ARIESg3 | K kg m-2 s-1 | xy | vertically integrated THV tendency due to vertical remapping |
| DTHVDTCONSV | ARIESg3 | K kg m-2 s-1 | xy | vertically integrated THV tendency due to TE conservation |
| DTHVDTPHYINT | ARIESg3 | K kg m-2 s-1 | xy | vertically integrated THV tendency due to physics |
| DTHVDTANAINT | ARIESg3 | K kg m-2 s-1 | xy | vertically integrated THV tendency due to analysis |
| DQVDTDYNINT | ARIESg3 | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to dynamics |
| DQLDTDYNINT | ARIESg3 | kg m-2 s-1 | xy | vertically integrated liquid water tendency due to dynamics |
| DQIDTDYNINT | ARIESg3 | kg m-2 s-1 | xy | vertically integrated ice water tendency due to dynamics |
| CONVKE | ARIESg3 | W m-2 | xy | vertically integrated kinetic energy convergence |
| CONVTHV | ARIESg3 | W m-2 | xy | vertically integrated thetav convergence |
| CONVCPT | ARIESg3 | W m-2 | xy | vertically integrated enthalpy convergence |
| CONVPHI | ARIESg3 | W m-2 | xy | vertically integrated geopotential convergence |
| U | ARIESg3 | m s-1 | xyz | eastward wind |
| V | ARIESg3 | m s-1 | xyz | northward wind |
| T | ARIESg3 | K | xyz | air temperature |
| PL | ARIESg3 | Pa | xyz | mid level pressure |
| ZLE | ARIESg3 | m | xyz | edge heights |
| ZL | ARIESg3 | m | xyz | mid layer heights |
| S | ARIESg3 | m | xyz | mid layer dry static energy |
| PLE | ARIESg3 | Pa | xyz | edge pressure |
| TH | ARIESg3 | K | xyz | potential temperature |
| PLK | ARIESg3 | Pa\$^\kappa\$ | xyz | mid layer \$p^\kappa\$ |
| OMEGA | ARIESg3 | Pa s-1 | xyz | vertical pressure velocity |
| PTFX | ARIESg3 | K Pa m+2 s-1 | xyz | pressure weighted eastward potential temperature flux unremapped |
| PTFY | ARIESg3 | K Pa m+2 s-1 | xyz | pressure weighted northward potential temperature flux unremapped |
| MFX_UR | ARIESg3 | Pa m+2 s-1 | xyz | pressure weighted eastward wind unremapped |
| MFY_UR | ARIESg3 | Pa m+2 s-1 | xyz | pressure weighted northward wind unremapped |
| MFX | ARIESg3 | Pa m+2 s-1 | xyz | pressure weighted eastward wind |
| MFY | ARIESg3 | Pa m+2 s-1 | xyz | pressure weighted northward wind |
| MFZ | ARIESg3 | kg m-2 s-1 | xyz | vertical mass flux |
| MFX_A | ARIESg3 | Pa m+2 s-1 | xyz | zonal mass flux |
| MFY_A | ARIESg3 | Pa m+2 s-1 | xyz | meridional mass flux |
| PV | ARIESg3 | m+2 kg-1 s-1 | xyz | ertels isentropic potential vorticity |
| EPV | ARIESg3 | K m+2 kg-1 s-1 | xyz | ertels potential vorticity |
| Q | ARIESg3 | kg kg-1 | xyz | specific humidity |
| DUDTANA | ARIESg3 | m s-2 | xyz | tendency of eastward wind due to analysis |
| DVDTANA | ARIESg3 | m s-2 | xyz | tendency of northward wind due to analysis |
| DTDTANA | ARIESg3 | K s-1 | xyz | tendency of air temperature due to analysis |
| DDELPDTANA | ARIESg3 | K s-1 | xyz | tendency of pressure thickness due to analysis |
| DUDTDYN | ARIESg3 | m s-2 | xyz | tendency of eastward wind due to dynamics |
| DVDTDYN | ARIESg3 | m s-2 | xyz | tendency of northward wind due to dynamics |
| DTDTDYN | ARIESg3 | K s-1 | xyz | tendency of air temperature due to dynamics |
| DQVDTDYN | ARIESg3 | kg kg-1 s-1 | xyz | tendency of specific humidity due to dynamics |
| DQIDTDYN | ARIESg3 | kg kg-1 s-1 | xyz | tendency of ice water due to dynamics |
| DQLDTDYN | ARIESg3 | kg kg-1 s-1 | xyz | tendency of liquid water due to dynamics |
| DOXDTDYN | ARIESg3 | mol mol-1 s-1 | xyz | tendency of ozone due to dynamics |
| PREF | ARIESg3 | Pa | z | reference air pressure |
| AK | ARIESg3 | 1 | z | hybrid sigma pressure a |
| BK | ARIESg3 | 1 | z | hybrid sigma pressure b |
| PS | ARIESg3 | Pa | xy | surface pressure |
| TA | ARIESg3 | K | xy | surface air temperature |
| QA | ARIESg3 | kg kg-1 | xy | surface specific humidity |
| US | ARIESg3 | m s-1 | xy | surface eastward wind |
| VS | ARIESg3 | m s-1 | xy | surface northward wind |
| SPEED | ARIESg3 | m s-1 | xy | surface wind speed |
| DZ | ARIESg3 | m | xy | surface layer height |
| SLP | ARIESg3 | Pa | xy | sea level pressure |
| H1000 | ARIESg3 | m | xy | height at 1000 mb |
| TROPP_EPV | ARIESg3 | Pa | xy | tropopause pressure based on EPV estimate |
| TROPP_THERMAL | ARIESg3 | Pa | xy | tropopause pressure based on thermal estimate |
| TROPP_BLENDED | ARIESg3 | Pa | xy | tropopause pressure based on blended estimate |
| TROPT | ARIESg3 | K | xy | tropopause temperature using blended TROPP estimate |
| TROPQ | ARIESg3 | kg kg-1 | xy | tropopause specific humidity using blended TROPP estimate |
| DELP | ARIESg3 | Pa | xyz | pressure thickness |
| U_CGRID | ARIESg3 | m s-1 | xyz | eastward wind on C-Grid |
| V_CGRID | ARIESg3 | m s-1 | xyz | northward wind on C-Grid |
| U_DGRID | ARIESg3 | m s-1 | xyz | eastward wind on native D-Grid |
| V_DGRID | ARIESg3 | m s-1 | xyz | northward wind on native D-Grid |
| TV | ARIESg3 | K | xyz | air virtual temperature |
| THV | ARIESg3 | KPa\$^\kappa\$ | xyz | scaled virtual potential temperature |
| DDELPDTDYN | ARIESg3 | Pa s-1 | xyz | tendency of pressure thickness due to dynamics |
| UKE | ARIESg3 | J m-1 s-1 | xy | eastward flux of atmospheric kinetic energy |
| VKE | ARIESg3 | J m-1 s-1 | xy | northward flux of atmospheric kinetic energy |
| UCPT | ARIESg3 | J m-1 s-1 | xy | eastward flux of atmospheric enthalpy |
| VCPT | ARIESg3 | J m-1 s-1 | xy | northward flux of atmospheric enthalpy |
| UPHI | ARIESg3 | J m-1 s-1 | xy | eastward flux of atmospheric potential energy |
| VPHI | ARIESg3 | J m-1 s-1 | xy | northward flux of atmospheric potential energy |
| UQV | ARIESg3 | kg m-1 s-1 | xy | eastward flux of atmospheric water vapor |
| VQV | ARIESg3 | kg m-1 s-1 | xy | northward flux of atmospheric water vapor |
| UQL | ARIESg3 | kg m-1 s-1 | xy | eastward flux of atmospheric liquid water |
| VQL | ARIESg3 | kg m-1 s-1 | xy | northward flux of atmospheric liquid water |
| UQI | ARIESg3 | kg m-1 s-1 | xy | eastward flux of atmospheric ice |
| VQI | ARIESg3 | kg m-1 s-1 | xy | northward flux of atmospheric ice |
| DKE | ARIESg3 | W m-2 | xy | tendency of atmosphere kinetic energy content due to dynamics |
| DCPT | ARIESg3 | W m-2 | xy | tendency of atmosphere dry energy content due to dynamics |
| DPET | ARIESg3 | W m-2 | xy | tendency of atmosphere topographic potential energy due to dynamics |
| WRKT | ARIESg3 | W m-2 | xy | work done by atmosphere at top |
| DQV | ARIESg3 | kg m-2 s-1 | xy | tendency of atmosphere water vapor content due to dynamics |
| DQL | ARIESg3 | kg m-2 s-1 | xy | tendency of atmosphere liquid water content due to dynamics |
| DQI | ARIESg3 | kg m-2 s-1 | xy | tendency of atmosphere ice content due to dynamics |
| CNV | ARIESg3 | W m-2 | xy | generation of atmosphere kinetic energy content |
| U850 | ARIESg3 | m s-1 | xy | eastward wind at 850 hPa |
| U500 | ARIESg3 | m s-1 | xy | eastward wind at 500 hPa |
| U250 | ARIESg3 | m s-1 | xy | eastward wind at 250 hPa |
| V850 | ARIESg3 | m s-1 | xy | northward wind at 850 hPa |
| V500 | ARIESg3 | m s-1 | xy | northward wind at 500 hPa |
| V250 | ARIESg3 | m s-1 | xy | northward wind at 250 hPa |
| T850 | ARIESg3 | K | xy | air temperature at 850 hPa |
| T500 | ARIESg3 | K | xy | air temperature at 500 hPa |
| T250 | ARIESg3 | K | xy | air temperature at 250 hPa |
| Q850 | ARIESg3 | kg kg-1 | xy | specific humidity at 850 hPa |
| Q500 | ARIESg3 | kg kg-1 | xy | specific humidity at 500 hPa |
| Q250 | ARIESg3 | kg kg-1 | xy | specific humidity at 250 hPa |
| H850 | ARIESg3 | m | xy | height at 850 hPa |
| H500 | ARIESg3 | m | xy | height at 500 hPa |
| H250 | ARIESg3 | m | xy | height at 250 hPa |
| OMEGA500 | ARIESg3 | Pa s-1 | xy | omega at 500 hPa |
| U50M | ARIESg3 | m s-1 | xy | eastward wind at 50 meters |
| V50M | ARIESg3 | m s-1 | xy | northward wind at 50 meters |
| AREA | ARIESg3 | m+2 | xy | agrid cell area |
| PT | ARIESg3 | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | ARIESg3 | Pa | xyz | air pressure |
| AREA | AdvCore | m+2 | xy | agrid cell area |
| UNKNOWN | AdvCore | 1 | xyz | UNKNOWN |
| DPSDT_CONSTRAINT | Agcm | Pa s-1 | xy | surface pressure adjustment due to constraint |
| DUDT_ANA | Agcm | m s-2 | xyz | total eastward wind analysis tendency |
| DVDT_ANA | Agcm | m s-2 | xyz | total northward wind analysis tendency |
| DTDT_ANA | Agcm | K s-1 | xyz | total temperature analysis tendency |
| DPEDT_ANA | Agcm | Pa s-1 | xyz | total edge pressure analysis tendency |
| DQVDT_ANA | Agcm | kg kg-1 s-1 | xyz | total specific humidity vapor analysis tendency |
| DQLDT_ANA | Agcm | kg kg-1 s-1 | xyz | total specific humidity liquid analysis tendency |
| DQIDT_ANA | Agcm | kg kg-1 s-1 | xyz | total specific humidity ice analysis tendency |
| DO3DT_ANA | Agcm | mol mol-1 s-1 | xyz | total ozone analysis tendency |
| DTSDT_ANA | Agcm | K s-1 | xy | total skin temperature tendency |
| DTHVDTFILINT | Agcm | K kg m-2 s-1 | xy | vertically integrated thv adjustment from filling |
| PERES | Agcm | W m-2 | xy | vertically integrated cpt tendency residual |
| PEFILL | Agcm | W m-2 | xy | vertically integrated cpt adjustment from filling |
| QTFILL | Agcm | kg m-2 s-1 | xy | vertically integrated total water adjustment from filling |
| QVFILL | Agcm | kg m-2 s-1 | xy | vertically integrated qv adjustment from filling |
| QLFILL | Agcm | kg m-2 s-1 | xy | vertically integrated ql adjustment from filling |
| QIFILL | Agcm | kg m-2 s-1 | xy | vertically integrated qi adjustment from filling |
| OXFILL | Agcm | kg m-2 s-1 | xy | vertically integrated ox adjustment from filling |
| TROPP_EPV | Agcm | Pa | xy | tropopause pressure based on EPV estimate |
| TROPP_THERMAL | Agcm | Pa | xy | tropopause pressure based on thermal estimate |
| TROPP_BLENDED | Agcm | Pa | xy | tropopause pressure based on blended estimate |
| TROPT | Agcm | K | xy | tropopause temperature using blended TROPP estimate |
| TROPQ | Agcm | kg kg-1 | xy | tropopause specific humidity using blended TROPP estimate |
| TQV | Agcm | kg m-2 | xy | total precipitable water vapor |
| TQI | Agcm | kg m-2 | xy | total precipitable ice water |
| TQL | Agcm | kg m-2 | xy | total precipitable liquid water |
| TOX | Agcm | kg m-2 | xy | total column odd oxygen |
| MASS | Agcm | kg m-2 | xy | atmospheric mass |
| KE | Agcm | J m-2 | xy | vertically integrated kinetic energy |
| CPT | Agcm | J m-2 | xy | vertically integrated enthalpy |
| THV | Agcm | K | xy | vertically integrated virtual potential temperature |
| QLTOT | Agcm | kg kg-1 | xyz | mass fraction of cloud liquid water |
| QITOT | Agcm | kg kg-1 | xyz | mass fraction of cloud ice water |
| PHIS | Agcm | m+2 s-2 | xy | surface geopotential height |
| SGH | Agcm | m | xy | isotropic stdv of GWD topography |
| GWDVARX | Agcm | m+2 | xy | east-west variance of GWD topography |
| GWDVARY | Agcm | m+2 | xy | north-south variance of GWD topography |
| GWDVARXY | Agcm | m+2 | xy | SW-NE variance of GWD topography |
| GWDVARYX | Agcm | m+2 | xy | NW-SE variance of GWD topography |
| TRBVAR | Agcm | m+2 | xy | isotropic variance of TRB topography |
| VARFLT | Agcm | m+2 | xy | isotropic variance of filtered topography |
| AREA | Agcm | m+2 | xy | isotropic variance of filtered topography |
| AK | Agcm | m+2 | xy | isotropic variance of filtered topography |
| BK | Agcm | m+2 | xy | isotropic variance of filtered topography |
| PLE | Agcm | m+2 | xy | isotropic variance of filtered topography |
| PS | Agcm | m+2 | xy | isotropic variance of filtered topography |
| DELP | Agcm | m+2 | xy | isotropic variance of filtered topography |
| PE | Agcm | m+2 | xy | isotropic variance of filtered topography |
| PT | Agcm | m+2 | xy | isotropic variance of filtered topography |
| TV | Agcm | m+2 | xy | isotropic variance of filtered topography |
| T | Agcm | m+2 | xy | isotropic variance of filtered topography |
| U | Agcm | m+2 | xy | isotropic variance of filtered topography |
| V | Agcm | m+2 | xy | isotropic variance of filtered topography |
| W | Agcm | m+2 | xy | isotropic variance of filtered topography |
| U_DGRID | Agcm | m+2 | xy | isotropic variance of filtered topography |
| V_DGRID | Agcm | m+2 | xy | isotropic variance of filtered topography |
| O3PPMV | Agcm | m+2 | xy | isotropic variance of filtered topography |
| OX | Agcm | m+2 | xy | isotropic variance of filtered topography |
| Q | Agcm | m+2 | xy | isotropic variance of filtered topography |
| QCTOT | Agcm | m+2 | xy | isotropic variance of filtered topography |
| U10N | Agcm | m+2 | xy | isotropic variance of filtered topography |
| V10N | Agcm | m+2 | xy | isotropic variance of filtered topography |
| SNOMAS | Agcm | m+2 | xy | isotropic variance of filtered topography |
| WET1 | Agcm | m+2 | xy | isotropic variance of filtered topography |
| TSOIL1 | Agcm | m+2 | xy | isotropic variance of filtered topography |
| LWI | Agcm | m+2 | xy | isotropic variance of filtered topography |
| Z0 | Agcm | m+2 | xy | isotropic variance of filtered topography |
| TS | Agcm | m+2 | xy | isotropic variance of filtered topography |
| TRANA | Agcm | m+2 | xy | isotropic variance of filtered topography |
| FRLAND | Agcm | m+2 | xy | isotropic variance of filtered topography |
| FRLANDICE | Agcm | m+2 | xy | isotropic variance of filtered topography |
| FRLAKE | Agcm | m+2 | xy | isotropic variance of filtered topography |
| FROCEAN | Agcm | m+2 | xy | isotropic variance of filtered topography |
| FRACI | Agcm | m+2 | xy | isotropic variance of filtered topography |
| BCMASS | BC | kgkg | xyz | Black Carbon Mass Mixing Ratio ENSEMBLE |
| BCCONC | BC | kg m-3 | xyz | Black Carbon Mass Concentration ENSEMBLE |
| BCEXTCOEF | BC | m-1 | xyz | Black Carbon Extinction Coefficient \[550 nm\] ENSEMBLE |
| BCSCACOEF | BC | m-1 | xyz | Black Carbon Scattering Coefficient \[550 nm\] ENSEMBLE |
| BCEM001 | BC | kg m-2 s-1 | xy | Black Carbon Emission Bin 001 ENSEMBLE |
| BCEM002 | BC | kg m-2 s-1 | xy | Black Carbon Emission Bin 002 ENSEMBLE |
| BCSD001 | BC | kg m-2 s-1 | xy | Black Carbon Sedimentation Bin 001 ENSEMBLE |
| BCSD002 | BC | kg m-2 s-1 | xy | Black Carbon Sedimentation Bin 002 ENSEMBLE |
| BCDP001 | BC | kg m-2 s-1 | xy | Black Carbon Dry Deposition Bin 001 ENSEMBLE |
| BCDP002 | BC | kg m-2 s-1 | xy | Black Carbon Dry Deposition Bin 002 ENSEMBLE |
| BCWT001 | BC | kg m-2 s-1 | xy | Black Carbon Wet Deposition Bin 001 ENSEMBLE |
| BCWT002 | BC | kg m-2 s-1 | xy | Black Carbon Wet Deposition Bin 002 ENSEMBLE |
| BCSV001 | BC | kg m-2 s-1 | xy | Black Carbon Convective Scavenging Bin 001 ENSEMBLE |
| BCSV002 | BC | kg m-2 s-1 | xy | Black Carbon Convective Scavenging Bin 002 ENSEMBLE |
| BCHYPHIL | BC | kg m-2 s-1 | xy | Black Carbon Hydrophobic to Hydrophilic ENSEMBLE |
| BCEMAN | BC | kg m-2 s-1 | xy | Black Carbon Anthropogenic Emissions ENSEMBLE |
| BCEMBB | BC | kg m-2 s-1 | xy | Black Carbon Biomass Burning Emissions ENSEMBLE |
| BCEMBF | BC | kg m-2 s-1 | xy | Black Carbon Biofuel Emissions ENSEMBLE |
| BCSMASS | BC | kg m-3 | xy | Black Carbon Surface Mass Concentration ENSEMBLE |
| BCCMASS | BC | kg m-2 | xy | Black Carbon Column Mass Density ENSEMBLE |
| BCEXTTAU | BC | 1 | xy | Black Carbon Extinction AOT \[550 nm\] ENSEMBLE |
| BCSCATAU | BC | 1 | xy | Black Carbon Scattering AOT \[550 nm\] ENSEMBLE |
| BCANGSTR | BC | 1 | xy | Black Carbon Angstrom parameter \[470-870 nm\] ENSEMBLE |
| BCFLUXU | BC | kg m-1 s-1 | xy | Black Carbon column u-wind mass flux ENSEMBLE |
| BCFLUXV | BC | kg m-1 s-1 | xy | Black Carbon column v-wind mass flux ENSEMBLE |
| BCMASSbiob | BC | kgkg | xyz | Black Carbon Mass Mixing Ratio biob |
| BCCONCbiob | BC | kg m-3 | xyz | Black Carbon Mass Concentration biob |
| BCEXTCOEFbiob | BC | m-1 | xyz | Black Carbon Extinction Coefficient \[550 nm\] biob |
| BCSCACOEFbiob | BC | m-1 | xyz | Black Carbon Scattering Coefficient \[550 nm\] biob |
| BCEM001biob | BC | kg m-2 s-1 | xy | Black Carbon Emission Bin 001 biob |
| BCEM002biob | BC | kg m-2 s-1 | xy | Black Carbon Emission Bin 002 biob |
| BCSD001biob | BC | kg m-2 s-1 | xy | Black Carbon Sedimentation Bin 001 biob |
| BCSD002biob | BC | kg m-2 s-1 | xy | Black Carbon Sedimentation Bin 002 biob |
| BCDP001biob | BC | kg m-2 s-1 | xy | Black Carbon Dry Deposition Bin 001 biob |
| BCDP002biob | BC | kg m-2 s-1 | xy | Black Carbon Dry Deposition Bin 002 biob |
| BCWT001biob | BC | kg m-2 s-1 | xy | Black Carbon Wet Deposition Bin 001 biob |
| BCWT002biob | BC | kg m-2 s-1 | xy | Black Carbon Wet Deposition Bin 002 biob |
| BCSV001biob | BC | kg m-2 s-1 | xy | Black Carbon Convective Scavenging Bin 001 biob |
| BCSV002biob | BC | kg m-2 s-1 | xy | Black Carbon Convective Scavenging Bin 002 biob |
| BCHYPHILbiob | BC | kg m-2 s-1 | xy | Black Carbon Hydrophobic to Hydrophilic biob |
| BCEMANbiob | BC | kg m-2 s-1 | xy | Black Carbon Anthropogenic Emissions biob |
| BCEMBBbiob | BC | kg m-2 s-1 | xy | Black Carbon Biomass Burning Emissions biob |
| BCEMBFbiob | BC | kg m-2 s-1 | xy | Black Carbon Biofuel Emissions biob |
| BCSMASSbiob | BC | kg m-3 | xy | Black Carbon Surface Mass Concentration biob |
| BCCMASSbiob | BC | kg m-2 | xy | Black Carbon Column Mass Density biob |
| BCEXTTAUbiob | BC | 1 | xy | Black Carbon Extinction AOT \[550 nm\] biob |
| BCSCATAUbiob | BC | 1 | xy | Black Carbon Scattering AOT \[550 nm\] biob |
| BCANGSTRbiob | BC | 1 | xy | Black Carbon Angstrom parameter \[470-870 nm\] biob |
| BCFLUXUbiob | BC | kg m-1 s-1 | xy | Black Carbon column u-wind mass flux biob |
| BCFLUXVbiob | BC | kg m-1 s-1 | xy | Black Carbon column v-wind mass flux biob |
| BCMASSanth | BC | kgkg | xyz | Black Carbon Mass Mixing Ratio anth |
| BCCONCanth | BC | kg m-3 | xyz | Black Carbon Mass Concentration anth |
| BCEXTCOEFanth | BC | m-1 | xyz | Black Carbon Extinction Coefficient \[550 nm\] anth |
| BCSCACOEFanth | BC | m-1 | xyz | Black Carbon Scattering Coefficient \[550 nm\] anth |
| BCEM001anth | BC | kg m-2 s-1 | xy | Black Carbon Emission Bin 001 anth |
| BCEM002anth | BC | kg m-2 s-1 | xy | Black Carbon Emission Bin 002 anth |
| BCSD001anth | BC | kg m-2 s-1 | xy | Black Carbon Sedimentation Bin 001 anth |
| BCSD002anth | BC | kg m-2 s-1 | xy | Black Carbon Sedimentation Bin 002 anth |
| BCDP001anth | BC | kg m-2 s-1 | xy | Black Carbon Dry Deposition Bin 001 anth |
| BCDP002anth | BC | kg m-2 s-1 | xy | Black Carbon Dry Deposition Bin 002 anth |
| BCWT001anth | BC | kg m-2 s-1 | xy | Black Carbon Wet Deposition Bin 001 anth |
| BCWT002anth | BC | kg m-2 s-1 | xy | Black Carbon Wet Deposition Bin 002 anth |
| BCSV001anth | BC | kg m-2 s-1 | xy | Black Carbon Convective Scavenging Bin 001 anth |
| BCSV002anth | BC | kg m-2 s-1 | xy | Black Carbon Convective Scavenging Bin 002 anth |
| BCHYPHILanth | BC | kg m-2 s-1 | xy | Black Carbon Hydrophobic to Hydrophilic anth |
| BCEMANanth | BC | kg m-2 s-1 | xy | Black Carbon Anthropogenic Emissions anth |
| BCEMBBanth | BC | kg m-2 s-1 | xy | Black Carbon Biomass Burning Emissions anth |
| BCEMBFanth | BC | kg m-2 s-1 | xy | Black Carbon Biofuel Emissions anth |
| BCSMASSanth | BC | kg m-3 | xy | Black Carbon Surface Mass Concentration anth |
| BCCMASSanth | BC | kg m-2 | xy | Black Carbon Column Mass Density anth |
| BCEXTTAUanth | BC | 1 | xy | Black Carbon Extinction AOT \[550 nm\] anth |
| BCSCATAUanth | BC | 1 | xy | Black Carbon Scattering AOT \[550 nm\] anth |
| BCANGSTRanth | BC | 1 | xy | Black Carbon Angstrom parameter \[470-870 nm\] anth |
| BCFLUXUanth | BC | kg m-1 s-1 | xy | Black Carbon column u-wind mass flux anth |
| BCFLUXVanth | BC | kg m-1 s-1 | xy | Black Carbon column v-wind mass flux anth |
| BRCMASS | BRC | kg kg-1 | xyz | Brown Carbon Particulate Matter Mass Mixing Ratio ENSEMBLE |
| BRCCONC | BRC | kg m-3 | xyz | Brown Carbon Particulate Matter Mass Concentration ENSEMBLE |
| BRCEXTCOEF | BRC | m-1 | xyz | Brown Carbon Particulate Matter Ext. Coefficient \[550 nm\] ENSEMBLE |
| BRCSCACOEF | BRC | m-1 | xyz | Brown Carbon Particulate Matter Scatt. Coefficient \[550 nm\] ENSEMBLE |
| BRCEM001 | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Emission Bin 001 ENSEMBLE |
| BRCEM002 | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Emission Bin 002 ENSEMBLE |
| BRCSD001 | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Sedimentation Bin 001 ENSEMBLE |
| BRCSD002 | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Sedimentation Bin 002 ENSEMBLE |
| BRCDP001 | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Dry Deposition Bin 001 ENSEMBLE |
| BRCDP002 | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Dry Deposition Bin 002 ENSEMBLE |
| BRCWT001 | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Wet Deposition Bin 001 ENSEMBLE |
| BRCWT002 | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Wet Deposition Bin 002 ENSEMBLE |
| BRCSV001 | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Convective Scavenging Bin 001 ENSEMBLE |
| BRCSV002 | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Convective Scavenging Bin 002 ENSEMBLE |
| BRCHYPHIL | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Hydrophobic to Hydrophilic ENSEMBLE |
| BRCEMAN | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Anthropogenic Emissions ENSEMBLE |
| BRCEMBB | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Biomass Burning Emissions ENSEMBLE |
| BRCEMBF | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Biofuel Emissions ENSEMBLE |
| BRCEMBG | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter Biogenic Emissions ENSEMBLE |
| BRCPSOA | BRC | kg m-2 s-1 | xy | Brown Carbon Particulate Matter SOA Production ENSEMBLE |
| BRCSMASS | BRC | kg m-3 | xy | Brown Carbon Particulate Matter Surface Mass Concentration ENSEMBLE |
| BRCCMASS | BRC | kg m-2 | xy | Brown Carbon Particulate Matter Column Mass Density ENSEMBLE |
| BRCEXTTAU | BRC | 1 | xy | Brown Carbon Particulate Matter Extinction AOT \[550 nm\] ENSEMBLE |
| BRCSCATAU | BRC | 1 | xy | Brown Carbon Particulate Matter Scattering AOT \[550 nm\] ENSEMBLE |
| BRCANGSTR | BRC | 1 | xy | Brown Carbon Particulate Matter Angstrom parameter \[470-870 nm\] ENSEMBLE |
| BRCFLUXU | BRC | kg m-1 s-1 | xy | Brown Carbon Particulate Matter column u-wind mass flux ENSEMBLE |
| BRCFLUXV | BRC | kg m-1 s-1 | xy | Brown Carbon Particulate Matter column v-wind mass flux ENSEMBLE |
| CARMA_DUEM | CARMA | kg m-2 s-1 | xy | Dust emission flux |
| CARMA_DUDP | CARMA | kg m-2 s-1 | xy | Dust deposition flux |
| CARMA_DUSD | CARMA | kg m-2 s-1 | xy | Dust sedimentation flux |
| CARMA_DUWT | CARMA | kg m-2 s-1 | xy | Dust wet-deposition flux |
| CARMA_DUSV | CARMA | kg m-2 s-1 | xy | Dust convective scavenging flux |
| CARMA_DUCMASS | CARMA | kg m-2 | xy | Dust column burden |
| CARMA_DUSMASS | CARMA | kg m-3 | xy | Dust surface mass concentration |
| CARMA_DUEXTTAU | CARMA | 1 | xy | Dust 550-nm extinction AOT |
| CARMA_DUSCATAU | CARMA | 1 | xy | Dust 550-nm scattering AOT |
| CARMA_DUANGSTR | CARMA | 1 | xy | Dust 470-870 nm Angstrom parameter |
| CARMA_DUFLUXU | CARMA | kg m-1 s-1 | xy | Dust column u-wind mass flux |
| CARMA_DUFLUXV | CARMA | kg m-1 s-1 | xy | Dust column v-wind mass flux |
| CARMA_DUMASS | CARMA | kg kg-1 | xyz | Dust Mass Mixing Ratio |
| CARMA_DUCONC | CARMA | kg m-3 | xyz | Dust Mass Concentration |
| CARMA_DUSAREA | CARMA | m-2 m-3 | xyz | Dust Total Surace Area Density |
| CARMA_DUNUMD | CARMA | m-3 | xyz | Dust Total Number Density |
| CARMA_DUREFF | CARMA | m | xyz | Dust Particle Effective Radius |
| CARMA_MXDUEM | CARMA | kg m-2 s-1 | xy | Mixed Dust emission flux |
| CARMA_MXDUDP | CARMA | kg m-2 s-1 | xy | Mixed Dust deposition flux |
| CARMA_MXDUSD | CARMA | kg m-2 s-1 | xy | Mixed Dust sedimentation flux |
| CARMA_MXDUWT | CARMA | kg m-2 s-1 | xy | Mixed Dust wet-deposition flux |
| CARMA_MXDUSV | CARMA | kg m-2 s-1 | xy | Mixed Dust convective scavenging flux |
| CARMA_MXDUCMASS | CARMA | kg m-2 | xy | Mixed Dust column burden |
| CARMA_MXDUSMASS | CARMA | kg m-3 | xy | Mixed Dust surface mass concentration |
| CARMA_MXDUEXTTAU | CARMA | 1 | xy | Mixed Dust 550-nm extinction AOT |
| CARMA_MXDUSCATAU | CARMA | 1 | xy | Mixed Dust 550-nm scattering AOT |
| CARMA_MXDUANGSTR | CARMA | 1 | xy | Mixed Dust 470-870 nm Angstrom parameter |
| CARMA_MXDUFLUXU | CARMA | kg m-1 s-1 | xy | Mixed Dust column u-wind mass flux |
| CARMA_MXDUFLUXV | CARMA | kg m-1 s-1 | xy | Mixed Dust column v-wind mass flux |
| CARMA_MXDUMASS | CARMA | kg kg-1 | xyz | Mixed Dust Mass Mixing Ratio |
| CARMA_MXDUCONC | CARMA | kg m-3 | xyz | Mixed Dust Mass Concentration |
| CARMA_ASHEM | CARMA | kg m-2 s-1 | xy | Ash emission flux |
| CARMA_ASHDP | CARMA | kg m-2 s-1 | xy | Ash deposition flux |
| CARMA_ASHSD | CARMA | kg m-2 s-1 | xy | Ash sedimentation flux |
| CARMA_ASHWT | CARMA | kg m-2 s-1 | xy | Ash wet-deposition flux |
| CARMA_ASHSV | CARMA | kg m-2 s-1 | xy | Ash convective scavenging flux |
| CARMA_ASHCMASS | CARMA | kg m-2 | xy | Ash column burden |
| CARMA_ASHSMASS | CARMA | kg m-3 | xy | Ash surface mass concentration |
| CARMA_ASHEXTTAU | CARMA | 1 | xy | Ash 550-nm extinction AOT |
| CARMA_ASHSCATAU | CARMA | 1 | xy | Ash 550-nm scattering AOT |
| CARMA_ASHANGSTR | CARMA | 1 | xy | Ash 470-870 nm Angstrom parameter |
| CARMA_ASHFLUXU | CARMA | kg m-1 s-1 | xy | Ash column u-wind mass flux |
| CARMA_ASHFLUXV | CARMA | kg m-1 s-1 | xy | Ash column v-wind mass flux |
| CARMA_ASHMASS | CARMA | kg kg-1 | xyz | Ash Mass Mixing Ratio |
| CARMA_ASHCONC | CARMA | kg m-3 | xyz | Ash Mass Concentration |
| CARMA_MXASHEM | CARMA | kg m-2 s-1 | xy | Mixed Ash emission flux |
| CARMA_MXASHDP | CARMA | kg m-2 s-1 | xy | Mixed Ash deposition flux |
| CARMA_MXASHSD | CARMA | kg m-2 s-1 | xy | Mixed Ash sedimentation flux |
| CARMA_MXASHWT | CARMA | kg m-2 s-1 | xy | Mixed Ash wet-deposition flux |
| CARMA_MXASHSV | CARMA | kg m-2 s-1 | xy | Mixed Ash convective scavenging flux |
| CARMA_MXASHCMASS | CARMA | kg m-2 | xy | Mixed Ash column burden |
| CARMA_MXASHSMASS | CARMA | kg m-3 | xy | Mixed Ash surface mass concentration |
| CARMA_MXASHEXTTAU | CARMA | 1 | xy | Mixed Ash 550-nm extinction AOT |
| CARMA_MXASHSCATAU | CARMA | 1 | xy | Mixed Ash 550-nm scattering AOT |
| CARMA_MXASHANGSTR | CARMA | 1 | xy | Mixed Ash 470-870 nm Angstrom parameter |
| CARMA_MXASHFLUXU | CARMA | kg m-1 s-1 | xy | Mixed Ash column u-wind mass flux |
| CARMA_MXASHFLUXV | CARMA | kg m-1 s-1 | xy | Mixed Ash column v-wind mass flux |
| CARMA_MXASHMASS | CARMA | kg kg-1 | xyz | Mixed Ash Mass Mixing Ratio |
| CARMA_MXASHCONC | CARMA | kg m-3 | xyz | Mixed Ash Mass Concentration |
| CARMA_SSEM | CARMA | kg m-2 s-1 | xy | Seasalt emission flux |
| CARMA_SSDP | CARMA | kg m-2 s-1 | xy | Seasalt deposition flux |
| CARMA_SSSD | CARMA | kg m-2 s-1 | xy | Seasalt sedimentation flux |
| CARMA_SSWT | CARMA | kg m-2 s-1 | xy | Seasalt wet-deposition flux |
| CARMA_SSSV | CARMA | kg m-2 s-1 | xy | Seasalt convective scavenging flux |
| CARMA_SSCMASS | CARMA | kg m-2 | xy | Seasalt column burden |
| CARMA_SSSMASS | CARMA | kg m-3 | xy | Seasalt surface mass concentration |
| CARMA_SSEXTTAU | CARMA | 1 | xy | Seasalt 550-nm extinction AOT |
| CARMA_SSSCATAU | CARMA | 1 | xy | Seasalt 550-nm scattering AOT |
| CARMA_SSANGSTR | CARMA | 1 | xy | Seasalt 470-870 nm Angstrom parameter |
| CARMA_SSFLUXU | CARMA | kg m-1 s-1 | xy | Seasalt column u-wind mass flux |
| CARMA_SSFLUXV | CARMA | kg m-1 s-1 | xy | Seasalt column v-wind mass flux |
| CARMA_SSMASS | CARMA | kg kg-1 | xyz | Seasalt Mass Mixing Ratio |
| CARMA_SSCONC | CARMA | kg m-3 | xyz | Seasalt Mass Concentration |
| CARMA_SSSAREA | CARMA | m-2 m-3 | xyz | Seasalt Total Surace Area Density |
| CARMA_SSNUMD | CARMA | m-3 | xyz | Seasalt Total Number Density |
| CARMA_SSREFF | CARMA | m | xyz | Seasalt Particle Effective Radius |
| CARMA_MXSSEM | CARMA | kg m-2 s-1 | xy | Mixed Seasalt emission flux |
| CARMA_MXSSDP | CARMA | kg m-2 s-1 | xy | Mixed Seasalt deposition flux |
| CARMA_MXSSSD | CARMA | kg m-2 s-1 | xy | Mixed Seasalt sedimentation flux |
| CARMA_MXSSWT | CARMA | kg m-2 s-1 | xy | Mixed Seasalt wet-deposition flux |
| CARMA_MXSSSV | CARMA | kg m-2 s-1 | xy | Mixed Seasalt convective scavenging flux |
| CARMA_MXSSCMASS | CARMA | kg m-2 | xy | Mixed Seasalt column burden |
| CARMA_MXSSSMASS | CARMA | kg m-3 | xy | Mixed Seasalt surface mass concentration |
| CARMA_MXSSEXTTAU | CARMA | 1 | xy | Mixed Seasalt 550-nm extinction AOT |
| CARMA_MXSSSCATAU | CARMA | 1 | xy | Mixed Seasalt 550-nm scattering AOT |
| CARMA_MXSSANGSTR | CARMA | 1 | xy | Mixed Seasalt 470-870 nm Angstrom parameter |
| CARMA_MXSSFLUXU | CARMA | kg m-1 s-1 | xy | Mixed Seasalt column u-wind mass flux |
| CARMA_MXSSFLUXV | CARMA | kg m-1 s-1 | xy | Mixed Seasalt column v-wind mass flux |
| CARMA_MXSSMASS | CARMA | kg kg-1 | xyz | Mixed Seasalt Mass Mixing Ratio |
| CARMA_MXSSCONC | CARMA | kg m-3 | xyz | Mixed Seasalt Mass Concentration |
| CARMA_SUDP | CARMA | kg m-2 s-1 | xy | Sulfate deposition flux |
| CARMA_SUSD | CARMA | kg m-2 s-1 | xy | Sulfate sedimentation flux |
| CARMA_SUWT | CARMA | kg m-2 s-1 | xy | Sulfate wet-deposition flux |
| CARMA_SUSV | CARMA | kg m-2 s-1 | xy | Sulfate convective scavenging flux |
| CARMA_SUCMASS | CARMA | kg m-2 | xy | Sulfate column burden |
| CARMA_SUSMASS | CARMA | kg m-3 | xy | Sulfate surface mass concentration |
| CARMA_SUEXTTAU | CARMA | 1 | xy | Sulfate 550-nm extinction AOT |
| CARMA_SUSCATAU | CARMA | 1 | xy | Sulfate 550-nm scattering AOT |
| CARMA_SUANGSTR | CARMA | 1 | xy | Sulfate 470-870 nm Angstrom parameter |
| CARMA_SUFLUXU | CARMA | kg m-1 s-1 | xy | Sulfate column u-wind mass flux |
| CARMA_SUFLUXV | CARMA | kg m-1 s-1 | xy | Sulfate column v-wind mass flux |
| CARMA_SUMASS | CARMA | kg kg-1 | xyz | Sulfate Mass Mixing Ratio |
| CARMA_SUCONC | CARMA | kg m-3 | xyz | Sulfate Mass Concentration |
| CARMA_SUNUC | CARMA | m-3 s-1 | xyz | Sulfate Total Nucleation Rate |
| CARMA_SUSAREA | CARMA | m-2 m-3 | xyz | Sulfate Total Surace Area Density |
| CARMA_SUSAREAv | CARMA | m-2 m-3 | xyz | Sulfate Total Surace Area Density (zeroed volcanic) |
| CARMA_SUNUMD | CARMA | m-3 | xyz | Sulfate Total Number Density |
| CARMA_SUREFF | CARMA | m | xyz | Sulfate Particle Effective Radius |
| CARMA_H2SO4CMASS | CARMA | kg m-2 | xy | Sulfuric Acid vapor column burden |
| CARMA_MXSAREA | CARMA | m-2 m-3 | xyz | Mixed Group Total Surace Area Density |
| CARMA_MXNUMD | CARMA | m-3 | xyz | Mixed Group Total Number Density |
| CARMA_MXREFF | CARMA | m | xyz | Mixed Group Particle Effective Radius |
| CARMA_MXSUDP | CARMA | kg m-2 s-1 | xy | Mixed Sulfate deposition flux |
| CARMA_MXSUSD | CARMA | kg m-2 s-1 | xy | Mixed Sulfate sedimentation flux |
| CARMA_MXSUWT | CARMA | kg m-2 s-1 | xy | Mixed Sulfate wet-deposition flux |
| CARMA_MXSUSV | CARMA | kg m-2 s-1 | xy | Mixed Sulfate convective scavenging flux |
| CARMA_MXSUCMASS | CARMA | kg m-2 | xy | Mixed Sulfate column burden |
| CARMA_MXSUSMASS | CARMA | kg m-3 | xy | Mixed Sulfate surface mass concentration |
| CARMA_MXSUEXTTAU | CARMA | 1 | xy | Mixed Sulfate 550-nm extinction AOT |
| CARMA_MXSUSCATAU | CARMA | 1 | xy | Mixed Sulfate 550-nm scattering AOT |
| CARMA_MXSUANGSTR | CARMA | 1 | xy | Mixed Sulfate 470-870 nm Angstrom parameter |
| CARMA_MXSUFLUXU | CARMA | kg m-1 s-1 | xy | Mixed Sulfate column u-wind mass flux |
| CARMA_MXSUFLUXV | CARMA | kg m-1 s-1 | xy | Mixed Sulfate column v-wind mass flux |
| CARMA_MXSUMASS | CARMA | kg kg-1 | xyz | Mixed Sulfate Mass Mixing Ratio |
| CARMA_MXSUCONC | CARMA | kg m-3 | xyz | Mixed Sulfate Mass Concentration |
| CARMA_SMEM | CARMA | kg m-2 s-1 | xy | Smoke emission flux |
| CARMA_SMDP | CARMA | kg m-2 s-1 | xy | Smoke deposition flux |
| CARMA_SMSD | CARMA | kg m-2 s-1 | xy | Smoke sedimentation flux |
| CARMA_SMWT | CARMA | kg m-2 s-1 | xy | Smoke wet-deposition flux |
| CARMA_SMSV | CARMA | kg m-2 s-1 | xy | Smoke convective scavenging flux |
| CARMA_SMCMASS | CARMA | kg m-2 | xy | Smoke column burden |
| CARMA_SMSMASS | CARMA | kg m-3 | xy | Smoke surface mass concentration |
| CARMA_SMEXTTAU | CARMA | 1 | xy | Smoke 550-nm extinction AOT |
| CARMA_SMSCATAU | CARMA | 1 | xy | Smoke 550-nm scattering AOT |
| CARMA_SMANGSTR | CARMA | 1 | xy | Smoke 470-870 nm Angstrom parameter |
| CARMA_SMFLUXU | CARMA | kg m-1 s-1 | xy | Smoke column u-wind mass flux |
| CARMA_SMFLUXV | CARMA | kg m-1 s-1 | xy | Smoke column v-wind mass flux |
| CARMA_SMMASS | CARMA | kg kg-1 | xyz | Smoke Mass Mixing Ratio |
| CARMA_SMCONC | CARMA | kg m-3 | xyz | Smoke Mass Concentration |
| CARMA_SMSAREA | CARMA | m-2 m-3 | xyz | Smoke Total Surace Area Density |
| CARMA_SMNUMD | CARMA | m-3 | xyz | Smoke Total Number Density |
| CARMA_SMREFF | CARMA | m | xyz | Smoke Particle Effective Radius |
| CARMA_MXSMEM | CARMA | kg m-2 s-1 | xy | Mixed Smoke emission flux |
| CARMA_MXSMDP | CARMA | kg m-2 s-1 | xy | Mixed Smoke deposition flux |
| CARMA_MXSMSD | CARMA | kg m-2 s-1 | xy | Mixed Smoke sedimentation flux |
| CARMA_MXSMWT | CARMA | kg m-2 s-1 | xy | Mixed Smoke wet-deposition flux |
| CARMA_MXSMSV | CARMA | kg m-2 s-1 | xy | Mixed Smoke convective scavenging flux |
| CARMA_MXSMCMASS | CARMA | kg m-2 | xy | Mixed Smoke column burden |
| CARMA_MXSMSMASS | CARMA | kg m-3 | xy | Mixed Smoke surface mass concentration |
| CARMA_MXSMEXTTAU | CARMA | 1 | xy | Mixed Smoke 550-nm extinction AOT |
| CARMA_MXSMSCATAU | CARMA | 1 | xy | Mixed Smoke 550-nm scattering AOT |
| CARMA_MXSMANGSTR | CARMA | 1 | xy | Mixed Smoke 470-870 nm Angstrom parameter |
| CARMA_MXSMFLUXU | CARMA | kg m-1 s-1 | xy | Mixed Smoke column u-wind mass flux |
| CARMA_MXSMFLUXV | CARMA | kg m-1 s-1 | xy | Mixed Smoke column v-wind mass flux |
| CARMA_MXSMMASS | CARMA | kg kg-1 | xyz | Mixed Smoke Mass Mixing Ratio |
| CARMA_MXSMCONC | CARMA | kg m-3 | xyz | Mixed Smoke Mass Concentration |
| CARMA_BCEM | CARMA | kg m-2 s-1 | xy | Black Carbon emission flux |
| CARMA_BCDP | CARMA | kg m-2 s-1 | xy | Black Carbon deposition flux |
| CARMA_BCSD | CARMA | kg m-2 s-1 | xy | Black Carbon sedimentation flux |
| CARMA_BCWT | CARMA | kg m-2 s-1 | xy | Black Carbon wet-deposition flux |
| CARMA_BCSV | CARMA | kg m-2 s-1 | xy | Black Carbon convective scavenging flux |
| CARMA_BCCMASS | CARMA | kg m-2 | xy | Black Carbon column burden |
| CARMA_BCSMASS | CARMA | kg m-3 | xy | Black Carbon surface mass concentration |
| CARMA_BCEXTTAU | CARMA | 1 | xy | Black Carbon 550-nm extinction AOT |
| CARMA_BCSCATAU | CARMA | 1 | xy | Black Carbon 550-nm scattering AOT |
| CARMA_BCANGSTR | CARMA | 1 | xy | Black Carbon 470-870 nm Angstrom parameter |
| CARMA_BCFLUXU | CARMA | kg m-1 s-1 | xy | Black Carbon column u-wind mass flux |
| CARMA_BCFLUXV | CARMA | kg m-1 s-1 | xy | Black Carbon column v-wind mass flux |
| CARMA_BCMASS | CARMA | kg kg-1 | xyz | Black Carbon Mass Mixing Ratio |
| CARMA_BCCONC | CARMA | kg m-3 | xyz | Black Carbon Mass Concentration |
| CARMA_MXBCEM | CARMA | kg m-2 s-1 | xy | Mixed Black Carbon emission flux |
| CARMA_MXBCDP | CARMA | kg m-2 s-1 | xy | Mixed Black Carbon deposition flux |
| CARMA_MXBCSD | CARMA | kg m-2 s-1 | xy | Mixed Black Carbon sedimentation flux |
| CARMA_MXBCWT | CARMA | kg m-2 s-1 | xy | Mixed Black Carbon wet-deposition flux |
| CARMA_MXBCSV | CARMA | kg m-2 s-1 | xy | Mixed Black Carbon convective scavenging flux |
| CARMA_MXBCCMASS | CARMA | kg m-2 | xy | Mixed Black Carbon column burden |
| CARMA_MXBCSMASS | CARMA | kg m-3 | xy | Mixed Black Carbon surface mass concentration |
| CARMA_MXBCEXTTAU | CARMA | 1 | xy | Mixed Black Carbon 550-nm extinction AOT |
| CARMA_MXBCSCATAU | CARMA | 1 | xy | Mixed Black Carbon 550-nm scattering AOT |
| CARMA_MXBCANGSTR | CARMA | 1 | xy | Mixed Black Carbon 470-870 nm Angstrom parameter |
| CARMA_MXBCFLUXU | CARMA | kg m-1 s-1 | xy | Mixed Black Carbon column u-wind mass flux |
| CARMA_MXBCFLUXV | CARMA | kg m-1 s-1 | xy | Mixed Black Carbon column v-wind mass flux |
| CARMA_MXBCMASS | CARMA | kg kg-1 | xyz | Mixed Black Carbon Mass Mixing Ratio |
| CARMA_MXBCCONC | CARMA | kg m-3 | xyz | Mixed Black Carbon Mass Concentration |
| CARMA_TOTEXTTAU | CARMA | 1 | xy | Total 550-nm extinction AOT |
| CARMA_TOTSCATAU | CARMA | 1 | xy | Total 550-nm scattering AOT |
| CARMA_TOTANGSTR | CARMA | 1 | xy | Total 470-870 nm Angstrom parameter |
| CARMA_DUEXTCOEF | CARMA | m-1 | xyz | Dust 550 nm extinction coefficient |
| CARMA_DUSCACOEF | CARMA | m-1 | xyz | Dust 550 nm scattering coefficient |
| CARMA_BCEXTCOEF | CARMA | m-1 | xyz | Black Carbon 550 nm extinction coefficient |
| CARMA_BCSCACOEF | CARMA | m-1 | xyz | Black Carbon 550 nm scattering coefficient |
| CARMA_SSEXTCOEF | CARMA | m-1 | xyz | Seasalt 550 nm extinction coefficient |
| CARMA_SSSCACOEF | CARMA | m-1 | xyz | Seasalt 550 nm scattering coefficient |
| CARMA_SMEXTCOEF | CARMA | m-1 | xyz | Smoke 550 nm extinction coefficient |
| CARMA_SMSCACOEF | CARMA | m-1 | xyz | Smoke 550 nm scattering coefficient |
| CARMA_SUEXTCOEF | CARMA | m-1 | xyz | Sulfate 550 nm extinction coefficient |
| CARMA_SUSCACOEF | CARMA | m-1 | xyz | Sulfate 550 nm scattering coefficient |
| CARMA_ASHEXTCOEF | CARMA | m-1 | xyz | Ash 550 nm extinction coefficient |
| CARMA_ASHSCACOEF | CARMA | m-1 | xyz | Ash 550 nm scattering coefficient |
| CARMA_SUBSTEPS | CARMA | 1 | xy | CARMA substeps |
| CARMA_RETRIES | CARMA | 1 | xy | CARMA retries |
| CARMA_ZSUBSTEPS | CARMA | 1 | xyz | CARMA substeps per grid box |
| CARMA_SATH2SO4 | CARMA | 1 | xyz | H2SO4 supersaturation |
| CARMA_SUVF001 | CARMA | m s-1 | xyz | SU group vfall bin 001 |
| CARMA_SUVF002 | CARMA | m s-1 | xyz | SU group vfall bin 002 |
| CARMA_SUVF003 | CARMA | m s-1 | xyz | SU group vfall bin 003 |
| CARMA_SUVF004 | CARMA | m s-1 | xyz | SU group vfall bin 004 |
| CARMA_SUVF005 | CARMA | m s-1 | xyz | SU group vfall bin 005 |
| CARMA_SUVF006 | CARMA | m s-1 | xyz | SU group vfall bin 006 |
| CARMA_SUVF007 | CARMA | m s-1 | xyz | SU group vfall bin 007 |
| CARMA_SUVF008 | CARMA | m s-1 | xyz | SU group vfall bin 008 |
| CARMA_SUVF009 | CARMA | m s-1 | xyz | SU group vfall bin 009 |
| CARMA_SUVF010 | CARMA | m s-1 | xyz | SU group vfall bin 010 |
| CARMA_SUVF011 | CARMA | m s-1 | xyz | SU group vfall bin 011 |
| CARMA_SUVF012 | CARMA | m s-1 | xyz | SU group vfall bin 012 |
| CARMA_SUVF013 | CARMA | m s-1 | xyz | SU group vfall bin 013 |
| CARMA_SUVF014 | CARMA | m s-1 | xyz | SU group vfall bin 014 |
| CARMA_SUVF015 | CARMA | m s-1 | xyz | SU group vfall bin 015 |
| CARMA_SUVF016 | CARMA | m s-1 | xyz | SU group vfall bin 016 |
| CARMA_SUVF017 | CARMA | m s-1 | xyz | SU group vfall bin 017 |
| CARMA_SUVF018 | CARMA | m s-1 | xyz | SU group vfall bin 018 |
| CARMA_SUVF019 | CARMA | m s-1 | xyz | SU group vfall bin 019 |
| CARMA_SUVF020 | CARMA | m s-1 | xyz | SU group vfall bin 020 |
| CARMA_SUVF021 | CARMA | m s-1 | xyz | SU group vfall bin 021 |
| CARMA_SUVF022 | CARMA | m s-1 | xyz | SU group vfall bin 022 |
| CARMA_SUVF023 | CARMA | m s-1 | xyz | SU group vfall bin 023 |
| CARMA_SUVF024 | CARMA | m s-1 | xyz | SU group vfall bin 024 |
| CARMA_MXVF001 | CARMA | m s-1 | xyz | MX group vfall bin 001 |
| CARMA_MXVF002 | CARMA | m s-1 | xyz | MX group vfall bin 002 |
| CARMA_MXVF003 | CARMA | m s-1 | xyz | MX group vfall bin 003 |
| CARMA_MXVF004 | CARMA | m s-1 | xyz | MX group vfall bin 004 |
| CARMA_MXVF005 | CARMA | m s-1 | xyz | MX group vfall bin 005 |
| CARMA_MXVF006 | CARMA | m s-1 | xyz | MX group vfall bin 006 |
| CARMA_MXVF007 | CARMA | m s-1 | xyz | MX group vfall bin 007 |
| CARMA_MXVF008 | CARMA | m s-1 | xyz | MX group vfall bin 008 |
| CARMA_MXVF009 | CARMA | m s-1 | xyz | MX group vfall bin 009 |
| CARMA_MXVF010 | CARMA | m s-1 | xyz | MX group vfall bin 010 |
| CARMA_MXVF011 | CARMA | m s-1 | xyz | MX group vfall bin 011 |
| CARMA_MXVF012 | CARMA | m s-1 | xyz | MX group vfall bin 012 |
| CARMA_MXVF013 | CARMA | m s-1 | xyz | MX group vfall bin 013 |
| CARMA_MXVF014 | CARMA | m s-1 | xyz | MX group vfall bin 014 |
| CARMA_MXVF015 | CARMA | m s-1 | xyz | MX group vfall bin 015 |
| CARMA_MXVF016 | CARMA | m s-1 | xyz | MX group vfall bin 016 |
| CARMA_MXVF017 | CARMA | m s-1 | xyz | MX group vfall bin 017 |
| CARMA_MXVF018 | CARMA | m s-1 | xyz | MX group vfall bin 018 |
| CARMA_MXVF019 | CARMA | m s-1 | xyz | MX group vfall bin 019 |
| CARMA_MXVF020 | CARMA | m s-1 | xyz | MX group vfall bin 020 |
| CARMA_MXVF021 | CARMA | m s-1 | xyz | MX group vfall bin 021 |
| CARMA_MXVF022 | CARMA | m s-1 | xyz | MX group vfall bin 022 |
| CARMA_MXVF023 | CARMA | m s-1 | xyz | MX group vfall bin 023 |
| CARMA_MXVF024 | CARMA | m s-1 | xyz | MX group vfall bin 024 |
| AERO | CARMAchem | kg kg-1 | xyz | aerosol mass mixing ratios |
| AERO_ACI | CARMAchem | kg kg-1 | xyz | aerosol cloud interaction |
| AERO_DP | CARMAchem | kg m-2 s-1 | xy | aerosol deposition |
| CFC12S | CFC | mol mol-1 | xyz | Stratospheric CFC-12 (CCl2F2) |
| CFC12T | CFC | mol mol-1 | xyz | Tropospheric CFC-12 (CCl2F2) |
| CFC12EM | CFC | kg m-2 s-1 | xy | CFC-12 Emission |
| CFC12SLS | CFC | m-3 s-1 | xyz | Stratospheric CFC-12 Loss |
| CFC12TLS | CFC | m-3 s-1 | xyz | Tropospheric CFC-12 Loss |
| CFC12SCL | CFC | kg m-2 | xy | Stratospheric CFC-12 Column |
| CFC12TCL | CFC | kg m-2 | xy | Tropospheric CFC-12 Column |
| CFC12PH | CFC | s-1 | xyz | CFC-12 Photorate |
| CH4EM | CH4 | kg m-2 s-1 | xy | CH4 Emission ENSEMBLE |
| CH4EManimls | CH4 | kg m-2 s-1 | xy | CH4 Emission animals |
| CH4EMcoal | CH4 | kg m-2 s-1 | xy | CH4 Emission coal |
| CH4EMleak | CH4 | kg m-2 s-1 | xy | CH4 Emission leakage |
| CH4EMgasvnt | CH4 | kg m-2 s-1 | xy | CH4 Emission gas venting |
| CH4EMhydz | CH4 | kg m-2 s-1 | xy | CH4 Emission ocean HYDZ |
| CH4EMmsw | CH4 | kg m-2 s-1 | xy | CH4 Emission municipal sewers |
| CH4EMsoilab | CH4 | kg m-2 s-1 | xy | CH4 Emission soil absorption |
| CH4EMtrmite | CH4 | kg m-2 s-1 | xy | CH4 Emission termites |
| CH4EMbogs | CH4 | kg m-2 s-1 | xy | CH4 Emission bogs |
| CH4EMburn | CH4 | kg m-2 s-1 | xy | CH4 Emission biomass burning |
| CH4EMricec | CH4 | kg m-2 s-1 | xy | CH4 Emission rice cultivation |
| CH4EMswamps | CH4 | kg m-2 s-1 | xy | CH4 Emission swamps |
| CH4EMtundra | CH4 | kg m-2 s-1 | xy | CH4 Emission tundra |
| CH4EMbf | CH4 | kg m-2 s-1 | xy | CH4 Emission biofuel |
| CH4EMtot | CH4 | kg m-2 s-1 | xy | CH4 Emission total |
| CH4PD | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production ENSEMBLE |
| CH4PDanimls | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production animals |
| CH4PDcoal | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production coal |
| CH4PDleak | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production leakage |
| CH4PDgasvnt | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production gas venting |
| CH4PDhydz | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production ocean HYDZ |
| CH4PDmsw | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production municipal sewers |
| CH4PDsoilab | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production soil absorption |
| CH4PDtrmite | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production termites |
| CH4PDbogs | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production bogs |
| CH4PDburn | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production biomass burning |
| CH4PDricec | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production rice cultivation |
| CH4PDswamps | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production swamps |
| CH4PDtundra | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production tundra |
| CH4PDbf | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production biofuel |
| CH4PDtot | CH4 | kg m-2 s-1 | xy | CH4 Chemical Production total |
| CH4LS | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss ENSEMBLE |
| CH4LSanimls | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss animals |
| CH4LScoal | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss coal |
| CH4LSleak | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss leakage |
| CH4LSgasvnt | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss gas venting |
| CH4LShydz | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss ocean HYDZ |
| CH4LSmsw | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss municipal sewers |
| CH4LSsoilab | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss soil absorption |
| CH4LStrmite | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss termites |
| CH4LSbogs | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss bogs |
| CH4LSburn | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss biomass burning |
| CH4LSricec | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss rice cultivation |
| CH4LSswamps | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss swamps |
| CH4LStundra | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss tundra |
| CH4LSbf | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss biofuel |
| CH4LStot | CH4 | kg m-2 s-1 | xy | CH4 Chemical Loss total |
| CH4SC | CH4 | ppbv | xy | CH4 Surface Concentration ENSEMBLE |
| CH4SCanimls | CH4 | ppbv | xy | CH4 Surface Concentration animals |
| CH4SCcoal | CH4 | ppbv | xy | CH4 Surface Concentration coal |
| CH4SCleak | CH4 | ppbv | xy | CH4 Surface Concentration leakage |
| CH4SCgasvnt | CH4 | ppbv | xy | CH4 Surface Concentration gas venting |
| CH4SChydz | CH4 | ppbv | xy | CH4 Surface Concentration ocean HYDZ |
| CH4SCmsw | CH4 | ppbv | xy | CH4 Surface Concentration municipal sewers |
| CH4SCsoilab | CH4 | ppbv | xy | CH4 Surface Concentration soil absorption |
| CH4SCtrmite | CH4 | ppbv | xy | CH4 Surface Concentration termites |
| CH4SCbogs | CH4 | ppbv | xy | CH4 Surface Concentration bogs |
| CH4SCburn | CH4 | ppbv | xy | CH4 Surface Concentration biomass burning |
| CH4SCricec | CH4 | ppbv | xy | CH4 Surface Concentration rice cultivation |
| CH4SCswamps | CH4 | ppbv | xy | CH4 Surface Concentration swamps |
| CH4SCtundra | CH4 | ppbv | xy | CH4 Surface Concentration tundra |
| CH4SCbf | CH4 | ppbv | xy | CH4 Surface Concentration biofuel |
| CH4SCtot | CH4 | ppbv | xy | CH4 Surface Concentration total |
| CH4CL | CH4 | kg m-2 | xy | CH4 Column Burden ENSEMBLE |
| CH4CLanimls | CH4 | kg m-2 | xy | CH4 Column Burden animals |
| CH4CLcoal | CH4 | kg m-2 | xy | CH4 Column Burden coal |
| CH4CLleak | CH4 | kg m-2 | xy | CH4 Column Burden leakage |
| CH4CLgasvnt | CH4 | kg m-2 | xy | CH4 Column Burden gas venting |
| CH4CLhydz | CH4 | kg m-2 | xy | CH4 Column Burden ocean HYDZ |
| CH4CLmsw | CH4 | kg m-2 | xy | CH4 Column Burden municipal sewers |
| CH4CLsoilab | CH4 | kg m-2 | xy | CH4 Column Burden soil absorption |
| CH4CLtrmite | CH4 | kg m-2 | xy | CH4 Column Burden termites |
| CH4CLbogs | CH4 | kg m-2 | xy | CH4 Column Burden bogs |
| CH4CLburn | CH4 | kg m-2 | xy | CH4 Column Burden biomass burning |
| CH4CLricec | CH4 | kg m-2 | xy | CH4 Column Burden rice cultivation |
| CH4CLswamps | CH4 | kg m-2 | xy | CH4 Column Burden swamps |
| CH4CLtundra | CH4 | kg m-2 | xy | CH4 Column Burden tundra |
| CH4CLbf | CH4 | kg m-2 | xy | CH4 Column Burden biofuel |
| CH4CLtot | CH4 | kg m-2 | xy | CH4 Column Burden total |
| CH4JL | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss ENSEMBLE |
| CH4JLanimls | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss animals |
| CH4JLcoal | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss coal |
| CH4JLleak | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss leakage |
| CH4JLgasvnt | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss gas venting |
| CH4JLhydz | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss ocean HYDZ |
| CH4JLmsw | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss municipal sewers |
| CH4JLsoilab | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss soil absorption |
| CH4JLtrmite | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss termites |
| CH4JLbogs | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss bogs |
| CH4JLburn | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss biomass burning |
| CH4JLricec | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss rice cultivation |
| CH4JLswamps | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss swamps |
| CH4JLtundra | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss tundra |
| CH4JLbf | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss biofuel |
| CH4JLtot | CH4 | m-3 s-1 | xyz | CH4 Photolytic Loss total |
| CH4QP | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis ENSEMBLE |
| CH4QPanimls | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis animals |
| CH4QPcoal | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis coal |
| CH4QPleak | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis leakage |
| CH4QPgasvnt | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis gas venting |
| CH4QPhydz | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis ocean HYDZ |
| CH4QPmsw | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis municipal sewers |
| CH4QPsoilab | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis soil absorption |
| CH4QPtrmite | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis termites |
| CH4QPbogs | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis bogs |
| CH4QPburn | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis biomass burning |
| CH4QPricec | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis rice cultivation |
| CH4QPswamps | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis swamps |
| CH4QPtundra | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis tundra |
| CH4QPbf | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis biofuel |
| CH4QPtot | CH4 | kg kg-1 s-1 | xyz | H2O tendency from CH4 photolysis total |
| CH4DRY | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction ENSEMBLE |
| CH4DRYanimls | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction animals |
| CH4DRYcoal | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction coal |
| CH4DRYleak | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction leakage |
| CH4DRYgasvnt | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction gas venting |
| CH4DRYhydz | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction ocean HYDZ |
| CH4DRYmsw | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction municipal sewers |
| CH4DRYsoilab | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction soil absorption |
| CH4DRYtrmite | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction termites |
| CH4DRYbogs | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction bogs |
| CH4DRYburn | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction biomass burning |
| CH4DRYricec | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction rice cultivation |
| CH4DRYswamps | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction swamps |
| CH4DRYtundra | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction tundra |
| CH4DRYbf | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction biofuel |
| CH4DRYtot | CH4 | mol mol-1 | xyz | CH4 dry air mole fraction total |
| EMIS | CICE4ColumnPhys | 1 | tile | surface emissivity |
| ALBVR | CICE4ColumnPhys | 1 | tile | surface albedo for visible beam |
| ALBVF | CICE4ColumnPhys | 1 | tile | surface albedo for visible diffuse |
| ALBNR | CICE4ColumnPhys | 1 | tile | surface albedo for near infrared beam |
| ALBNF | CICE4ColumnPhys | 1 | tile | surface albedo for near infrared diffuse |
| EVAPOUT | CICE4ColumnPhys | kg m-2 s-1 | tile | evaporation |
| SUBLIM | CICE4ColumnPhys | kg m-2 s-1 | tile | sublimation |
| SHOUT | CICE4ColumnPhys | W m-2 | tile | upward sensible heat flux |
| SHICE | CICE4ColumnPhys | W m-2 | tile | sea ice upward sensible heat flux |
| HLWUP | CICE4ColumnPhys | W m-2 | tile | surface outgoing longwave flux |
| HLWUPICE | CICE4ColumnPhys | W m-2 | tile | sea ice outgoing longwave flux |
| LWNDICE | CICE4ColumnPhys | W m-2 | tile | sea ice net downward longwave flux |
| LWNDSRF | CICE4ColumnPhys | W m-2 | tile | surface net downward longwave flux |
| SWNDICE | CICE4ColumnPhys | W m-2 | tile | sea ice net downward shortwave flux |
| SWNDSRF | CICE4ColumnPhys | W m-2 | tile | surface net downward shortwave flux |
| HLATN | CICE4ColumnPhys | W m-2 | tile | total latent energy flux |
| HLATICE | CICE4ColumnPhys | W m-2 | tile | sea ice latent energy flux |
| FSURF | CICE4ColumnPhys | W m-2 | tile | total surface heat flux over the whole tile |
| FSURFICE | CICE4ColumnPhys | W m-2 | tile | total surface heat flux over the ice tile |
| TST | CICE4ColumnPhys | K | tile | surface skin temperature |
| QST | CICE4ColumnPhys | kg kg-1 | tile | surface specific humidity |
| TH | CICE4ColumnPhys | K | tile | turbulence surface temperature |
| QH | CICE4ColumnPhys | kg kg-1 | tile | turbulence surface specific humidity |
| UH | CICE4ColumnPhys | m s-1 | tile | turbulence surface zonal velocity |
| VH | CICE4ColumnPhys | m s-1 | tile | turbulence surface meridional velocity |
| DELTS | CICE4ColumnPhys | K | tile | change of surface skin temperature |
| DELQS | CICE4ColumnPhys | kg kg-1 | tile | change of surface specific humidity |
| CHT | CICE4ColumnPhys | kg m-2 s-1 | tile | surface heat exchange coefficient |
| CMT | CICE4ColumnPhys | kg m-2 s-1 | tile | surface momentum exchange coefficient |
| CQT | CICE4ColumnPhys | kg m-2 s-1 | tile | surface moisture exchange coefficient |
| CNT | CICE4ColumnPhys | 1 | tile | neutral drag coefficient |
| RIT | CICE4ColumnPhys | 1 | tile | surface bulk richardson number |
| RET | CICE4ColumnPhys | 1 | tile | surface reynolds number |
| FRACI | CICE4ColumnPhys | 1 | tile | ice covered fraction of tile |
| FRACINEW | CICE4ColumnPhys | 1 | tile | ice covered fraction of tile after update |
| GUST | CICE4ColumnPhys | m s-1 | tile | gustiness |
| VENT | CICE4ColumnPhys | m s-1 | tile | surface ventilation velocity |
| Z0 | CICE4ColumnPhys | m | tile | surface roughness |
| Z0H | CICE4ColumnPhys | m | tile | surface roughness for heat |
| MOT2M | CICE4ColumnPhys | K | tile | temperature 2m wind from MO sfc |
| MOQ2M | CICE4ColumnPhys | kg kg-1 | tile | humidity 2m wind from MO sfc |
| MOU2M | CICE4ColumnPhys | m s-1 | tile | zonal 2m wind from MO sfc |
| MOV2M | CICE4ColumnPhys | m s-1 | tile | meridional 2m wind from MO sfc |
| MOT10M | CICE4ColumnPhys | K | tile | temperature 10m wind from MO sfc |
| MOQ10M | CICE4ColumnPhys | kg kg-1 | tile | humidity 10m wind from MO sfc |
| MOU10M | CICE4ColumnPhys | m s-1 | tile | zonal 10m wind from MO sfc |
| MOV10M | CICE4ColumnPhys | m s-1 | tile | meridional 10m wind from MO sfc |
| MOU50M | CICE4ColumnPhys | m s-1 | tile | zonal 50m wind from MO sfc |
| MOV50M | CICE4ColumnPhys | m s-1 | tile | meridional 50m wind from MO sfc |
| TAUXI | CICE4ColumnPhys | N m-2 | tile | eastward stress over ice |
| TAUYI | CICE4ColumnPhys | N m-2 | tile | northward stress over ice |
| PENUVR | CICE4ColumnPhys | W m-2 | tile | penetrative uvr direct flux through sea ice |
| PENUVF | CICE4ColumnPhys | W m-2 | tile | penetrative uvr diffuse flux through sea ice |
| PENPAR | CICE4ColumnPhys | W m-2 | tile | penetrative par direct flux through sea ice |
| PENPAF | CICE4ColumnPhys | W m-2 | tile | penetrative par diffuse flux through sea ice |
| TFREEZE | CICE4ColumnPhys | K | tile | freezing temperature for interface layer |
| LWDNSRF | CICE4ColumnPhys | W m-2 | tile | surface downward longwave flux |
| SWDNSRF | CICE4ColumnPhys | W m-2 | tile | surface downward shortwave flux |
| FRAZIL | CICE4ColumnPhys | m s-1 | tile | frazil ice growth |
| FRESH | CICE4ColumnPhys | kg m-2 s-1 | tile | fresh water flux to ocean |
| FSALT | CICE4ColumnPhys | kg m-2 s-1 | tile | salt flux to ocean |
| FHOCN | CICE4ColumnPhys | W m-2 | tile | net heat flux to ocean |
| PICE | CICE4ColumnPhys | Pa | tile | sea ice pressure loading |
| FSWTHRU | CICE4ColumnPhys | W m-2 | tile | SW flux thru ice to ocean |
| FSWABS | CICE4ColumnPhys | W m-2 | tile | SW flux absorbed by skin layer |
| CONGEL | CICE4ColumnPhys | m s-1 | tile | congelation ice growth |
| SNOICE | CICE4ColumnPhys | m s-1 | tile | snow ice formation |
| MELTT | CICE4ColumnPhys | m s-1 | tile | top ice melt |
| MELTB | CICE4ColumnPhys | m s-1 | tile | basal ice melt |
| MELTL | CICE4ColumnPhys | m s-1 | tile | lateral ice melt |
| MELTS | CICE4ColumnPhys | m s-1 | tile | snow melt |
| HICE | CICE4ColumnPhys | m | tile | grid cell mean ice thickness |
| HSNO | CICE4ColumnPhys | m | tile | grid cell mean snow thickness |
| ISTSFC | CICE4ColumnPhys | C | tile | snow or ice surface temperature |
| IAGE | CICE4ColumnPhys | years | tile | sea ice age |
| DAIDTT | CICE4ColumnPhys | % day-1 | tile | ice area tendency dueto thermodynamics |
| DVIDTT | CICE4ColumnPhys | cm day-1 | tile | ice volume tendency dueto thermodynamics |
| FBOT | CICE4ColumnPhys | W m-2 | tile | net downward heat flux from ice to ocean |
| USTARI | CICE4ColumnPhys | m s-1 | tile | ice ocean friction velocity |
| HICEUNT | CICE4ColumnPhys | m | tile | grid cell mean ice thickness untouched by run2 |
| SNOONICE | CICE4ColumnPhys | kg m-2 s-1 | tile | snow fall on top of ice |
| SIALB | CICE4ColumnPhys | 1 | tile | broad band sea ice albedo |
| GHTSKIN | CICE4ColumnPhys | W m-2 | tile | Ground heating for skin temp |
| FRZMLT | CICE4ColumnPhys | W m-2 | tile | freeze melt potential |
| evap_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | water evaporation flux |
| pr_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | surface rainfall rate into the sea ice portion of the grid cell |
| prsn_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | surface snowfall rate into the sea ice portion of the grid cell |
| grFrazil_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | frazil sea ice growth rate |
| grCongel_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | congelation sea ice growth rate |
| grLateral_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | lateral sea ice growth rate |
| snoToIce_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | snow ice formation rate |
| snomelt_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | snow melt rate |
| tmelt_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | rate of melt at upper surface of sea ice |
| bmelt_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | rate of melt at sea ice base |
| sfdsi_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | downward sea ice basal salt flux |
| hfsifrazil_CMIP5 | CICE4ColumnPhys | W m-2 | tile | heat flux into sea water due to frazil ice formation |
| ialb_CMIP5 | CICE4ColumnPhys | 1 | tile | bare sea ice albedo |
| rsdssi_CMIP5 | CICE4ColumnPhys | W m-2 | tile | surface downwelling shortwave flux in air |
| rsussi_CMIP5 | CICE4ColumnPhys | W m-2 | tile | surface upwelling shortwave flux in air |
| fsitherm_CMIP5 | CICE4ColumnPhys | kg m-2 s-1 | tile | water flux into sea water due to sea ice thermodynamics |
| FCONDTOP | CICE4ColumnPhys | W m-2 | tile | conductive heat flux at ice top surface |
| FCONDBOT | CICE4ColumnPhys | W m-2 | tile | conductive heat flux at ice bottom surface |
| NEWICEERG | CICE4ColumnPhys | W m-2 | tile | heat flux associated with new ice generation |
| SUBLIMFLX | CICE4ColumnPhys | W m-2 | tile | heat flux associated with sublimation of snow ice |
| FCONDBOTN | CICE4ColumnPhys | W m-2 | tile | conductive heat flux at ice bottom over ice categories |
| FCONDTOPN | CICE4ColumnPhys | W m-2 | tile | conductive heat flux at ice snow surface over ice categories |
| FSURFN | CICE4ColumnPhys | W m-2 | tile | net heat flux at ice snow surface over ice categories |
| SHICEN | CICE4ColumnPhys | W m-2 | tile | sea ice upward sensible heat flux over ice categories |
| HLWUPN | CICE4ColumnPhys | W m-2 | tile | outgoing longwave flux at ice snow surface over ice categories |
| LWNDSRFN | CICE4ColumnPhys | W m-2 | tile | net downward longwave flux at ice snow surface over ice categories |
| FSWSFCN | CICE4ColumnPhys | W m-2 | tile | SW absorbed at ice snow surface over ice categories |
| TSURFN | CICE4ColumnPhys | K | tile | ice snow surface temperature over ice categories |
| ALBIN | CICE4ColumnPhys | 1 | tile | ice surface albedo over ice categories |
| ALBSN | CICE4ColumnPhys | 1 | tile | snow surface albedo over ice categories |
| QSAT1 | CICE4ColumnPhys | kg kg-1 | tile | saturation specific humidity using geos formula |
| QSAT2 | CICE4ColumnPhys | kg kg-1 | tile | saturation specific humidity using bulk formula |
| TINZ | CICE4ColumnPhys | degC | tile | internal ice temperature over ice categories |
| UI | CICEDyna | m s-1 | xy | zonal velocity of surface seaice |
| VI | CICEDyna | m s-1 | xy | meridional velocity of surface seaice |
| VEL | CICEDyna | m s-1 | xy | ice drift speed |
| TAUXBOT | CICEDyna | N m-2 | xy | eastward stress at base of ice |
| TAUYBOT | CICEDyna | N m-2 | xy | northward stress at base of ice |
| TAUXOCNB | CICEDyna | N m-2 | xy | x stress at base of ice |
| TAUYOCNB | CICEDyna | N m-2 | xy | y stress at base of ice |
| STROCNXB | CICEDyna | N m-2 | xy | x stress at base of ice weighted by aiu |
| STROCNYB | CICEDyna | N m-2 | xy | y stress at base of ice weighted by aiu |
| FRACICE | CICEDyna | 1 | xy | fractional cover of seaice |
| STRENGTH | CICEDyna | N m-1 | xy | ice strength |
| DIVU | CICEDyna | s-1 | xy | strain rate I component velocity divergence |
| DIVUOCN | CICEDyna | s-1 | xy | strain rate I component ocean velocity divergence |
| FAKEDIV | CICEDyna | s-1 | xy | faked velocity divergence |
| TAUADIV | CICEDyna | N m-3 | xy | air ice stress divergence |
| TAU1DIV | CICEDyna | N m-3 | xy | air ice stress no aice scaling divergence |
| TAUODIV | CICEDyna | N m-3 | xy | ocean ice stress divergence |
| SHEAR | CICEDyna | s-1 | xy | strain rate II component |
| HICE | CICEDyna | m | xy | mean ice thickness of grid cell |
| HICE0 | CICEDyna | m | xy | mean ice thickness of grid cell covered by ice |
| HSNO | CICEDyna | m | xy | mean snow thickness of grid cell |
| HSNO0 | CICEDyna | m | xy | mean snow thickness of grid cell covered by ice |
| VICE0 | CICEDyna | m | xy | ice volume of grid cell before cleaup |
| VICE1 | CICEDyna | m | xy | ice volume of grid cell after cleaup |
| DRAFT | CICEDyna | m | xy | mean ice draft of grid cell |
| DRAFT0 | CICEDyna | m | xy | mean ice draft of grid cell covered by ice |
| AICE | CICEDyna | 1 | xy | ice concentration of grid cell |
| AICEU | CICEDyna | 1 | xy | ice concentration of grid cell Bgrid |
| DAIDTD | CICEDyna | % day-1 | xy | ice area tendency dueto dynamics |
| DVIDTD | CICEDyna | cm day-1 | xy | ice volume tendency dueto dynamics |
| DVIRDGDT | CICEDyna | cm day-1 | xy | rate of ice volume ridged |
| STRCORX | CICEDyna | N m-2 | xy | stress due to coriolis effect x direction |
| STRCORY | CICEDyna | N m-2 | xy | stress due to coriolis effect y direction |
| STRTLTX | CICEDyna | N m-2 | xy | stress due to sea surface slope x direction |
| STRTLTY | CICEDyna | N m-2 | xy | stress due to sea surface slope y direction |
| STRINTX | CICEDyna | N m-2 | xy | divergence of internal ice stress x direction |
| STRINTY | CICEDyna | N m-2 | xy | divergence of internal ice stress y direction |
| TAUXI | CICEDyna | N m-2 | xy | eastward stress on ice |
| TAUYI | CICEDyna | N m-2 | xy | northward stress on ice |
| TAUXISM | CICEDyna | N m-2 | xy | smoothed eastward stress on ice |
| TAUYISM | CICEDyna | N m-2 | xy | smoothed northward stress on ice |
| TAUXIB | CICEDyna | N m-2 | xy | x stress on ice Bgrid |
| TAUYIB | CICEDyna | N m-2 | xy | y stress on ice Bgrid |
| UOCN | CICEDyna | m s-1 | xy | water skin eastward velocity |
| VOCN | CICEDyna | m s-1 | xy | water skin northward velocity |
| SSH | CICEDyna | m | xy | sea surface height |
| SLV | CICEDyna | m | xy | sea level with ice loading |
| FROCEAN | CICEDyna | 1 | xy | open water fraction of grid cell |
| AREA | CICEDyna | m2 | xy | area of grid cell |
| TMASK | CICEDyna | 1 | xy | ocean mask for sea ice |
| ICEUMASK0 | CICEDyna | 1 | xy | ice extent mask at U cell at the beginning |
| ICEUMASK1 | CICEDyna | 1 | xy | ice extent mask at U cell at the end |
| UVEL0 | CICEDyna | m s-1 | xy | x velocity at U cell at the beginning |
| UVEL1 | CICEDyna | m s-1 | xy | x velocity at U cell at the end |
| VVEL0 | CICEDyna | m s-1 | xy | y velocity at U cell at the beginning |
| VVEL1 | CICEDyna | m s-1 | xy | y velocity at U cell at the end |
| ANGLET | CICEDyna | radians | xy | rotation angle on T cell center |
| ANGLEU | CICEDyna | radians | xy | rotation angle on U cell center |
| TRANSIX | CICEDyna | m3 s-1 | xy | x component of sea ice volume transport |
| TRANSIY | CICEDyna | m3 s-1 | xy | y component of sea ice volume transport |
| HICEUNT | CICEDyna | m | xy | grid cell mean ice thickness untouched by run |
| TRANSIMX | CICEDyna | kg s-1 | xy | x component of sea ice mass transport tri |
| TRANSIMY | CICEDyna | kg s-1 | xy | y component of sea ice mass transport tri |
| VOLICE0 | CICEDyna | m | xy | total ice volume before dynamics |
| VOLSNO0 | CICEDyna | m | xy | total snow volume before dynamics |
| VOLICE1 | CICEDyna | m | xy | total ice volume after dynamics |
| VOLSNO1 | CICEDyna | m | xy | total snow volume after dynamics |
| FRESH | CICEDyna | kg m-2 s-1 | xy | fresh water flux into ocean |
| FSALT | CICEDyna | kg m-2 s-1 | xy | salt flux into ocean |
| FHOCN | CICEDyna | W m-2 | xy | heat flux into ocean |
| SIG1 | CICEDyna | 1 | xy | normalized principal stress 1 |
| SIG2 | CICEDyna | 1 | xy | normalized principal stress 2 |
| AICEN | CICEDyna | 1 | xy | seaice area for each category |
| VICEN | CICEDyna | m | xy | seaice volume for each category |
| HIFLXE | CICEDyna | m3 s-1 | xy | ice volume transports across E cell edges |
| HIFLXN | CICEDyna | m3 s-1 | xy | ice volume transports across N cell edges |
| STRESSES0 | CICEDyna | N m-1 | xy | ice stress components at the beginning |
| STRESSES1 | CICEDyna | N m-1 | xy | ice stress components at the end |
| AICE_CMIP5 | CICEDyna | % | xy | sea ice area fraction |
| HICE_CMIP5 | CICEDyna | m | xy | sea ice thickness |
| HSNO_CMIP5 | CICEDyna | m | xy | surface snow thickness |
| FWM_CMIP5 | CICEDyna | kg m-2 | xy | frozen water mass |
| WIST_CMIP5 | CICEDyna | K | xy | weighted ice surface temperature |
| WTSNINT_CMIP5 | CICEDyna | K | xy | weighted temperature at interface between sea ice and snow |
| TRANSIX_CMIP5 | CICEDyna | kg s-1 | xy | x component of sea ice mass transport |
| TRANSIY_CMIP5 | CICEDyna | kg s-1 | xy | y component of sea ice mass transport |
| UI_CMIP5 | CICEDyna | m s-1 | xy | x component of sea ice velocity |
| VI_CMIP5 | CICEDyna | m s-1 | xy | y component of sea ice velocity |
| COEM | CO | kg m-2 s-1 | xy | CO Emission ENSEMBLE |
| COEMbbbo | CO | kg m-2 s-1 | xy | CO Emission (Boreal Biomass Burning) |
| COEMbbnb | CO | kg m-2 s-1 | xy | CO Emission (Non-Boreal Biomass Burning) |
| COEMffru | CO | kg m-2 s-1 | xy | CO Emission (Anthopogenic Emissions Northern Asia) |
| COEMffas | CO | kg m-2 s-1 | xy | CO Emission (Anthopogenic Emissions Southern Asia) |
| COEMffeu | CO | kg m-2 s-1 | xy | CO Emission (Anthopogenic Emissions Europe) |
| COEMffna | CO | kg m-2 s-1 | xy | CO Emission (Anthopogenic Emissions North America) |
| COEMbbae | CO | kg m-2 s-1 | xy | CO Emission (Asia and Europe Biomass Burning) |
| COEMbbna | CO | kg m-2 s-1 | xy | CO Emission (North America Biomass Burning) |
| COEMbbla | CO | kg m-2 s-1 | xy | CO Emission (Central and South America Biomass Burning) |
| COEMbbaf | CO | kg m-2 s-1 | xy | CO Emission (Africa Biomass Burning) |
| COEMbbgl | CO | kg m-2 s-1 | xy | CO Emission (Global Biomass Burning) |
| COEMnbas | CO | kg m-2 s-1 | xy | CO Emission (Asia Non-Biomass Burning) |
| COEMnbeu | CO | kg m-2 s-1 | xy | CO Emission (European Non-Biomass Burning) |
| COEMnbna | CO | kg m-2 s-1 | xy | CO Emission (North American Non-Biomass Burning) |
| COEMnbgl | CO | kg m-2 s-1 | xy | CO Emission (Global Non-Biomass Burning) |
| COPD | CO | kg m-2 s-1 | xy | CO Chemical Production ENSEMBLE |
| COPDbbbo | CO | kg m-2 s-1 | xy | CO Chemical Production (Boreal Biomass Burning) |
| COPDbbnb | CO | kg m-2 s-1 | xy | CO Chemical Production (Non-Boreal Biomass Burning) |
| COPDffru | CO | kg m-2 s-1 | xy | CO Chemical Production (Anthopogenic Emissions Northern Asia) |
| COPDffas | CO | kg m-2 s-1 | xy | CO Chemical Production (Anthopogenic Emissions Southern Asia) |
| COPDffeu | CO | kg m-2 s-1 | xy | CO Chemical Production (Anthopogenic Emissions Europe) |
| COPDffna | CO | kg m-2 s-1 | xy | CO Chemical Production (Anthopogenic Emissions North America) |
| COPDbbae | CO | kg m-2 s-1 | xy | CO Chemical Production (Asia and Europe Biomass Burning) |
| COPDbbna | CO | kg m-2 s-1 | xy | CO Chemical Production (North America Biomass Burning) |
| COPDbbla | CO | kg m-2 s-1 | xy | CO Chemical Production (Central and South America Biomass Burning) |
| COPDbbaf | CO | kg m-2 s-1 | xy | CO Chemical Production (Africa Biomass Burning) |
| COPDbbgl | CO | kg m-2 s-1 | xy | CO Chemical Production (Global Biomass Burning) |
| COPDnbas | CO | kg m-2 s-1 | xy | CO Chemical Production (Asia Non-Biomass Burning) |
| COPDnbeu | CO | kg m-2 s-1 | xy | CO Chemical Production (European Non-Biomass Burning) |
| COPDnbna | CO | kg m-2 s-1 | xy | CO Chemical Production (North American Non-Biomass Burning) |
| COPDnbgl | CO | kg m-2 s-1 | xy | CO Chemical Production (Global Non-Biomass Burning) |
| COLS | CO | kg m-2 s-1 | xy | CO Chemical Loss ENSEMBLE |
| COLSbbbo | CO | km m-2 s-1 | xy | CO Chemical Loss (Boreal Biomass Burning) |
| COLSbbnb | CO | km m-2 s-1 | xy | CO Chemical Loss (Non-Boreal Biomass Burning) |
| COLSffru | CO | km m-2 s-1 | xy | CO Chemical Loss (Anthopogenic Emissions Northern Asia) |
| COLSffas | CO | km m-2 s-1 | xy | CO Chemical Loss (Anthopogenic Emissions Southern Asia) |
| COLSffeu | CO | km m-2 s-1 | xy | CO Chemical Loss (Anthopogenic Emissions Europe) |
| COLSffna | CO | km m-2 s-1 | xy | CO Chemical Loss (Anthopogenic Emissions North America) |
| COLSbbae | CO | km m-2 s-1 | xy | CO Chemical Loss (Asia and Europe Biomass Burning) |
| COLSbbna | CO | km m-2 s-1 | xy | CO Chemical Loss (North America Biomass Burning) |
| COLSbbla | CO | km m-2 s-1 | xy | CO Chemical Loss (Central and South America Biomass Burning) |
| COLSbbaf | CO | km m-2 s-1 | xy | CO Chemical Loss (Africa Biomass Burning) |
| COLSbbgl | CO | km m-2 s-1 | xy | CO Chemical Loss (Global Biomass Burning) |
| COLSnbas | CO | kg m-2 s-1 | xy | CO Chemical Loss (Asia Non-Biomass Burning) |
| COLSnbeu | CO | kg m-2 s-1 | xy | CO Chemical Loss (European Non-Biomass Burning) |
| COLSnbna | CO | kg m-2 s-1 | xy | CO Chemical Loss (North American Non-Biomass Burning) |
| COLSnbgl | CO | kg m-2 s-1 | xy | CO Chemical Loss (Global Non-Biomass Burning) |
| COSC | CO | 1e-9 | xy | CO Surface Concentration in ppbv ENSEMBLE |
| COSCbbbo | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Boreal Biomass Burning) |
| COSCbbnb | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Non-Boreal Biomass Burning) |
| COSCffru | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Anthopogenic Emissions Northern Asia) |
| COSCffas | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Anthopogenic Emissions Southern Asia) |
| COSCffeu | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Anthopogenic Emissions Europe) |
| COSCffna | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Anthopogenic Emissions North America) |
| COSCbbae | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Asia and Europe Biomass Burning) |
| COSCbbna | CO | 1e-9 | xy | CO Surface Concentration in ppbv (North America Biomass Burning) |
| COSCbbla | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Central and South America Biomass Burning) |
| COSCbbaf | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Africa Biomass Burning) |
| COSCbbgl | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Global Biomass Burning) |
| COSCnbas | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Asia Non-Biomass Burning) |
| COSCnbeu | CO | 1e-9 | xy | CO Surface Concentration in ppbv (European Non-Biomass Burning) |
| COSCnbna | CO | 1e-9 | xy | CO Surface Concentration in ppbv (North American Non-Biomass Burning) |
| COSCnbgl | CO | 1e-9 | xy | CO Surface Concentration in ppbv (Global Non-Biomass Burning) |
| COCL | CO | kg m-2 | xy | CO Column Burden ENSEMBLE |
| COCLbbbo | CO | kg m-2 | xy | CO Column Burden (Boreal Biomass Burning) |
| COCLbbnb | CO | kg m-2 | xy | CO Column Burden (Non-Boreal Biomass Burning) |
| COCLffru | CO | kg m-2 | xy | CO Column Burden (Anthopogenic Emissions Northern Asia) |
| COCLffas | CO | kg m-2 | xy | CO Column Burden (Anthopogenic Emissions Southern Asia) |
| COCLffeu | CO | kg m-2 | xy | CO Column Burden (Anthopogenic Emissions Europe) |
| COCLffna | CO | kg m-2 | xy | CO Column Burden (Anthopogenic Emissions North America) |
| COCLbbae | CO | kg m-2 | xy | CO Column Burden (Asia and Europe Biomass Burning) |
| COCLbbna | CO | kg m-2 | xy | CO Column Burden (North America Biomass Burning) |
| COCLbbla | CO | kg m-2 | xy | CO Column Burden (Central and South America Biomass Burning) |
| COCLbbaf | CO | kg m-2 | xy | CO Column Burden (Africa Biomass Burning) |
| COCLbbgl | CO | kg m-2 | xy | CO Column Burden (Global Biomass Burning) |
| COCLnbas | CO | kg m-2 | xy | CO Column Burden (Asia Non-Biomass Burning) |
| COCLnbeu | CO | kg m-2 | xy | CO Column Burden (European Non-Biomass Burning) |
| COCLnbna | CO | kg m-2 | xy | CO Column Burden (North American Non-Biomass Burning) |
| COCLnbgl | CO | kg m-2 | xy | CO Column Burden (Global Non-Biomass Burning) |
| CO2 | CO2 | molmol | xyz | Carbon Dioxide |
| CO2NAMER | CO2 | molmol | xyz | North American Carbon Dioxide |
| CO2SAMER | CO2 | molmol | xyz | South American Carbon Dioxide |
| CO2AFRIC | CO2 | molmol | xyz | African Carbon Dioxide |
| CO2EM001 | CO2 | kg m-2 s-1 | xy | CO2 Emission Bin 001 |
| CO2EM002 | CO2 | kg m-2 s-1 | xy | CO2 Emission Bin 002 |
| CO2EM003 | CO2 | kg m-2 s-1 | xy | CO2 Emission Bin 003 |
| CO2EM004 | CO2 | kg m-2 s-1 | xy | CO2 Emission Bin 004 |
| CO2CL001 | CO2 | 1 | xy | CO2 Bulk Mixing Ratio (Column Massps) Bin 001 |
| CO2CL002 | CO2 | 1 | xy | CO2 Bulk Mixing Ratio (Column Massps) Bin 002 |
| CO2CL003 | CO2 | 1 | xy | CO2 Bulk Mixing Ratio (Column Massps) Bin 003 |
| CO2CL004 | CO2 | 1 | xy | CO2 Bulk Mixing Ratio (Column Massps) Bin 004 |
| CO2SC001 | CO2 | 1e-6 | xy | CO2 Surface Concentration Bin 001 |
| CO2SC002 | CO2 | 1e-6 | xy | CO2 Surface Concentration Bin 002 |
| CO2SC003 | CO2 | 1e-6 | xy | CO2 Surface Concentration Bin 003 |
| CO2SC004 | CO2 | 1e-6 | xy | CO2 Surface Concentration Bin 004 |
| CO2DRY001 | CO2 | molmol | xyz | Dry-air Molar Carbon Dioxide Bin 001 |
| CO2DRY002 | CO2 | molmol | xyz | Dry-air Molar Carbon Dioxide Bin 002 |
| CO2DRY003 | CO2 | molmol | xyz | Dry-air Molar Carbon Dioxide Bin 003 |
| CO2DRY004 | CO2 | molmol | xyz | Dry-air Molar Carbon Dioxide Bin 004 |
| EVAPOUT | Catch | kg m-2 s-1 | tile | evaporation |
| SUBLIM | Catch | kg m-2 s-1 | tile | sublimation |
| SHOUT | Catch | W m-2 | tile | upward sensible heat flux |
| RUNOFF | Catch | kg m-2 s-1 | tile | runoff flux |
| EVPINT | Catch | W m-2 | tile | interception loss energy flux |
| EVPSOI | Catch | W m-2 | tile | baresoil evap energy flux |
| EVPVEG | Catch | W m-2 | tile | transpiration energy flux |
| EVPICE | Catch | W m-2 | tile | snow ice evaporation energy flux |
| WAT10CM | Catch | kg m-2 | tile | soil moisture in Upper 10cm |
| WATSOI | Catch | kg m-2 | tile | totoal soil moisture |
| ICESOI | Catch | kg m-2 | tile | soil frozen water content |
| EVPSNO | Catch | W m-2 | tile | snowpack evaporation energy flux |
| BASEFLOW | Catch | kg m-2 s-1 | tile | baseflow flux |
| RUNSURF | Catch | kg m-2 s-1 | tile | overland runoff including throughflow |
| SMELT | Catch | kg m-2 s-1 | tile | snowmelt flux |
| HLWUP | Catch | W m-2 | tile | surface outgoing longwave flux |
| LWNDSRF | Catch | W m-2 | tile | surface net downward longwave flux |
| SWNDSRF | Catch | W m-2 | tile | surface net downward shortwave flux |
| HLATN | Catch | W m-2 | tile | total latent energy flux |
| QINFIL | Catch | kg m-2 s-1 | tile | rainwater infiltration flux |
| AR1 | Catch | 1 | tile | areal fraction saturated zone |
| AR2 | Catch | 1 | tile | areal fraction transpiration zone |
| RZEQ | Catch | kg m-2 | tile | root zone equilibrium moisture |
| GHFLX | Catch | W m-2 | tile | ground energy flux |
| TPSURF | Catch | K | tile | ave catchment temp incl snw |
| TPSNOW | Catch | K | tile | temperature top snow layer |
| TPUNST | Catch | K | tile | temperature unsaturated zone |
| TPSAT | Catch | K | tile | temperature saturated zone |
| TPWLT | Catch | K | tile | temperature wilted zone |
| ASNOW | Catch | 1 | tile | fractional area of land snowcover |
| SHSNOW | Catch | W m-2 | tile | downward heat flux into snow |
| AVETSNOW | Catch | K | tile | averaged snow temperature |
| FRSAT | Catch | 1 | tile | fractional area of saturated zone |
| FRUST | Catch | 1 | tile | fractional area of unsaturated zone |
| FRWLT | Catch | 1 | tile | fractional area of wilting zone |
| SNOWMASS | Catch | kg m-2 | tile | snow mass |
| SNOWDP | Catch | m | tile | snow depth in snow covered area |
| WET1 | Catch | 1 | tile | surface soil wetness |
| WET2 | Catch | 1 | tile | root zone soil wetness |
| WET3 | Catch | 1 | tile | ave prof soil moisture |
| WCSF | Catch | m3 m-3 | tile | water surface layer |
| WCRZ | Catch | m3 m-3 | tile | water root zone |
| WCPR | Catch | m3 m-3 | tile | water ave prof |
| TP1 | Catch | C | tile | soil temperatures layer 1 |
| TP2 | Catch | C | tile | soil temperatures layer 2 |
| TP3 | Catch | C | tile | soil temperatures layer 3 |
| TP4 | Catch | C | tile | soil temperatures layer 4 |
| TP5 | Catch | C | tile | soil temperatures layer 5 |
| TP6 | Catch | C | tile | soil temperatures layer 6 |
| EMIS | Catch | 1 | tile | surface emissivity |
| ALBVR | Catch | 1 | tile | surface albedo visible beam |
| ALBVF | Catch | 1 | tile | surface albedo visible diffuse |
| ALBNR | Catch | 1 | tile | surface albedo near infrared beam |
| ALBNF | Catch | 1 | tile | surface albedo near infrared diffuse |
| DELTS | Catch | K | tile | change surface skin temperature |
| DELQS | Catch | kg kg-1 | tile | change surface specific humidity |
| DELEVAP | Catch | kg m-2 s-1 | tile | change evaporation |
| DELSH | Catch | W m-2 | tile | change upward sensible energy flux |
| TST | Catch | K | tile | surface skin temperature |
| LST | Catch | K | tile | land surface skin temperature |
| QST | Catch | kg kg-1 | tile | surface specific humidity |
| TH | Catch | K | tile | turbulence surface skin temperature |
| QH | Catch | kg kg-1 | tile | turbulence surface skin specific hum |
| CHT | Catch | kg m-2 s-1 | tile | surface heat exchange coefficient |
| CMT | Catch | kg m-2 s-1 | tile | surface momentum exchange coefficient |
| CQT | Catch | kg m-2 s-1 | tile | surface moisture exchange coefficient |
| CNT | Catch | 1 | tile | neutral drag coefficient |
| RIT | Catch | 1 | tile | surface bulk richardson number |
| Z0 | Catch | m | tile | surface roughness |
| MOT2M | Catch | K | tile | temperature 2m wind from MO sfc |
| MOQ2M | Catch | kg kg-1 | tile | humidity 2m wind from MO sfc |
| MOU2M | Catch | m s-1 | tile | zonal 2m wind from MO sfc |
| MOV2M | Catch | m s-1 | tile | meridional 2m wind from MO sfc |
| MOT10M | Catch | K | tile | temperature 10m wind from MO sfc |
| MOQ10M | Catch | kg kg-1 | tile | humidity 10m wind from MO sfc |
| MOU10M | Catch | m s-1 | tile | zonal 10m wind from MO sfc |
| MOV10M | Catch | m s-1 | tile | meridional 10m wind from MO sfc |
| MOU50M | Catch | m s-1 | tile | zonal 50m wind from MO sfc |
| MOV50M | Catch | m s-1 | tile | meridional 50m wind from MO sfc |
| Z0H | Catch | m | tile | surface roughness for heat |
| D0 | Catch | m | tile | zero plane displacement height |
| GUST | Catch | m s-1 | tile | gustiness |
| VENT | Catch | m s-1 | tile | surface ventilation velocity |
| ACCUM | Catch | kg m-2 s-1 | tile | net ice accumulation rate |
| EVLAND | Catch | kg m-2 s-1 | tile | Evaporation land |
| PRLAND | Catch | kg m-2 s-1 | tile | Total precipitation land |
| SNOLAND | Catch | kg m-2 s-1 | tile | snowfall land |
| DRPARLAND | Catch | W m-2 | tile | surface downwelling par beam flux |
| DFPARLAND | Catch | W m-2 | tile | surface downwelling par diffuse flux |
| LHSNOW | Catch | W m-2 | tile | Latent heat flux snow |
| SWNETSNOW | Catch | W m-2 | tile | Net shortwave snow |
| LWUPSNOW | Catch | W m-2 | tile | Net longwave snow |
| LWDNSNOW | Catch | W m-2 | tile | Net longwave snow |
| TCSORIG | Catch | K | tile | Input tc for snow |
| TPSN1IN | Catch | K | tile | Input temp of top snow lev |
| TPSN1OUT | Catch | K | tile | Output temp of top snow lev |
| GHSNOW | Catch | W m-2 | tile | Ground heating snow |
| LHLAND | Catch | W m-2 | tile | Latent heat flux land |
| SHLAND | Catch | W m-2 | tile | Sensible heat flux land |
| SWLAND | Catch | W m-2 | tile | Net shortwave land |
| SWDOWNLAND | Catch | W m-2 | tile | Incident shortwave land |
| LWLAND | Catch | W m-2 | tile | Net longwave land |
| GHLAND | Catch | W m-2 | tile | Ground heating land |
| GHTSKIN | Catch | W m-2 | tile | Ground heating skin temp |
| SMLAND | Catch | kg m-2 s-1 | tile | Snowmelt flux land |
| TWLAND | Catch | kg m-2 | tile | Avail water storage land |
| TELAND | Catch | J m-2 | tile | Total energy storage land |
| TSLAND | Catch | kg m-2 | tile | Total snow storage land |
| DWLAND | Catch | kg m-2 s-1 | tile | rate of change of total land water |
| DHLAND | Catch | W m-2 | tile | rate of change of total land energy |
| SPLAND | Catch | W m-2 | tile | rate of spurious land energy source |
| SPWATR | Catch | kg m-2 s-1 | tile | rate of spurious land water source |
| SPSNOW | Catch | W m-2 | tile | rate of spurious snow energy |
| ITY | Catch | 1 | tile | vegetation type |
| RMELTDU001 | Catch | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 1 |
| RMELTDU002 | Catch | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 2 |
| RMELTDU003 | Catch | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 3 |
| RMELTDU004 | Catch | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 4 |
| RMELTDU005 | Catch | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 5 |
| RMELTBC001 | Catch | kg m-2 s-1 | tile | flushed out black carbon mass flux from the bottom layer bin 1 |
| RMELTBC002 | Catch | kg m-2 s-1 | tile | flushed out black carbon mass flux from the bottom layer bin 2 |
| RMELTOC001 | Catch | kg m-2 s-1 | tile | flushed out organic carbon mass flux from the bottom layer bin 1 |
| RMELTOC002 | Catch | kg m-2 s-1 | tile | flushed out organic carbon mass flux from the bottom layer bin 2 |
| EVAPOUT | CatchCN | kg m-2 s-1 | tile | evaporation |
| SUBLIM | CatchCN | kg m-2 s-1 | tile | sublimation |
| SHOUT | CatchCN | W m-2 | tile | upward sensible heat flux |
| RUNOFF | CatchCN | kg m-2 s-1 | tile | runoff flux |
| EVPINT | CatchCN | W m-2 | tile | interception loss energy flux |
| EVPSOI | CatchCN | W m-2 | tile | baresoil evap energy flux |
| EVPVEG | CatchCN | W m-2 | tile | transpiration energy flux |
| EVPICE | CatchCN | W m-2 | tile | snow ice evaporation energy flux |
| WAT10CM | CatchCN | kg m-2 | tile | soil moisture in Upper 10cm |
| WATSOI | CatchCN | kg m-2 | tile | totoal soil moisture |
| ICESOI | CatchCN | kg m-2 | tile | soil frozen water content |
| EVPSNO | CatchCN | W m-2 | tile | snowpack evaporation energy flux |
| BASEFLOW | CatchCN | kg m-2 s-1 | tile | baseflow flux |
| RUNSURF | CatchCN | kg m-2 s-1 | tile | overland runoff including throughflow |
| SMELT | CatchCN | kg m-2 s-1 | tile | snowmelt flux |
| HLWUP | CatchCN | W m-2 | tile | surface outgoing longwave flux |
| LWNDSRF | CatchCN | W m-2 | tile | surface net downward longwave flux |
| SWNDSRF | CatchCN | W m-2 | tile | surface net downward shortwave flux |
| HLATN | CatchCN | W m-2 | tile | total latent energy flux |
| QINFIL | CatchCN | kg m-2 s-1 | tile | rainwater infiltration flux |
| AR1 | CatchCN | 1 | tile | areal fraction saturated zone |
| AR2 | CatchCN | 1 | tile | areal fraction transpiration zone |
| RZEQ | CatchCN | kg m-2 | tile | root zone equilibrium moisture |
| GHFLX | CatchCN | W m-2 | tile | ground energy flux |
| TPSURF | CatchCN | K | tile | ave catchment temp incl snw |
| TPSNOW | CatchCN | K | tile | temperature top snow layer |
| TPUNST | CatchCN | K | tile | temperature unsaturated zone |
| TPSAT | CatchCN | K | tile | temperature saturated zone |
| TPWLT | CatchCN | K | tile | temperature wilted zone |
| ASNOW | CatchCN | 1 | tile | fractional area of land snowcover |
| SHSNOW | CatchCN | W m-2 | tile | downward heat flux into snow |
| AVETSNOW | CatchCN | K | tile | averaged snow temperature |
| FRSAT | CatchCN | 1 | tile | fractional area of saturated zone |
| FRUST | CatchCN | 1 | tile | fractional area of unsaturated zone |
| FRWLT | CatchCN | 1 | tile | fractional area of wilting zone |
| SNOWMASS | CatchCN | kg m-2 | tile | snow mass |
| SNOWDP | CatchCN | m | tile | snow depth in snow covered area |
| WET1 | CatchCN | 1 | tile | surface soil wetness |
| WET2 | CatchCN | 1 | tile | root zone soil wetness |
| WET3 | CatchCN | 1 | tile | ave prof soil moisture |
| WCSF | CatchCN | m3 m-3 | tile | water surface layer |
| WCRZ | CatchCN | m3 m-3 | tile | water root zone |
| WCPR | CatchCN | m3 m-3 | tile | water ave prof |
| TP1 | CatchCN | C | tile | soil temperatures layer 1 |
| TP2 | CatchCN | C | tile | soil temperatures layer 2 |
| TP3 | CatchCN | C | tile | soil temperatures layer 3 |
| TP4 | CatchCN | C | tile | soil temperatures layer 4 |
| TP5 | CatchCN | C | tile | soil temperatures layer 5 |
| TP6 | CatchCN | C | tile | soil temperatures layer 6 |
| EMIS | CatchCN | 1 | tile | surface emissivity |
| ALBVR | CatchCN | 1 | tile | surface albedo visible beam |
| ALBVF | CatchCN | 1 | tile | surface albedo visible diffuse |
| ALBNR | CatchCN | 1 | tile | surface albedo near infrared beam |
| ALBNF | CatchCN | 1 | tile | surface albedo near infrared diffuse |
| DELTS | CatchCN | K | tile | change surface skin temperature |
| DELQS | CatchCN | kg kg-1 | tile | change surface specific humidity |
| DELEVAP | CatchCN | kg m-2 s-1 | tile | change evaporation |
| DELSH | CatchCN | W m-2 | tile | change upward sensible energy flux |
| TST | CatchCN | K | tile | surface skin temperature |
| LST | CatchCN | K | tile | land surface skin temperature |
| QST | CatchCN | kg kg-1 | tile | surface specific humidity |
| TH | CatchCN | K | tile | turbulence surface skin temperature |
| QH | CatchCN | kg kg-1 | tile | turbulence surface skin specific hum |
| CHT | CatchCN | kg m-2 s-1 | tile | surface heat exchange coefficient |
| CMT | CatchCN | kg m-2 s-1 | tile | surface momentum exchange coefficient |
| CQT | CatchCN | kg m-2 s-1 | tile | surface moisture exchange coefficient |
| CNT | CatchCN | 1 | tile | neutral drag coefficient |
| RIT | CatchCN | 1 | tile | surface bulk richardson number |
| Z0 | CatchCN | m | tile | surface roughness |
| MOT2M | CatchCN | K | tile | temperature 2m wind from MO sfc |
| MOQ2M | CatchCN | kg kg-1 | tile | humidity 2m wind from MO sfc |
| MOU2M | CatchCN | m s-1 | tile | zonal 2m wind from MO sfc |
| MOV2M | CatchCN | m s-1 | tile | meridional 2m wind from MO sfc |
| MOT10M | CatchCN | K | tile | temperature 10m wind from MO sfc |
| MOQ10M | CatchCN | kg kg-1 | tile | humidity 10m wind from MO sfc |
| MOU10M | CatchCN | m s-1 | tile | zonal 10m wind from MO sfc |
| MOV10M | CatchCN | m s-1 | tile | meridional 10m wind from MO sfc |
| MOU50M | CatchCN | m s-1 | tile | zonal 50m wind from MO sfc |
| MOV50M | CatchCN | m s-1 | tile | meridional 50m wind from MO sfc |
| Z0H | CatchCN | m | tile | surface roughness for heat |
| D0 | CatchCN | m | tile | zero plane displacement height |
| GUST | CatchCN | m s-1 | tile | gustiness |
| VENT | CatchCN | m s-1 | tile | surface ventilation velocity |
| ACCUM | CatchCN | kg m-2 s-1 | tile | net ice accumulation rate |
| EVLAND | CatchCN | kg m-2 s-1 | tile | Evaporation land |
| PRLAND | CatchCN | kg m-2 s-1 | tile | Total precipitation land |
| SNOLAND | CatchCN | kg m-2 s-1 | tile | snowfall land |
| DRPARLAND | CatchCN | W m-2 | tile | surface downwelling par beam flux |
| DFPARLAND | CatchCN | W m-2 | tile | surface downwelling par diffuse flux |
| LHSNOW | CatchCN | W m-2 | tile | Latent heat flux snow |
| SWNETSNOW | CatchCN | W m-2 | tile | Net shortwave snow |
| LWUPSNOW | CatchCN | W m-2 | tile | Net longwave snow |
| LWDNSNOW | CatchCN | W m-2 | tile | Net longwave snow |
| TCSORIG | CatchCN | K | tile | Input tc for snow |
| TPSN1IN | CatchCN | K | tile | Input temp of top snow lev |
| TPSN1OUT | CatchCN | K | tile | Output temp of top snow lev |
| GHSNOW | CatchCN | W m-2 | tile | Ground heating snow |
| LHLAND | CatchCN | W m-2 | tile | Latent heat flux land |
| SHLAND | CatchCN | W m-2 | tile | Sensible heat flux land |
| SWLAND | CatchCN | W m-2 | tile | Net shortwave land |
| SWDOWNLAND | CatchCN | W m-2 | tile | Incident shortwave land |
| LWLAND | CatchCN | W m-2 | tile | Net longwave land |
| GHLAND | CatchCN | W m-2 | tile | Ground heating land |
| GHTSKIN | CatchCN | W m-2 | tile | Ground heating skin temp |
| SMLAND | CatchCN | kg m-2 s-1 | tile | Snowmelt flux land |
| TWLAND | CatchCN | kg m-2 | tile | Avail water storage land |
| TELAND | CatchCN | J m-2 | tile | Total energy storage land |
| TSLAND | CatchCN | kg m-2 | tile | Total snow storage land |
| DWLAND | CatchCN | kg m-2 s-1 | tile | rate of change of total land water |
| DHLAND | CatchCN | W m-2 | tile | rate of change of total land energy |
| SPLAND | CatchCN | W m-2 | tile | rate of spurious land energy source |
| SPWATR | CatchCN | kg m-2 s-1 | tile | rate of spurious land water source |
| SPSNOW | CatchCN | W m-2 | tile | rate of spurious snow energy |
| ITY | CatchCN | 1 | tile | vegetation type |
| CNLAI | CatchCN | 1 | tile | CN exposed leaf-area index |
| CNTLAI | CatchCN | 1 | tile | CN total leaf-area index |
| CNSAI | CatchCN | 1 | tile | CN exposed stem-area index |
| CNTOTC | CatchCN | kg m-2 | tile | CN total carbon |
| CNVEGC | CatchCN | kg m-2 | tile | CN total vegetation carbon |
| CNROOT | CatchCN | kg m-2 | tile | CN total root carbon |
| CNNPP | CatchCN | kg m-2 s-1 | tile | CN net primary production |
| CNGPP | CatchCN | kg m-2 s-1 | tile | CN gross primary production |
| CNSR | CatchCN | kg m-2 s-1 | tile | CN total soil respiration |
| CNNEE | CatchCN | kg m-2 s-1 | tile | CN net ecosystem exchange |
| CNXSMR | CatchCN | kg m-2 | tile | abstract C pool to meet excess MR demand |
| CNADD | CatchCN | kg m-2 s-1 | tile | CN added to maintain positive C |
| CNLOSS | CatchCN | kg m-2 s-1 | tile | CN carbon loss to fire |
| CNBURN | CatchCN | s-1 | tile | CN fractional area burn rate |
| PARABS | CatchCN | W m-2 | tile | absorbed PAR |
| PARINC | CatchCN | W m-2 | tile | incident PAR |
| SCSAT | CatchCN | m s-1 | tile | saturated stomatal conductance |
| SCUNS | CatchCN | m s-1 | tile | unstressed stomatal conductance |
| BTRANT | CatchCN | 1 | tile | transpiration coefficient |
| SIF | CatchCN | umol m-2 sm s-1 | tile | solar induced fluorescence |
| CNFSEL | CatchCN | days | tile | fire season length |
| RMELTDU001 | CatchCN | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 1 |
| RMELTDU002 | CatchCN | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 2 |
| RMELTDU003 | CatchCN | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 3 |
| RMELTDU004 | CatchCN | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 4 |
| RMELTDU005 | CatchCN | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 5 |
| RMELTBC001 | CatchCN | kg m-2 s-1 | tile | flushed out black carbon mass flux from the bottom layer bin 1 |
| RMELTBC002 | CatchCN | kg m-2 s-1 | tile | flushed out black carbon mass flux from the bottom layer bin 2 |
| RMELTOC001 | CatchCN | kg m-2 s-1 | tile | flushed out organic carbon mass flux from the bottom layer bin 1 |
| RMELTOC002 | CatchCN | kg m-2 s-1 | tile | flushed out organic carbon mass flux from the bottom layer bin 2 |
| CHEM_TRACERS | Chem | X |  | chemistry friendly tracers |
| CHEM_TRACERS | Chem | X |  | chemistry friendly tracers |
| CHEM_TRACERS | Chem | X |  | chemistry friendly tracers |
| AERO | Chem | kg kg-1 | xyz | aerosol mass mixing ratios |
| AERO_ACI | Chem | kg kg-1 | xyz | aerosol cloud interaction |
| AERO_DP | Chem | kg m-2 s-1 | xy | aerosol deposition |
| AERO_DP | Chem | kg m-2 s-1 | xy | aerosol deposition |
| AERO_DP | Chem | kg m-2 s-1 | xy | aerosol deposition |
| AERO_DP | Chem | kg m-2 s-1 | xy | aerosol deposition |
| AERO_DP | Chem | kg m-2 s-1 | xy | aerosol deposition |
| TRACERS | Chem | molmol | xyz | tracer volume mixing ratios |
| AERO | Chem | kg kg-1 | xyz | aerosol mass mixing ratios |
| AERO_DP | Chem | kg m-2 s-1 | xy | aerosol deposition |
| DUDP_DST1 | Chem | kg m-2 s-1 | xy | dust1 dry depostion |
| DUDP_DST2 | Chem | kg m-2 s-1 | xy | dust2 dry depostion |
| DUDP_DST3 | Chem | kg m-2 s-1 | xy | dust3 dry depostion |
| DUDP_DST4 | Chem | kg m-2 s-1 | xy | dust4 dry depostion |
| DUWT_DST1 | Chem | kg m-2 s-1 | xy | dust1 wet depostion |
| DUWT_DST2 | Chem | kg m-2 s-1 | xy | dust2 wet depostion |
| DUWT_DST3 | Chem | kg m-2 s-1 | xy | dust3 wet depostion |
| DUWT_DST4 | Chem | kg m-2 s-1 | xy | dust4 wet depostion |
| BCDP_BCPI | Chem | kg m-2 s-1 | xy | BCPI dry depostion |
| BCDP_BCPO | Chem | kg m-2 s-1 | xy | BCPO dry depostion |
| BCWT_BCPI | Chem | kg m-2 s-1 | xy | BCPI wet depostion |
| BCWT_BCPO | Chem | kg m-2 s-1 | xy | BCPO wet depostion |
| OCDP_OCPI | Chem | kg m-2 s-1 | xy | OCPI dry depostion |
| OCDP_OCPO | Chem | kg m-2 s-1 | xy | OCPO dry depostion |
| OCWT_OCPI | Chem | kg m-2 s-1 | xy | OCPI wet depostion |
| OCWT_OCPO | Chem | kg m-2 s-1 | xy | OCPO wet depostion |
| AERO_OCphobic | Chem | kg kg-1 | xyz | AERO OCphobic |
| AERO_OCphilic | Chem | kg kg-1 | xyz | AERO OCphilic |
| AERO_BCphobic | Chem | kg kg-1 | xyz | AERO BCphobic |
| AERO_BCphilic | Chem | kg kg-1 | xyz | AERO BCphilic |
| AERO_SO4 | Chem | kg kg-1 | xyz | AERO SO4 |
| AERO_du001 | Chem | kg kg-1 | xyz | AERO du001 |
| AERO_du002 | Chem | kg kg-1 | xyz | AERO du002 |
| AERO_du003 | Chem | kg kg-1 | xyz | AERO du003 |
| AERO_du004 | Chem | kg kg-1 | xyz | AERO du004 |
| AERO_du005 | Chem | kg kg-1 | xyz | AERO du005 |
| AERO_ss001 | Chem | kg kg-1 | xyz | AERO ss001 |
| AERO_ss002 | Chem | kg kg-1 | xyz | AERO ss002 |
| AERO_ss003 | Chem | kg kg-1 | xyz | AERO ss003 |
| AERO_ss004 | Chem | kg kg-1 | xyz | AERO ss004 |
| AERO_ss005 | Chem | kg kg-1 | xyz | AERO ss005 |
| OX | Chem | mol mol-1 | xyz | ozone volume mixing ratio |
| O3 | Chem | kg kg-1 | xyz | ozone mass mixing ratio |
| O3PPMV | Chem | ppmv | xyz | ozone volume mixing ratio in ppm |
| OX_TEND | Chem | mol mol-1 s-1 | xyz | tendency of odd oxygen mixing ratio due to chemistry |
| N2O | Chem | mol mol-1 | xyz | nitrous oxide volume mixing ratio |
| CFC11 | Chem | mol mol-1 | xyz | CFC11 (CCl3F) volume mixing ratio |
| CFC12 | Chem | mol mol-1 | xyz | CFC12 (CCl2F2) volume mixing ratio |
| HCFC22 | Chem | mol mol-1 | xyz | HCFC22 (CHClF2) volume mixing ratio |
| CH4 | Chem | mol mol-1 | xyz | methane volume mixing ratio |
| H2O_TEND | Chem | kg kg-1 s-1 | xyz | tendency of water vapor mixing ratio due to chemistry |
| AIRDENS | ChemEnv | kg m-3 | xyz | moist air density |
| AIRDENS_DRYP | ChemEnv | kg dry m-3 tot | xyz | partial dry air density |
| DELP | ChemEnv | Pa | xyz | pressure thickness |
| TPREC | ChemEnv | kg m-2 s-1 | xy | total precipitation |
| CN_PRCP | ChemEnv | kg m-2 s-1 | xy | Convective precipitation |
| NCN_PRCP | ChemEnv | kg m-2 s-1 | xy | Non-convective precipitation |
| AERO | DNA | kg kg-1 | xyz | aerosol mixing ratios |
| AERO_DP | DNA | kg m-2 s-1 | xy | aerosol deposition |
| DUMASS | DU | kg kg-1 | xyz | Dust Mass Mixing Ratio ENSEMBLE |
| DUMASS25 | DU | kg kg-1 | xyz | Dust Mass Mixing Ratio - PM 2.5 ENSEMBLE |
| DUCONC | DU | kg m-3 | xyz | Dust Mass Concentration ENSEMBLE |
| DUEXTCOEF | DU | m-1 | xyz | Dust Extinction Coefficient \[550 nm\] ENSEMBLE |
| DUSCACOEF | DU | m-1 | xyz | Dust Scattering Coefficient \[550 nm\] ENSEMBLE |
| DUEM001 | DU | kg m-2 s-1 | xy | Dust Emission Bin 001 ENSEMBLE |
| DUEM002 | DU | kg m-2 s-1 | xy | Dust Emission Bin 002 ENSEMBLE |
| DUEM003 | DU | kg m-2 s-1 | xy | Dust Emission Bin 003 ENSEMBLE |
| DUEM004 | DU | kg m-2 s-1 | xy | Dust Emission Bin 004 ENSEMBLE |
| DUEM005 | DU | kg m-2 s-1 | xy | Dust Emission Bin 005 ENSEMBLE |
| DUSD001 | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 001 ENSEMBLE |
| DUSD002 | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 002 ENSEMBLE |
| DUSD003 | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 003 ENSEMBLE |
| DUSD004 | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 004 ENSEMBLE |
| DUSD005 | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 005 ENSEMBLE |
| DUDP001 | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 001 ENSEMBLE |
| DUDP002 | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 002 ENSEMBLE |
| DUDP003 | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 003 ENSEMBLE |
| DUDP004 | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 004 ENSEMBLE |
| DUDP005 | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 005 ENSEMBLE |
| DUWT001 | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 001 ENSEMBLE |
| DUWT002 | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 002 ENSEMBLE |
| DUWT003 | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 003 ENSEMBLE |
| DUWT004 | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 004 ENSEMBLE |
| DUWT005 | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 005 ENSEMBLE |
| DUSV001 | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 001 ENSEMBLE |
| DUSV002 | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 002 ENSEMBLE |
| DUSV003 | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 003 ENSEMBLE |
| DUSV004 | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 004 ENSEMBLE |
| DUSV005 | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 005 ENSEMBLE |
| DUSMASS | DU | kg m-3 | xy | Dust Surface Mass Concentration ENSEMBLE |
| DUCMASS | DU | kg m-2 | xy | Dust Column Mass Density ENSEMBLE |
| DUEXTTAU | DU | 1 | xy | Dust Extinction AOT \[550 nm\] ENSEMBLE |
| DUSCATAU | DU | 1 | xy | Dust Scattering AOT \[550 nm\] ENSEMBLE |
| DUSMASS25 | DU | kg m-3 | xy | Dust Surface Mass Concentration - PM 2.5 ENSEMBLE |
| DUCMASS25 | DU | kg m-2 | xy | Dust Column Mass Density - PM 2.5 ENSEMBLE |
| DUEXTT25 | DU | 1 | xy | Dust Extinction AOT \[550 nm\] - PM 2.5 ENSEMBLE |
| DUSCAT25 | DU | 1 | xy | Dust Scattering AOT \[550 nm\] - PM 2.5 ENSEMBLE |
| DUAERIDX | DU | 1 | xy | Dust TOMS UV Aerosol Index ENSEMBLE |
| DUFLUXU | DU | kg m-1 s-1 | xy | Dust column u-wind mass flux ENSEMBLE |
| DUFLUXV | DU | kg m-1 s-1 | xy | Dust column v-wind mass flux ENSEMBLE |
| DUEXTTFM | DU | 1 | xy | Dust Extinction AOT \[550 nm\] - PM 1.0 um ENSEMBLE |
| DUSCATFM | DU | 1 | xy | Dust Scattering AOT \[550 nm\] - PM 1.0 um ENSEMBLE |
| DUANGSTR | DU | 1 | xy | Dust Angstrom parameter \[470-870 nm\] ENSEMBLE |
| DUMASSash | DU | kg kg-1 | xyz | Dust Mass Mixing Ratio ash |
| DUMASS25ash | DU | kg kg-1 | xyz | Dust Mass Mixing Ratio - PM 2.5 ash |
| DUCONCash | DU | kg m-3 | xyz | Dust Mass Concentration ash |
| DUEXTCOEFash | DU | m-1 | xyz | Dust Extinction Coefficient \[550 nm\] ash |
| DUSCACOEFash | DU | m-1 | xyz | Dust Scattering Coefficient \[550 nm\] ash |
| DUEM001ash | DU | kg m-2 s-1 | xy | Dust Emission Bin 001 ash |
| DUEM002ash | DU | kg m-2 s-1 | xy | Dust Emission Bin 002 ash |
| DUEM003ash | DU | kg m-2 s-1 | xy | Dust Emission Bin 003 ash |
| DUEM004ash | DU | kg m-2 s-1 | xy | Dust Emission Bin 004 ash |
| DUEM005ash | DU | kg m-2 s-1 | xy | Dust Emission Bin 005 ash |
| DUSD001ash | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 001 ash |
| DUSD002ash | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 002 ash |
| DUSD003ash | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 003 ash |
| DUSD004ash | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 004 ash |
| DUSD005ash | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 005 ash |
| DUDP001ash | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 001 ash |
| DUDP002ash | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 002 ash |
| DUDP003ash | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 003 ash |
| DUDP004ash | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 004 ash |
| DUDP005ash | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 005 ash |
| DUWT001ash | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 001 ash |
| DUWT002ash | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 002 ash |
| DUWT003ash | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 003 ash |
| DUWT004ash | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 004 ash |
| DUWT005ash | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 005 ash |
| DUSV001ash | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 001 ash |
| DUSV002ash | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 002 ash |
| DUSV003ash | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 003 ash |
| DUSV004ash | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 004 ash |
| DUSV005ash | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 005 ash |
| DUSMASSash | DU | kg m-3 | xy | Dust Surface Mass Concentration ash |
| DUCMASSash | DU | kg m-2 | xy | Dust Column Mass Density ash |
| DUEXTTAUash | DU | 1 | xy | Dust Extinction AOT \[550 nm\] ash |
| DUSCATAUash | DU | 1 | xy | Dust Scattering AOT \[550 nm\] ash |
| DUSMASS25ash | DU | kg m-3 | xy | Dust Surface Mass Concentration - PM 2.5 ash |
| DUCMASS25ash | DU | kg m-2 | xy | Dust Column Mass Density - PM 2.5 ash |
| DUEXTT25ash | DU | 1 | xy | Dust Extinction AOT \[550 nm\] - PM 2.5 ash |
| DUSCAT25ash | DU | 1 | xy | Dust Scattering AOT \[550 nm\] - PM 2.5 ash |
| DUAERIDXash | DU | 1 | xy | Dust TOMS UV Aerosol Index ash |
| DUFLUXUash | DU | kg m-1 s-1 | xy | Dust column u-wind mass flux ash |
| DUFLUXVash | DU | kg m-1 s-1 | xy | Dust column v-wind mass flux ash |
| DUEXTTFMash | DU | 1 | xy | Dust Extinction AOT \[550 nm\] - PM 1.0 um ash |
| DUSCATFMash | DU | 1 | xy | Dust Scattering AOT \[550 nm\] - PM 1.0 um ash |
| DUANGSTRash | DU | 1 | xy | Dust Angstrom parameter \[470-870 nm\] ash |
| PS | DataAtm | Pa | tile | surface pressure |
| PENUVR | DataAtm | W m-2 | tile | net downward penetrating direct UV flux |
| PENPAR | DataAtm | W m-2 | tile | net downward penetrating direct PAR flux |
| PENUVF | DataAtm | W m-2 | tile | net downward penetrating diffuse UV flux |
| PENPAF | DataAtm | W m-2 | tile | net downward penetrating diffuse PAR flux |
| TAUXW | DataAtm | N m-2 | tile | eastward stress over water |
| TAUYW | DataAtm | N m-2 | tile | northward stress over water |
| TAUXI | DataAtm | N m-2 | tile | eastward stress over ice |
| TAUYI | DataAtm | N m-2 | tile | northward stress over ice |
| TAUXO | DataAtm | N m-2 | tile | eastward stress on ocean |
| TAUYO | DataAtm | N m-2 | tile | northward stress on ocean |
| OUSTAR3 | DataAtm | m+3 s-3 | tile | ocean ustar cubed |
| UU | DataAtm | m s-1 | tile | 10m wind speed |
| SWN | DataAtm | W m-2 | tile | absorbed shortwave rad |
| LWN | DataAtm | W m-2 | tile | net longwave rad |
| SHF | DataAtm | W m-2 | tile | sensible heat flux |
| LHF | DataAtm | W m-2 | tile | latent heat flux |
| SMELT | DataAtm | W m-2 | tile | latent heat of snow melt |
| EVAP | DataAtm | kg m-2 s-1 | tile | evaporation |
| PRECIP | DataAtm | kg m-2 s-1 | tile | precipitation |
| SWNg | DataAtm | W m-2 | xy | absorbed shortwave rad |
| LWNg | DataAtm | W m-2 | xy | net longwave rad |
| SHFg | DataAtm | W m-2 | xy | sensible heat flux |
| LHFg | DataAtm | W m-2 | xy | latent heat flux |
| SMELTg | DataAtm | W m-2 | xy | latent heat of snow melt |
| EVAPg | DataAtm | kg m-2 s-1 | xy | evaporation |
| PRECIPg | DataAtm | kg m-2 s-1 | xy | precipitation |
| PSg | DataAtm | Pa | xy | sea level pressure |
| FSURF | DataAtm | W m-2 | tile | net surface heat flux |
| FRAZIL | DataAtm | m s-1 | tile | frazil ice growth |
| FRESH | DataAtm | kg m-2 s-1 | tile | fresh water flux to ocean |
| FSALT | DataAtm | kg m-2 s-1 | tile | salt flux to ocean |
| FHOCN | DataAtm | W m-2 | tile | actual ocean ice flux |
| FSWTHRU | DataAtm | W m-2 | tile | SW flux thru ice to ocean |
| FSWABS | DataAtm | W m-2 | tile | SW flux absorbed by skin layer |
| CONGEL | DataAtm | m s-1 | tile | congelation ice growth |
| SNOICE | DataAtm | m s-1 | tile | snow ice formation |
| MELTT | DataAtm | m s-1 | tile | top ice melt |
| MELTB | DataAtm | m s-1 | tile | basal ice melt |
| MELTL | DataAtm | m s-1 | tile | lateral ice melt |
| MELTS | DataAtm | m s-1 | tile | snow melt |
| HICE | DataAtm | m | tile | grid cell mean ice thickness |
| HSNO | DataAtm | m | tile | grid cell mean snow thickness |
| TSKINWCICE | DataAtm | K | tile | CICE water skin temperature |
| ISTSFC | DataAtm | C | tile | snow or ice surface temperature |
| IAGE | DataAtm | years | tile | sea ice age |
| SSKINW2 | DataAtm | psu | tile | sea skin layer salinity |
| DAIDTT | DataAtm | % day-1 | tile | ice area tendency dueto thermodynamics |
| DVIDTT | DataAtm | cm day-1 | tile | ice volume tendency dueto thermodynamics |
| FBOT | DataAtm | W m-2 | tile | net downward heat flux from ice to ocean |
| USTARI | DataAtm | m s-1 | tile | ice ocean friction velocity |
| TSKINWinc1 | DataAtm | K | tile | DTS for step 1 |
| TSKINWinc2 | DataAtm | K | tile | DTS for step 2 |
| TSKINWinc3 | DataAtm | K | tile | DTS for step 3 |
| TSKINWinctotal | DataAtm | K | tile | DTS for complete step |
| DISCHARGE | DataAtm | kg m-2 s-1 | tile | river discharge at ocean points |
| FWFLUX | DataAtm | kg m-2 s-1 | tile | fresh water flux weighted by fr |
| U10M | DataAtm | m s-1 | tile | 10-meter eastward wind |
| V10M | DataAtm | m s-1 | tile | 10-meter northward wind |
| DUDP | DataAtm | kg m-2 s-1 | tile | dry dust deposition clay |
| DUWT | DataAtm | kg m-2 s-1 | tile | wet dust deposition clay |
| DUSD | DataAtm | kg m-2 s-1 | tile | sed dust deposition clay |
| CCOVM | DataAtm | fraction (dimensionless) | tile | cloud cover |
| CDREM | DataAtm |  | tile | cloud droplet effective radius |
| RLWPM | DataAtm |  | tile | cloud liquid water path |
| CLDTCM | DataAtm |  | tile | cloud optical thickness |
| RH | DataAtm | percent | tile | relative humidity |
| OZ | DataAtm | Dobson units | tile | ozone thickness |
| WV | DataAtm | cm | tile | water vapor |
| DUDP_CLAYg | DataAtm | kg m-2 s-1 | xy | dry dust deposition clay |
| DUDP_SUMg | DataAtm | kg m-2 s-1 | xy | dry dust deposition sum |
| DUWT_CLAYg | DataAtm | kg m-2 s-1 | xy | wet dust deposition clay |
| DUWT_SUMg | DataAtm | kg m-2 s-1 | xy | wet dust deposition sum |
| DUSD_CLAYg | DataAtm | kg m-2 s-1 | xy | sed dust deposition clay |
| DUSD_SUMg | DataAtm | kg m-2 s-1 | xy | sed dust deposition sum |
| CCOVMg | DataAtm | fraction (dimensionless) | xy | cloud cover |
| CDREMg | DataAtm |  | xy | cloud droplet effective radius |
| CLDTCMg | DataAtm |  | xy | cloud optical thickness |
| RLWPMg | DataAtm |  | xy | cloud liquid waterh path |
| RHg | DataAtm | percent | xy | relative humidity |
| OZg | DataAtm | Dobson units | xy | ozone thickness |
| WVg | DataAtm | cm | xy | water vapor |
| CO2SC | DataAtm | 1e-6 | tile | atmospheric co2 (carbon tracker) |
| TAUA_suffix | DataAtm |  | tile | aerosol optical thickness |
| ASYMP_suffix | DataAtm |  | tile | asymmetry parameter |
| SSALB\_ | DataAtm |  | tile | single scattering albedo |
| TAUA_suffixg | DataAtm |  | xy | aerosol optical thickness |
| ASYMP_suffixg | DataAtm |  | xy | asymmetry parameter |
| SSALB_suffixg | DataAtm |  | xy | single scattering albedo |
| UW | DataSea | m s-1 | xy | zonal velocity of surface water |
| VW | DataSea | m s-1 | xy | meridional velocity of surface water |
| TW | DataSea | K | xy | foundation temperature for interface layer |
| SW | DataSea | PSU | xy | foundation salinity for interface layer |
| UI | DataSeaIce | m s-1 | xy | zonal velocity of surface seaice |
| VI | DataSeaIce | m s-1 | xy | meridional velocity of surface seaice |
| FRACICE | DataSeaIce | 1 | xy | fractional cover of seaice |
| FRACICE | DataSeaIce | 1 | xy | fractional cover of seaice |
| TAUYBOT | DataSeaIce | N m-2 | xy | northward stress at base of ice |
| HICE | DataSeaIce | m | xy | mean ice thickness of grid cell |
| HSNO | DataSeaIce | m | xy | mean snow thickness of grid cell |
| PLE | DatmoDyn | Pascals | xyz | Pressure at the edges |
| T | DatmoDyn | K | xyz | air temperature |
| U | DatmoDyn | ms | xyz | Zonal wind |
| V | DatmoDyn | ms | xyz | meridional wind |
| W | DatmoDyn | ms | xyz | meridional wind |
| Q | DatmoDyn | ms | xyz | meridional wind |
| OMEGA | DatmoDyn | Pas | xyz | pressure velocity |
| DIV | DatmoDyn | s-1 | xyz | divergence |
| LHOBS | DatmoDyn | W m-2 | xy | Obs. latent heat flux (surface) |
| SHOBS | DatmoDyn | W m-2 | xy | Obs. sensible heat flux (surface) |
| PCPOBS | DatmoDyn | mmd | xy | Obs. precipitation rate |
| TSAIROBS | DatmoDyn | K | xy | Obs. sfc(2m?) air temp. |
| TGSOILOBS | DatmoDyn | K | xy | Obs. Soil Temp. |
| PSFCOBS | DatmoDyn | \[PahPa\] | xy | Obs. Sfc. Pressure |
| TH | DatmoDyn | K | xyz | potential temperature |
| ZLE | DatmoDyn | m | xyz | Geop. height at the edges |
| QOBS | DatmoDyn | 1 | xyz | Obs. Spec. Humidity |
| TOBS | DatmoDyn | K | xyz | Obs. Temperature |
| TVATOBS | DatmoDyn | K s-1 | xyz | Obs. Temperature Tendency V adv |
| THATOBS | DatmoDyn | K s-1 | xyz | Obs. Temperature Tendency H adv |
| QVATOBS | DatmoDyn | K s-1 | xyz | Obs. Moisture Tendency V adv |
| QHATOBS | DatmoDyn | K s-1 | xyz | Obs. Moisture Tendency H adv |
| QTEST | DatmoDyn | 1 | xyz | test tracer |
| UE | DatmoDyn | m s-1 | xyz | Diagnosed Edge Winds |
| WWTG | DatmoDyn | m s-1 | xyz | weak T-gradient compensating W |
| WTOT | DatmoDyn | m s-1 | xyz | total vertical velocity |
| QLOBS | DatmoDyn | 1 | xyz | Obs. Cloud liquid |
| QIOBS | DatmoDyn | 1 | xyz | Obs. Cloud ice |
| PS | DatmoDyn | Pa | xy | Surface Pressure |
| TA | DatmoDyn | K | xy | Surface air temperature |
| SPEED | DatmoDyn | m s-1 | xy | Surface wind speed |
| DZ | DatmoDyn | m | xy | Surface layer height |
| QA | DatmoDyn | 1 | xy | Surface air spec humidity |
| QSKINOBS | DatmoDyn | 1 | xy | obs skin spec humidity whatever that means |
| TSKINOBS | DatmoDyn | K | xy | obs skin temperature |
| PHIS | DatmoDyn | K | xy | obs skin temperature |
| VARFLT | DatmoDyn | K | xy | obs skin temperature |
| DYNF_Q | DatmoDyn | kg kg-1 s-1 | xyz | dynamics forcing to convection for specific humidity |
| DYNF_T | DatmoDyn | K s-1 | xyz | dynamics forcing to convection for air temperature |
| DYNF_PLE | DatmoDyn | Pa s-1 | xyz | dynamics forcing to convection for pressure |
| DYNF_UA | DatmoDyn | m s-2 | xyz | dynamics forcing to convection for eastward wind Agrid |
| DYNF_VA | DatmoDyn | m s-2 | xyz | dynamics forcing to convection for norhtward wind Agrid |
| Q_N | DatmoDyn | kg kg-1 | xyz | spec humidity at begin of time step |
| QV_DYN_IN | DatmoDyn | kg kg-1 | xyz | spec humidity at begin of time step |
| T_DYN_IN | DatmoDyn | K | xyz | temperature at begin of time step |
| U_DYN_IN | DatmoDyn | m s-1 | xyz | u wind at begin of time step |
| V_DYN_IN | DatmoDyn | m s-1 | xyz | v wind at begin of time step |
| PLE_DYN_IN | DatmoDyn | Pa | xyz | edge pressure at begin of time step |
| PKE | DatmoDyn | Pa | xyz | edge pressure with k |
| PEANA | DatmoDyn | W m-2 | xy | total potential energy tendency due to analysis |
| PEPHY | DatmoDyn | W m-2 | xy | total potential energy tendency due to physics |
| DOXDTANAINT | DatmoDyn | kg m-2 s-1 | xy | vertically integrated ozone tendency due to analysis |
| DQVDTANAINT | DatmoDyn | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to analysis |
| DQLDTANAINT | DatmoDyn | kg m-2 s-1 | xy | vertically integrated liquid water tendency due to analysis |
| DQIDTANAINT | DatmoDyn | kg m-2 s-1 | xy | vertically integrated ice water tendency due to analysis |
| DTHVDTANAINT | DatmoDyn | K kg m-2 s-1 | xy | vertically integrated THV tendency due to analysis |
| DTHVDTPHYINT | DatmoDyn | K kg m-2 s-1 | xy | vertically integrated THV tendency due to physics |
| DQVDTDYNINT | DatmoDyn | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to dynamics |
| PV | DatmoDyn | m+2 kg-1 sec-1 | xyz | ertels isentropic potential vorticity |
| EPV | DatmoDyn | K m+2 kg-1 sec-1 | xyz | ertels potential vorticity |
| TROPP_BLENDED | DatmoDyn | Pa | xy | tropopause pressure based on blended estimate |
| S | DatmoDyn | J kg-1 | xyz | static energy |
| TV | DatmoDyn | K | xyz | air virtual temperature |
| PLK | DatmoDyn | J kg-1 | xyz | Exner quantity |
| PL | DatmoDyn | Pa | xyz | midlevel pressures |
| DQVDTDYN | DatmoDyn | kgkgsec | xyz | tendency of specific humidity due to dynamics |
| DQLLSDTDYN | DatmoDyn | kgkgsec | xyz | tendency of large scale cloud water due to dynamics |
| DQILSDTDYN | DatmoDyn | kgkgsec | xyz | tendency of large scale cloud ice due to dynamics |
| DQLCNDTDYN | DatmoDyn | kgkgsec | xyz | tendency of convective cloud water due to dynamics |
| DQICNDTDYN | DatmoDyn | kgkgsec | xyz | tendency of convective cloud ice due to dynamics |
| DCLLSDTDYN | DatmoDyn | fraction | xyz | tendency of large scale cloud fraction due to dynamics |
| DCLCNDTDYN | DatmoDyn | fraction | xyz | tendency of convective cloud fraction due to dynamics |
| DTDTDYN | DatmoDyn | K sec-1 | xyz | tendency of air temperature due to dynamics |
| HDQDTDYN | DatmoDyn | kgkgsec | xyz | horiz tendency of specific humidity due to dynamics |
| VDQDTDYN | DatmoDyn | kgkgsec | xyz | vertical tendency of specific humidity due to dynamics |
| HDTDTDYN | DatmoDyn | K sec-1 | xyz | horiz tendency of air temperature due to dynamics |
| HDTHDTDYN | DatmoDyn | K sec-1 | xyz | horiz tendency of air pot temp due to dynamics |
| VDTDTDYN | DatmoDyn | K sec-1 | xyz | vertical tendency of air temperature due to dynamics |
| VDTHDTDYN | DatmoDyn | K sec-1 | xyz | vertical tendency of air pot temp due to dynamics |
| DXC | DatmoDyn | m | xy | cgrid delta x |
| DYC | DatmoDyn | m | xy | cgrid delta y |
| AREA | DatmoDyn | m+2 | xy | agrid cell area |
| AK | DatmoDyn | 1 | z | hybrid sigma pressure a |
| BK | DatmoDyn | 1 | z | hybrid sigma pressure b |
| U_CGRID | DatmoDyn | m s-1 | xyz | eastward wind on C-Grid |
| V_CGRID | DatmoDyn | m s-1 | xyz | northward wind on C-Grid |
| U_DGRID | DatmoDyn | m s-1 | xyz | eastward wind on native D-Grid |
| V_DGRID | DatmoDyn | m s-1 | xyz | northward wind on native D-Grid |
| PT | DatmoDyn | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | DatmoDyn | Pa | xyz | air pressure |
| DELP | DatmoDyn | Pa | xyz | pressure thickness |
| AK | DynVec | Pa | z | hybrid sigma pressure a |
| BK | DynVec | 1 | z | hybrid sigma pressure b |
| U | DynVec | m s-1 | xyz | eastward wind |
| V | DynVec | m s-1 | xyz | northward wind |
| PT | DynVec | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | DynVec | Pa | xyz | air pressure |
| PKZ | DynVec | Pa\$^\kappa\$ | xyz | pressure to kappa |
| DZ | DynVec | m | xyz | height thickness |
| W | DynVec | m s-1 | xyz | vertical velocity |
| KE | FVdycore | J m-2 | xy | vertically integrated kinetic energy |
| TAVE | FVdycore | K | xy | vertically averaged dry temperature |
| UAVE | FVdycore | m sec-1 | xy | vertically averaged zonal wind |
| KEPHY | FVdycore | W m-2 | xy | vertically integrated kinetic energy tendency due to physics |
| PEPHY | FVdycore | W m-2 | xy | total potential energy tendency due to physics |
| TEPHY | FVdycore | W m-2 | xy | mountain work tendency due to physics |
| KEANA | FVdycore | W m-2 | xy | total kinetic energy tendency due to analysis |
| PEANA | FVdycore | W m-2 | xy | total potential energy tendency due to analysis |
| TEANA | FVdycore | W m-2 | xy | mountain work tendency due to analysis |
| KEHOT | FVdycore | W m-2 | xy | vertically integrated kinetic energy tendency due to HOT |
| KEDP | FVdycore | W m-2 | xy | vertically integrated kinetic energy tendency due to pressure change |
| KEADV | FVdycore | W m-2 | xy | vertically integrated kinetic energy tendency due to dynamics advection |
| KEPG | FVdycore | W m-2 | xy | vertically integrated kinetic energy tendency due to pressure gradient |
| KEDYN | FVdycore | W m-2 | xy | vertically integrated kinetic energy tendency due to dynamics |
| PEDYN | FVdycore | W m-2 | xy | vertically integrated potential energy tendency due to dynamics |
| TEDYN | FVdycore | W m-2 | xy | mountain work tendency due to dynamics |
| KECDCOR | FVdycore | W m-2 | xy | vertically integrated kinetic energy tendency due to cdcore |
| PECDCOR | FVdycore | W m-2 | xy | vertically integrated potential energy tendency due to cdcore |
| TECDCOR | FVdycore | W m-2 | xy | mountain work tendency due to cdcore |
| QFIXER | FVdycore | W m-2 | xy | vertically integrated potential energy tendency due to CONSV |
| KEREMAP | FVdycore | W m-2 | xy | vertically integrated kinetic energy tendency due to remap |
| PEREMAP | FVdycore | W m-2 | xy | vertically integrated potential energy tendency due to remap |
| TEREMAP | FVdycore | W m-2 | xy | mountain work tendency due to remap |
| KEGEN | FVdycore | W m-2 | xy | vertically integrated generation of kinetic energy |
| DKERESIN | FVdycore | W m-2 | xy | vertically integrated kinetic energy residual from inertial terms |
| DKERESPG | FVdycore | W m-2 | xy | vertically integrated kinetic energy residual from PG terms |
| DMDTANA | FVdycore | kg m-2 s-1 | xy | vertically integrated mass tendency due to analysis |
| DOXDTANAINT | FVdycore | kg m-2 s-1 | xy | vertically integrated ozone tendency due to analysis |
| DQVDTANAINT | FVdycore | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to analysis |
| DQLDTANAINT | FVdycore | kg m-2 s-1 | xy | vertically integrated liquid water tendency due to analysis |
| DQIDTANAINT | FVdycore | kg m-2 s-1 | xy | vertically integrated ice water tendency due to analysis |
| DMDTDYN | FVdycore | kg m-2 s-1 | xy | vertically integrated mass tendency due to dynamics |
| DOXDTDYNINT | FVdycore | kg m-2 s-1 | xy | vertically integrated ozone tendency due to dynamics |
| DTHVDTDYNINT | FVdycore | K kg m-2 s-1 | xy | vertically integrated THV tendency due to dynamics |
| DTHVDTREMAP | FVdycore | K kg m-2 s-1 | xy | vertically integrated THV tendency due to vertical remapping |
| DTHVDTCONSV | FVdycore | K kg m-2 s-1 | xy | vertically integrated THV tendency due to TE conservation |
| DTHVDTPHYINT | FVdycore | K kg m-2 s-1 | xy | vertically integrated THV tendency due to physics |
| DTHVDTANAINT | FVdycore | K kg m-2 s-1 | xy | vertically integrated THV tendency due to analysis |
| DQVDTDYNINT | FVdycore | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to dynamics |
| DQLDTDYNINT | FVdycore | kg m-2 s-1 | xy | vertically integrated liquid water tendency due to dynamics |
| DQIDTDYNINT | FVdycore | kg m-2 s-1 | xy | vertically integrated ice water tendency due to dynamics |
| CONVKE | FVdycore | W m-2 | xy | vertically integrated kinetic energy convergence |
| CONVTHV | FVdycore | W m-2 | xy | vertically integrated thetav convergence |
| CONVCPT | FVdycore | W m-2 | xy | vertically integrated enthalpy convergence |
| CONVPHI | FVdycore | W m-2 | xy | vertically integrated geopotential convergence |
| U | FVdycore | m s-1 | xyz | eastward wind |
| V | FVdycore | m s-1 | xyz | northward wind |
| T | FVdycore | K | xyz | air temperature |
| PL | FVdycore | Pa | xyz | mid level pressure |
| ZLE | FVdycore | m | xyz | edge heights |
| ZL | FVdycore | m | xyz | mid layer heights |
| S | FVdycore | m | xyz | mid layer dry static energy |
| PLE | FVdycore | Pa | xyz | edge pressure |
| TH | FVdycore | K | xyz | potential temperature |
| PLK | FVdycore | Pa\$^\kappa\$ | xyz | mid layer \$p^\kappa\$ |
| OMEGA | FVdycore | Pa s-1 | xyz | vertical pressure velocity |
| PTFX | FVdycore | K Pa m+2 s-1 | xyz | pressure weighted eastward potential temperature flux unremapped |
| PTFY | FVdycore | K Pa m+2 s-1 | xyz | pressure weighted northward potential temperature flux unremapped |
| MFX_UR | FVdycore | Pa m+2 s-1 | xyz | pressure weighted eastward wind unremapped |
| MFY_UR | FVdycore | Pa m+2 s-1 | xyz | pressure weighted northward wind unremapped |
| MFX | FVdycore | Pa m+2 s-1 | xyz | pressure weighted eastward wind |
| MFY | FVdycore | Pa m+2 s-1 | xyz | pressure weighted northward wind |
| MFZ | FVdycore | kg m-2 s-1 | xyz | vertical mass flux |
| MFX_A | FVdycore | Pa m+2 s-1 | xyz | zonal mass flux |
| MFY_A | FVdycore | Pa m+2 s-1 | xyz | meridional mass flux |
| PV | FVdycore | m+2 kg-1 s-1 | xyz | ertels isentropic potential vorticity |
| EPV | FVdycore | K m+2 kg-1 s-1 | xyz | ertels potential vorticity |
| Q | FVdycore | kg kg-1 | xyz | specific humidity |
| DUDTANA | FVdycore | m s-2 | xyz | tendency of eastward wind due to analysis |
| DVDTANA | FVdycore | m s-2 | xyz | tendency of northward wind due to analysis |
| DTDTANA | FVdycore | K s-1 | xyz | tendency of air temperature due to analysis |
| DDELPDTANA | FVdycore | K s-1 | xyz | tendency of pressure thickness due to analysis |
| DUDTDYN | FVdycore | m s-2 | xyz | tendency of eastward wind due to dynamics |
| DVDTDYN | FVdycore | m s-2 | xyz | tendency of northward wind due to dynamics |
| DTDTDYN | FVdycore | K s-1 | xyz | tendency of air temperature due to dynamics |
| DQVDTDYN | FVdycore | kg kg-1 s-1 | xyz | tendency of specific humidity due to dynamics |
| DQIDTDYN | FVdycore | kg kg-1 s-1 | xyz | tendency of ice water due to dynamics |
| DQLDTDYN | FVdycore | kg kg-1 s-1 | xyz | tendency of liquid water due to dynamics |
| DOXDTDYN | FVdycore | mol mol-1 s-1 | xyz | tendency of ozone due to dynamics |
| PREF | FVdycore | Pa | z | reference air pressure |
| AK | FVdycore | 1 | z | hybrid sigma pressure a |
| BK | FVdycore | 1 | z | hybrid sigma pressure b |
| PS | FVdycore | Pa | xy | surface pressure |
| TA | FVdycore | K | xy | surface air temperature |
| QA | FVdycore | kg kg-1 | xy | surface specific humidity |
| US | FVdycore | m s-1 | xy | surface eastward wind |
| VS | FVdycore | m s-1 | xy | surface northward wind |
| SPEED | FVdycore | m s-1 | xy | surface wind speed |
| DZ | FVdycore | m | xy | surface layer height |
| SLP | FVdycore | Pa | xy | sea level pressure |
| H1000 | FVdycore | m | xy | height at 1000 mb |
| TROPP_EPV | FVdycore | Pa | xy | tropopause pressure based on EPV estimate |
| TROPP_THERMAL | FVdycore | Pa | xy | tropopause pressure based on thermal estimate |
| TROPP_BLENDED | FVdycore | Pa | xy | tropopause pressure based on blended estimate |
| TROPT | FVdycore | K | xy | tropopause temperature using blended TROPP estimate |
| TROPQ | FVdycore | kg kg-1 | xy | tropopause specific humidity using blended TROPP estimate |
| DELP | FVdycore | Pa | xyz | pressure thickness |
| U_CGRID | FVdycore | m s-1 | xyz | eastward wind on C-Grid |
| V_CGRID | FVdycore | m s-1 | xyz | northward wind on C-Grid |
| U_DGRID | FVdycore | m s-1 | xyz | eastward wind on native D-Grid |
| V_DGRID | FVdycore | m s-1 | xyz | northward wind on native D-Grid |
| TV | FVdycore | K | xyz | air virtual temperature |
| THV | FVdycore | KPa\$^\kappa\$ | xyz | scaled virtual potential temperature |
| DDELPDTDYN | FVdycore | Pa s-1 | xyz | tendency of pressure thickness due to dynamics |
| UKE | FVdycore | J m-1 s-1 | xy | eastward flux of atmospheric kinetic energy |
| VKE | FVdycore | J m-1 s-1 | xy | northward flux of atmospheric kinetic energy |
| UCPT | FVdycore | J m-1 s-1 | xy | eastward flux of atmospheric enthalpy |
| VCPT | FVdycore | J m-1 s-1 | xy | northward flux of atmospheric enthalpy |
| UPHI | FVdycore | J m-1 s-1 | xy | eastward flux of atmospheric potential energy |
| VPHI | FVdycore | J m-1 s-1 | xy | northward flux of atmospheric potential energy |
| UQV | FVdycore | kg m-1 s-1 | xy | eastward flux of atmospheric water vapor |
| VQV | FVdycore | kg m-1 s-1 | xy | northward flux of atmospheric water vapor |
| UQL | FVdycore | kg m-1 s-1 | xy | eastward flux of atmospheric liquid water |
| VQL | FVdycore | kg m-1 s-1 | xy | northward flux of atmospheric liquid water |
| UQI | FVdycore | kg m-1 s-1 | xy | eastward flux of atmospheric ice |
| VQI | FVdycore | kg m-1 s-1 | xy | northward flux of atmospheric ice |
| DKE | FVdycore | W m-2 | xy | tendency of atmosphere kinetic energy content due to dynamics |
| DCPT | FVdycore | W m-2 | xy | tendency of atmosphere dry energy content due to dynamics |
| DPET | FVdycore | W m-2 | xy | tendency of atmosphere topographic potential energy due to dynamics |
| WRKT | FVdycore | W m-2 | xy | work done by atmosphere at top |
| DQV | FVdycore | kg m-2 s-1 | xy | tendency of atmosphere water vapor content due to dynamics |
| DQL | FVdycore | kg m-2 s-1 | xy | tendency of atmosphere liquid water content due to dynamics |
| DQI | FVdycore | kg m-2 s-1 | xy | tendency of atmosphere ice content due to dynamics |
| CNV | FVdycore | W m-2 | xy | generation of atmosphere kinetic energy content |
| U850 | FVdycore | m s-1 | xy | eastward wind at 850 hPa |
| U500 | FVdycore | m s-1 | xy | eastward wind at 500 hPa |
| U250 | FVdycore | m s-1 | xy | eastward wind at 250 hPa |
| V850 | FVdycore | m s-1 | xy | northward wind at 850 hPa |
| V500 | FVdycore | m s-1 | xy | northward wind at 500 hPa |
| V250 | FVdycore | m s-1 | xy | northward wind at 250 hPa |
| T850 | FVdycore | K | xy | air temperature at 850 hPa |
| T500 | FVdycore | K | xy | air temperature at 500 hPa |
| T250 | FVdycore | K | xy | air temperature at 250 hPa |
| Q850 | FVdycore | kg kg-1 | xy | specific humidity at 850 hPa |
| Q500 | FVdycore | kg kg-1 | xy | specific humidity at 500 hPa |
| Q250 | FVdycore | kg kg-1 | xy | specific humidity at 250 hPa |
| H850 | FVdycore | m | xy | height at 850 hPa |
| H500 | FVdycore | m | xy | height at 500 hPa |
| H250 | FVdycore | m | xy | height at 250 hPa |
| OMEGA500 | FVdycore | Pa s-1 | xy | omega at 500 hPa |
| U50M | FVdycore | m s-1 | xy | eastward wind at 50 meters |
| V50M | FVdycore | m s-1 | xy | northward wind at 50 meters |
| AREA | FVdycore | m+2 | xy | agrid cell area |
| PT | FVdycore | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | FVdycore | Pa | xyz | air pressure |
| KE | FVdycoreCubed\_ | J m-2 | xy | vertically integrated kinetic energy |
| TAVE | FVdycoreCubed\_ | K | xy | vertically averaged dry temperature |
| UAVE | FVdycoreCubed\_ | m sec-1 | xy | vertically averaged zonal wind |
| KEPHY | FVdycoreCubed\_ | W m-2 | xy | vertically integrated kinetic energy tendency due to physics |
| PEPHY | FVdycoreCubed\_ | W m-2 | xy | total potential energy tendency due to physics |
| TEPHY | FVdycoreCubed\_ | W m-2 | xy | mountain work tendency due to physics |
| KEANA | FVdycoreCubed\_ | W m-2 | xy | total kinetic energy tendency due to analysis |
| PEANA | FVdycoreCubed\_ | W m-2 | xy | total potential energy tendency due to analysis |
| TEANA | FVdycoreCubed\_ | W m-2 | xy | mountain work tendency due to analysis |
| KEHOT | FVdycoreCubed\_ | W m-2 | xy | vertically integrated kinetic energy tendency due to HOT |
| KEDP | FVdycoreCubed\_ | W m-2 | xy | vertically integrated kinetic energy tendency due to pressure change |
| KEADV | FVdycoreCubed\_ | W m-2 | xy | vertically integrated kinetic energy tendency due to dynamics advection |
| KEPG | FVdycoreCubed\_ | W m-2 | xy | vertically integrated kinetic energy tendency due to pressure gradient |
| KEDYN | FVdycoreCubed\_ | W m-2 | xy | vertically integrated kinetic energy tendency due to dynamics |
| PEDYN | FVdycoreCubed\_ | W m-2 | xy | vertically integrated potential energy tendency due to dynamics |
| TEDYN | FVdycoreCubed\_ | W m-2 | xy | mountain work tendency due to dynamics |
| KECDCOR | FVdycoreCubed\_ | W m-2 | xy | vertically integrated kinetic energy tendency due to cdcore |
| PECDCOR | FVdycoreCubed\_ | W m-2 | xy | vertically integrated potential energy tendency due to cdcore |
| TECDCOR | FVdycoreCubed\_ | W m-2 | xy | mountain work tendency due to cdcore |
| QFIXER | FVdycoreCubed\_ | W m-2 | xy | vertically integrated potential energy tendency due to CONSV |
| KEREMAP | FVdycoreCubed\_ | W m-2 | xy | vertically integrated kinetic energy tendency due to remap |
| PEREMAP | FVdycoreCubed\_ | W m-2 | xy | vertically integrated potential energy tendency due to remap |
| TEREMAP | FVdycoreCubed\_ | W m-2 | xy | mountain work tendency due to remap |
| KEGEN | FVdycoreCubed\_ | W m-2 | xy | vertically integrated generation of kinetic energy |
| DKERESIN | FVdycoreCubed\_ | W m-2 | xy | vertically integrated kinetic energy residual from inertial terms |
| DKERESPG | FVdycoreCubed\_ | W m-2 | xy | vertically integrated kinetic energy residual from PG terms |
| DMDTANA | FVdycoreCubed\_ | kg m-2 s-1 | xy | vertically integrated mass tendency due to analysis |
| DOXDTANAINT | FVdycoreCubed\_ | kg m-2 s-1 | xy | vertically integrated ozone tendency due to analysis |
| DQVDTANAINT | FVdycoreCubed\_ | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to analysis |
| DQLDTANAINT | FVdycoreCubed\_ | kg m-2 s-1 | xy | vertically integrated liquid water tendency due to analysis |
| DQIDTANAINT | FVdycoreCubed\_ | kg m-2 s-1 | xy | vertically integrated ice water tendency due to analysis |
| DMDTDYN | FVdycoreCubed\_ | kg m-2 s-1 | xy | vertically integrated mass tendency due to dynamics |
| DOXDTDYNINT | FVdycoreCubed\_ | kg m-2 s-1 | xy | vertically integrated ozone tendency due to dynamics |
| DTHVDTDYNINT | FVdycoreCubed\_ | K kg m-2 s-1 | xy | vertically integrated THV tendency due to dynamics |
| DTHVDTREMAP | FVdycoreCubed\_ | K kg m-2 s-1 | xy | vertically integrated THV tendency due to vertical remapping |
| DTHVDTCONSV | FVdycoreCubed\_ | K kg m-2 s-1 | xy | vertically integrated THV tendency due to TE conservation |
| DTHVDTPHYINT | FVdycoreCubed\_ | K kg m-2 s-1 | xy | vertically integrated THV tendency due to physics |
| DTHVDTANAINT | FVdycoreCubed\_ | K kg m-2 s-1 | xy | vertically integrated THV tendency due to analysis |
| DQVDTDYNINT | FVdycoreCubed\_ | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to dynamics |
| DQLDTDYNINT | FVdycoreCubed\_ | kg m-2 s-1 | xy | vertically integrated liquid water tendency due to dynamics |
| DQIDTDYNINT | FVdycoreCubed\_ | kg m-2 s-1 | xy | vertically integrated ice water tendency due to dynamics |
| CONVKE | FVdycoreCubed\_ | W m-2 | xy | vertically integrated kinetic energy convergence |
| CONVTHV | FVdycoreCubed\_ | W m-2 | xy | vertically integrated thetav convergence |
| CONVCPT | FVdycoreCubed\_ | W m-2 | xy | vertically integrated enthalpy convergence |
| CONVPHI | FVdycoreCubed\_ | W m-2 | xy | vertically integrated geopotential convergence |
| U | FVdycoreCubed\_ | m s-1 | xyz | eastward wind |
| V | FVdycoreCubed\_ | m s-1 | xyz | northward wind |
| T | FVdycoreCubed\_ | K | xyz | air temperature |
| PL | FVdycoreCubed\_ | Pa | xyz | mid level pressure |
| ZLE | FVdycoreCubed\_ | m | xyz | edge heights |
| ZL | FVdycoreCubed\_ | m | xyz | mid layer heights |
| S | FVdycoreCubed\_ | m | xyz | mid layer dry static energy |
| PLE | FVdycoreCubed\_ | Pa | xyz | edge pressure |
| TH | FVdycoreCubed\_ | K | xyz | potential temperature |
| PLK | FVdycoreCubed\_ | Pa\$^\kappa\$ | xyz | mid-layer p\$^\kappa\$ |
| PKE | FVdycoreCubed\_ | Pa\$^\kappa\$ | xyz | edge p\$^\kappa\$ |
| W | FVdycoreCubed\_ | m s-1 | xyz | vertical velocity |
| OMEGA | FVdycoreCubed\_ | Pa s-1 | xyz | vertical pressure velocity |
| CX | FVdycoreCubed\_ |  | xyz | eastward accumulated courant number |
| CY | FVdycoreCubed\_ |  | xyz | northward accumulated courant number |
| CU | FVdycoreCubed\_ |  | xyz | eastward accumulated courant number |
| CV | FVdycoreCubed\_ |  | xyz | northward accumulated courant number |
| MX | FVdycoreCubed\_ | Pa m+2 s-1 | xyz | pressure weighted accumulated eastward mass flux |
| MY | FVdycoreCubed\_ | Pa m+2 s-1 | xyz | pressure weighted accumulated northward mass flux |
| MFX | FVdycoreCubed\_ | Pa m+2 s-1 | xyz | pressure weighted accumulated eastward mass flux |
| MFY | FVdycoreCubed\_ | Pa m+2 s-1 | xyz | pressure weighted accumulated northward mass flux |
| MFZ | FVdycoreCubed\_ | kg m-2 s-1 | xyz | vertical mass flux |
| PV | FVdycoreCubed\_ | m+2 kg-1 s-1 | xyz | ertels isentropic potential vorticity |
| EPV | FVdycoreCubed\_ | K m+2 kg-1 s-1 | xyz | ertels potential vorticity |
| Q | FVdycoreCubed\_ | 1 | xyz | specific humidity |
| QC | FVdycoreCubed\_ | 1 | xyz | specific mass of condensate |
| DUDTANA | FVdycoreCubed\_ | mss | xyz | tendency of eastward wind due to analysis |
| DVDTANA | FVdycoreCubed\_ | mss | xyz | tendency of northward wind due to analysis |
| DTDTANA | FVdycoreCubed\_ | K s-1 | xyz | tendency of air temperature due to analysis |
| DDELPDTANA | FVdycoreCubed\_ | K s-1 | xyz | tendency of pressure thickness due to analysis |
| DUDTDYN | FVdycoreCubed\_ | mss | xyz | tendency of eastward wind due to dynamics |
| DVDTDYN | FVdycoreCubed\_ | mss | xyz | tendency of northward wind due to dynamics |
| DTDTDYN | FVdycoreCubed\_ | K s-1 | xyz | tendency of air temperature due to dynamics |
| DQVDTDYN | FVdycoreCubed\_ | kgkgs | xyz | tendency of specific humidity due to dynamics |
| DQIDTDYN | FVdycoreCubed\_ | kgkgs | xyz | tendency of ice water due to dynamics |
| DQLDTDYN | FVdycoreCubed\_ | kgkgs | xyz | tendency of liquid water due to dynamics |
| DOXDTDYN | FVdycoreCubed\_ | mol mol-1 s-1 | xyz | tendency of ozone due to dynamics |
| PREF | FVdycoreCubed\_ | Pa | z | reference air pressure |
| AK | FVdycoreCubed\_ | 1 | z | hybrid sigma pressure a |
| BK | FVdycoreCubed\_ | 1 | z | hybrid sigma pressure b |
| PHIS | FVdycoreCubed\_ | m | xy | surface height |
| PS | FVdycoreCubed\_ | Pa | xy | surface pressure |
| TA | FVdycoreCubed\_ | K | xy | surface air temperature |
| QA | FVdycoreCubed\_ | 1 | xy | surface specific humidity |
| US | FVdycoreCubed\_ | m s-1 | xy | surface eastward wind |
| VS | FVdycoreCubed\_ | m s-1 | xy | surface northward wind |
| SPEED | FVdycoreCubed\_ | m s-1 | xy | surface wind speed |
| DZ | FVdycoreCubed\_ | m | xy | surface layer height |
| SLP | FVdycoreCubed\_ | Pa | xy | sea level pressure |
| H1000 | FVdycoreCubed\_ | m | xy | height at 1000 mb |
| TROPP_EPV | FVdycoreCubed\_ | Pa | xy | tropopause pressure based on EPV estimate |
| TROPP_THERMAL | FVdycoreCubed\_ | Pa | xy | tropopause pressure based on thermal estimate |
| TROPP_BLENDED | FVdycoreCubed\_ | Pa | xy | tropopause pressure based on blended estimate |
| TROPT | FVdycoreCubed\_ | K | xy | tropopause temperature using blended TROPP estimate |
| TROPQ | FVdycoreCubed\_ | kgkg | xy | tropopause specific humidity using blended TROPP estimate |
| PLE0 | FVdycoreCubed\_ | Pa | xyz | pressure at layer edges before dynamics |
| PLE1 | FVdycoreCubed\_ | Pa | xyz | pressure at layer edges after dynamics |
| DELP | FVdycoreCubed\_ | Pa | xyz | pressure thickness |
| DELPTOP | FVdycoreCubed\_ | Pa | xy | pressure thickness at model top |
| U_AGRID | FVdycoreCubed\_ | m s-1 | xyz | eastward wind on A-Grid |
| V_AGRID | FVdycoreCubed\_ | m s-1 | xyz | northward wind on A-Grid |
| U_CGRID | FVdycoreCubed\_ | m s-1 | xyz | eastward wind on C-Grid |
| V_CGRID | FVdycoreCubed\_ | m s-1 | xyz | northward wind on C-Grid |
| U_DGRID | FVdycoreCubed\_ | m s-1 | xyz | eastward wind on native D-Grid |
| V_DGRID | FVdycoreCubed\_ | m s-1 | xyz | northward wind on native D-Grid |
| TV | FVdycoreCubed\_ | K | xyz | air virtual temperature |
| THV | FVdycoreCubed\_ | KPa\$^\kappa\$ | xyz | scaled virtual potential temperature |
| DPLEDTDYN | FVdycoreCubed\_ | Pa s-1 | xyz | tendency of edge pressure due to dynamics |
| DDELPDTDYN | FVdycoreCubed\_ | Pa s-1 | xyz | tendency of pressure thickness due to dynamics |
| UKE | FVdycoreCubed\_ | J m-1 s-1 | xy | eastward flux of atmospheric kinetic energy |
| VKE | FVdycoreCubed\_ | J m-1 s-1 | xy | northward flux of atmospheric kinetic energy |
| UCPT | FVdycoreCubed\_ | J m-1 s-1 | xy | eastward flux of atmospheric enthalpy |
| VCPT | FVdycoreCubed\_ | J m-1 s-1 | xy | northward flux of atmospheric enthalpy |
| UPHI | FVdycoreCubed\_ | J m-1 s-1 | xy | eastward flux of atmospheric potential energy |
| VPHI | FVdycoreCubed\_ | J m-1 s-1 | xy | northward flux of atmospheric potential energy |
| UQV | FVdycoreCubed\_ | kg m-1 s-1 | xy | eastward flux of atmospheric water vapor |
| VQV | FVdycoreCubed\_ | kg m-1 s-1 | xy | northward flux of atmospheric water vapor |
| UQL | FVdycoreCubed\_ | kg m-1 s-1 | xy | eastward flux of atmospheric liquid water |
| VQL | FVdycoreCubed\_ | kg m-1 s-1 | xy | northward flux of atmospheric liquid water |
| UQI | FVdycoreCubed\_ | kg m-1 s-1 | xy | eastward flux of atmospheric ice |
| VQI | FVdycoreCubed\_ | kg m-1 s-1 | xy | northward flux of atmospheric ice |
| DKE | FVdycoreCubed\_ | W m-2 | xy | tendency of atmosphere kinetic energy content due to dynamics |
| DCPT | FVdycoreCubed\_ | W m-2 | xy | tendency of atmosphere dry energy content due to dynamics |
| DPET | FVdycoreCubed\_ | W m-2 | xy | tendency of atmosphere topographic potential energy due to dynamics |
| WRKT | FVdycoreCubed\_ | W m-2 | xy | work done by atmosphere at top |
| DQV | FVdycoreCubed\_ | kg m-2 s-1 | xy | tendency of atmosphere water vapor content due to dynamics |
| DQL | FVdycoreCubed\_ | kg m-2 s-1 | xy | tendency of atmosphere liquid water content due to dynamics |
| DQI | FVdycoreCubed\_ | kg m-2 s-1 | xy | tendency of atmosphere ice content due to dynamics |
| CNV | FVdycoreCubed\_ | W m-2 | xy | generation of atmosphere kinetic energy content |
| UNKNOWN | FVdycoreCubed\_ | 1 | xy | UNKNOWN |
| UNKNOWN | FVdycoreCubed\_ | 1 | xyz | UNKNOWN |
| VORT | FVdycoreCubed\_ | s-1 | xyz | vorticity at mid layer heights |
| VORT850 | FVdycoreCubed\_ | s-1 | xy | vorticity at 850 hPa |
| VORT700 | FVdycoreCubed\_ | s-1 | xy | vorticity at 700 hPa |
| VORT500 | FVdycoreCubed\_ | s-1 | xy | vorticity at 500 hPa |
| VORT200 | FVdycoreCubed\_ | s-1 | xy | vorticity at 200 hPa |
| DIVG | FVdycoreCubed\_ | s-1 | xyz | divergence at mid layer heights |
| DIVG850 | FVdycoreCubed\_ | s-1 | xy | divergence at 850 hPa |
| DIVG700 | FVdycoreCubed\_ | s-1 | xy | divergence at 700 hPa |
| DIVG500 | FVdycoreCubed\_ | s-1 | xy | divergence at 500 hPa |
| DIVG200 | FVdycoreCubed\_ | s-1 | xy | divergence at 200 hPa |
| U850 | FVdycoreCubed\_ | m s-1 | xy | eastward wind at 850 hPa |
| U700 | FVdycoreCubed\_ | m s-1 | xy | eastward wind at 700 hPa |
| U500 | FVdycoreCubed\_ | m s-1 | xy | eastward wind at 500 hPa |
| U250 | FVdycoreCubed\_ | m s-1 | xy | eastward wind at 250 hPa |
| U200 | FVdycoreCubed\_ | m s-1 | xy | eastward wind at 200 hPa |
| UTOP | FVdycoreCubed\_ | m s-1 | xy | eastward wind at model top |
| V850 | FVdycoreCubed\_ | m s-1 | xy | northward wind at 850 hPa |
| V700 | FVdycoreCubed\_ | m s-1 | xy | northward wind at 700 hPa |
| V500 | FVdycoreCubed\_ | m s-1 | xy | northward wind at 500 hPa |
| V250 | FVdycoreCubed\_ | m s-1 | xy | northward wind at 250 hPa |
| V200 | FVdycoreCubed\_ | m s-1 | xy | northward wind at 200 hPa |
| VTOP | FVdycoreCubed\_ | m s-1 | xy | northward wind at model top |
| T850 | FVdycoreCubed\_ | K | xy | air temperature at 850 hPa |
| T700 | FVdycoreCubed\_ | K | xy | air temperature at 700 hPa |
| T500 | FVdycoreCubed\_ | K | xy | air temperature at 500 hPa |
| T300 | FVdycoreCubed\_ | K | xy | air temperature at 300 hPa |
| T250 | FVdycoreCubed\_ | K | xy | air temperature at 250 hPa |
| TTOP | FVdycoreCubed\_ | K | xy | air temperature at model top |
| Q850 | FVdycoreCubed\_ | kg kg-1 | xy | specific humidity at 850 hPa |
| Q500 | FVdycoreCubed\_ | kg kg-1 | xy | specific humidity at 500 hPa |
| Q250 | FVdycoreCubed\_ | kg kg-1 | xy | specific humidity at 250 hPa |
| Z700 | FVdycoreCubed\_ | m | xy | geopotential height at 700 hPa |
| Z500 | FVdycoreCubed\_ | m | xy | geopotential height at 500 hPa |
| Z300 | FVdycoreCubed\_ | m | xy | geopotential height at 300 hPa |
| H850 | FVdycoreCubed\_ | m | xy | height at 850 hPa |
| H700 | FVdycoreCubed\_ | m | xy | height at 700 hPa |
| H500 | FVdycoreCubed\_ | m | xy | height at 500 hPa |
| H300 | FVdycoreCubed\_ | m | xy | height at 300 hPa |
| H250 | FVdycoreCubed\_ | m | xy | height at 250 hPa |
| OMEGA850 | FVdycoreCubed\_ | Pa s-1 | xy | omega at 850 hPa |
| OMEGA700 | FVdycoreCubed\_ | Pa s-1 | xy | omega at 700 hPa |
| OMEGA500 | FVdycoreCubed\_ | Pa s-1 | xy | omega at 500 hPa |
| OMEGA200 | FVdycoreCubed\_ | Pa s-1 | xy | omega at 200 hPa |
| OMEGA10 | FVdycoreCubed\_ | Pa s-1 | xy | omega at 10 hPa |
| W850 | FVdycoreCubed\_ | m s-1 | xy | w at 850 hPa |
| W500 | FVdycoreCubed\_ | m s-1 | xy | w at 500 hPa |
| W200 | FVdycoreCubed\_ | m s-1 | xy | w at 200 hPa |
| W10 | FVdycoreCubed\_ | m s-1 | xy | w at 10 hPa |
| U50M | FVdycoreCubed\_ | m s-1 | xy | eastward wind at 50 meters |
| V50M | FVdycoreCubed\_ | m s-1 | xy | northward wind at 50 meters |
| DXC | FVdycoreCubed\_ | m | xy | cgrid delta x |
| DYC | FVdycoreCubed\_ | m | xy | cgrid delta y |
| AREA | FVdycoreCubed\_ | m+2 | xy | agrid cell area |
| PT | FVdycoreCubed\_ | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | FVdycoreCubed\_ | Pa | xyz | air pressure |
| LONS | FVdycoreCubed\_ | radians | xy | Center longitudes |
| LATS | FVdycoreCubed\_ | radians | xy | Center latitudes |
| DYNTIMER | FVdycoreCubed\_ | seconds | xy | timer in the dynamics |
| COMMTIMER | FVdycoreCubed\_ | seconds | xy | communication timer in the dynamics |
| PID | FVdycoreCubed\_ |  | xy | process id |
| QV_DYN_IN | FVdycoreCubed\_ | kg kg-1 | xyz | spec humidity at begin of time step |
| T_DYN_IN | FVdycoreCubed\_ | K | xyz | temperature at begin of time step |
| U_DYN_IN | FVdycoreCubed\_ | m s-1 | xyz | u wind at begin of time step |
| V_DYN_IN | FVdycoreCubed\_ | m s-1 | xyz | v wind at begin of time step |
| PLE_DYN_IN | FVdycoreCubed\_ | Pa | xyz | edge pressure at begin of time step |
| AODANA | GAAS | 1 | xy | Aerosol Optical Depth Analysis |
| AODINC | GAAS | 1 | xy | Aerosol Optical Depth Analysis Increment |
| DUANA | GAAS | kgkg | xyz | Dust Mixing Ratio Analysis |
| SSANA | GAAS | kgkg | xyz | Sea-salt Mixing Ratio Analysis |
| NIANA | GAAS | kgkg | xyz | Nitrate Mixing Ratio Analysis |
| SUANA | GAAS | kgkg | xyz | Sulfate Mixing Ratio Analysis |
| BCANA | GAAS | kgkg | xyz | Black Carbon Mixing Ratio Analysis |
| OCANA | GAAS | kgkg | xyz | Organic Carbon Mixing Ratio Analysis |
| DUINC | GAAS | kgkg | xyz | Dust Mixing Ratio Analysis Increments |
| SSINC | GAAS | kgkg | xyz | Sea-salt Mixing Ratio Analysis Increments |
| NIINC | GAAS | kgkg | xyz | Nitrate Mixing Ratio Analysis Increments |
| SUINC | GAAS | kgkg | xyz | Sulfate Mixing Ratio Analysis Increments |
| BCINC | GAAS | kgkg | xyz | Black Carbon Mixing Ratio Analysis Increments |
| OCINC | GAAS | kgkg | xyz | Organic Carbon Mixing Ratio Analysis Increments |
| O3PPMV | GEOSCHEMCHEM | ppmv | xyz | ozone volume mixing ratio in ppm |
| OX_TEND | GEOSCHEMCHEM | kg kg-1 s-1 | xyz | tendency of odd oxygen mixing ratio due to chemistry |
| H2O_TEND | GEOSCHEMCHEM | kg kg-1 s-1 | xyz | tendency of water vapor mixing ratio due to chemistry |
| GCCTO3 | GEOSCHEMCHEM | dobsons | xy | total ozone |
| GCCTTO3 | GEOSCHEMCHEM | dobsons | xy | total tropospheric ozone |
| OX | GEOSCHEMCHEM | mol mol-1 | xyz | ozone volume mixing ratio |
| O3 | GEOSCHEMCHEM | kg kg-1 | xyz | ozone mass mixing ratio |
| SOILNO_PULSE | GEOSCHEMCHEM | 1 | xy | soilnox pulse |
| LIGHTNING_TOTAL_FLASHRATE | GEOSCHEMCHEM | 1 min-1 km-2 | xy | lightning flashrate |
| LIGHTNING_INTRACLOUD_FLASHRATE | GEOSCHEMCHEM | 1 min-1 km-2 | xy | lightning intracloud flashrate |
| LIGHTNING_CLOUDGROUND_FLASHRATE | GEOSCHEMCHEM | 1 min-1 km-2 | xy | lightning cloudground flashrate |
| LIGHTNING_TRAD_TOP | GEOSCHEMCHEM | 1 | xy | lightning top traditional |
| LIGHTNING_NOCONV_TOP | GEOSCHEMCHEM | 1 | xy | lightning top noconvection |
| LIGHTNING_MERGED_TOP | GEOSCHEMCHEM | 1 | xy | lightning top overall |
| CHEMTOP | GEOSCHEMCHEM | 1 | xy | chemgrid top |
| CHEM_TROPP | GEOSCHEMCHEM | Pa | xy | chemistry tropopause |
| AIRMASS | GEOSCHEMCHEM | kg | xyz | mass of air |
| BOXHEIGHT | GEOSCHEMCHEM | m | xyz | grid box height |
| CONV_CLDTOP | GEOSCHEMCHEM | 1 | xy | convective cloud top |
| O3_MASS | GEOSCHEMCHEM | kg m-2 | xyz | O3 mass |
| OH_reactivity | GEOSCHEMCHEM | s-1 | xyz | total OH loss rate |
| PM25 | GEOSCHEMCHEM | ug m-3 | xyz | Particulate matter with diameter below 2.5 um RH 35 |
| PM25ni | GEOSCHEMCHEM | ug m-3 | xyz | Nitrate particulate matter with diameter below 2.5 um RH 35 |
| PM25su | GEOSCHEMCHEM | ug m-3 | xyz | Sulfate particulate matter with diameter below 2.5 um RH 35 |
| PM25ss | GEOSCHEMCHEM | ug m-3 | xyz | Seasalt particulate matter with diameter below 2.5 um RH 35 |
| PM25du | GEOSCHEMCHEM | ug m-3 | xyz | Dust particulate matter with diameter below 2.5 um RH 35 |
| PM25bc | GEOSCHEMCHEM | ug m-3 | xyz | Black carbon particulate matter with diameter below 2.5 um RH 35 |
| PM25oc | GEOSCHEMCHEM | ug m-3 | xyz | Organic carbon particulate matter with diameter below 2.5 um RH 35 |
| PM25soa | GEOSCHEMCHEM | ug m-3 | xyz | Secondary organic aerosol particulate matter with diameter below 2.5 um RH 35 |
| AOD550_CLOUD | GEOSCHEMCHEM | 1 | xy | cloud optical depth |
| AOD550_DUST | GEOSCHEMCHEM | 1 | xy | dust optical depth at 550nm |
| AOD550_SULFATE | GEOSCHEMCHEM | 1 | xy | sulfate optical depth at 550nm |
| AOD550_BC | GEOSCHEMCHEM | 1 | xy | black carbon optical depth at 550nm |
| AOD550_OC | GEOSCHEMCHEM | 1 | xy | organic carbon optical depth at 550nm |
| AOD550_SALA | GEOSCHEMCHEM | 1 | xy | accumulation mode sea salt optical depth at 550nm |
| AOD550_SALC | GEOSCHEMCHEM | 1 | xy | coarse mode sea salt optical depth at 550nm |
| AOD550_DST1 | GEOSCHEMCHEM | 1 | xy | dust bin1 optical depth at 550nm |
| AOD550_DST2 | GEOSCHEMCHEM | 1 | xy | dust bin2 optical depth at 550nm |
| AOD550_DST3 | GEOSCHEMCHEM | 1 | xy | dust bin3 optical depth at 550nm |
| AOD550_DST4 | GEOSCHEMCHEM | 1 | xy | dust bin4 optical depth at 550nm |
| AOD550_DST5 | GEOSCHEMCHEM | 1 | xy | dust bin5 optical depth at 550nm |
| AOD550_DST6 | GEOSCHEMCHEM | 1 | xy | dust bin6 optical depth at 550nm |
| AOD550_DST7 | GEOSCHEMCHEM | 1 | xy | dust bin7 optical depth at 550nm |
| NO2_TROPCOLUMN | GEOSCHEMCHEM | molec cm-2 | xy | NO2 tropospheric column |
| NO2_TOTCOLUMN | GEOSCHEMCHEM | molec cm-2 | xy | NO2 total column |
| NO2_PBL_FRAC | GEOSCHEMCHEM | 1 | xy | fraction surfaceNO2 vs total tropNO2 |
| NO2_sensitivity | GEOSCHEMCHEM | 1 | xyz | NO2 sensitivity |
| NO_sensitivity | GEOSCHEMCHEM | 1 | xyz | NO sensitivity |
| NOy | GEOSCHEMCHEM | mol mol-1 | xyz | reactive nitrogen = NO NO2 HNO3 HNO4 HONO 2xN2O5 PAN OrganicNitrates AerosolNitrates |
| Bry | GEOSCHEMCHEM | mol mol-1 | xyz | inorganic bromine = 2xBr2 Br BrO HOBr HBr BrNO2 BrNO3 BrCl IBr |
| DryDepRa2m | GEOSCHEMCHEM | s cm-1 | xy | 2 meter aerodynamic resistance |
| DryDepRa10m | GEOSCHEMCHEM | s cm-1 | xy | 10 meter aerodynamic resistance |
| MoninObukhov | GEOSCHEMCHEM | m | xy | Monin Obukhov length |
| CH4pseudoFlux | GEOSCHEMCHEM | kg m-2 s-1 | xy | CH4 pseudo flux to balance chemistry |
| KppError | GEOSCHEMCHEM | 1 | xyz | KPP error count per grid box |
| CH4_EMIS_RICE | GEOSCHEMCHEM | kg m-2 s-1 | xy | CH4 emis rice |
| CH4_EMIS_WETLAND | GEOSCHEMCHEM | kg m-2 s-1 | xy | CH4 emis wetland |
| GCC_AIRNUMDEN | GEOSCHEMCHEM | mol cm-3 | xyz | GEOSCHEMchem dry air density |
| GCC_AIRVOL | GEOSCHEMCHEM | km3 | xyz | GEOSCHEMchem box volume |
| LightningPotential | GEOSCHEMCHEM | 1 | xy | Lightning potential |
| AerSurfAreaDust | GEOSCHEMCHEM | cm2 cm-3 | xyz | Mineral dust surface area |
| AerSurfAreaStratLiquid | GEOSCHEMCHEM | cm2 cm-3 | xyz | Stratospheric liquid aerosol surface area |
| AerSurfAreaPolarStratCloud | GEOSCHEMCHEM | cm2 cm-3 | xyz | PSC cloud type surface area |
| AerNumDensityStratLiquid | GEOSCHEMCHEM | \# cm-3 | xyz | Stratospheric liquid aerosol number density |
| AerNumDensityStratParticulate | GEOSCHEMCHEM | \# cm-3 | xyz | PSC cloud type number density |
| O3concAfterChem | GEOSCHEMCHEM | molec cm-3 | xyz | Ozone number density after chemistry |
| RO2concAfterChem | GEOSCHEMCHEM | molec cm-3 | xyz | Peroxy radical number density ater chemistry |
| OHconcAfterChem | GEOSCHEMCHEM | molec cm-3 | xyz | OH number density after chemistry |
| NOx_tau | GEOSCHEMCHEM | s | xyz | NOx chemical lifetime against OH |
| NO2toNOx | GEOSCHEMCHEM | 1 | xyz | NO2toNOx ratio |
| FJX_EXTRAL_NLEVS | GEOSCHEMCHEM | 1 | xy | FAST-JX EXTRAL layers |
| FJX_EXTRAL_NITER | GEOSCHEMCHEM | 1 | xy | FAST-JX EXTRAL iterations |
| GCC_SUNCOS | GEOSCHEMCHEM | 1 | xy | SUNCOS |
| UNKNOWN | GEOSCHEMchem | kg m-2 s-1 | xy | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | kg m-2 s-1 | xyz | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | kg m-2 s-1 | xy | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | kg m-2 s-1 | xyz | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | kg m-2 s-1 | xy | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | kg m-2 s-1 | xyz | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | molec cm-2 s-1 | xy | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | cm s-1 | xy | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | mol mol-1 | xyz | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | mol mol-1 | xy | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | mol mol-1 | xy | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | 1.0e15 molec cm-2 | xy | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | 1.0e15 molec cm-2 | xy | UNKNOWN |
| AERO | GEOSCHEMchem | kg kg-1 | xyz | aerosol mass mixing ratios |
| AERO_DP | GEOSCHEMchem | kg m-2 s-1 | xy | aerosol deposition |
| DUDP_DST1 | GEOSCHEMchem | kg m-2 s-1 | xy | dust1 dry depostion |
| DUDP_DST2 | GEOSCHEMchem | kg m-2 s-1 | xy | dust2 dry depostion |
| DUDP_DST3 | GEOSCHEMchem | kg m-2 s-1 | xy | dust3 dry depostion |
| DUDP_DST4 | GEOSCHEMchem | kg m-2 s-1 | xy | dust4 dry depostion |
| DUWT_DST1 | GEOSCHEMchem | kg m-2 s-1 | xy | dust1 wet depostion |
| DUWT_DST2 | GEOSCHEMchem | kg m-2 s-1 | xy | dust2 wet depostion |
| DUWT_DST3 | GEOSCHEMchem | kg m-2 s-1 | xy | dust3 wet depostion |
| DUWT_DST4 | GEOSCHEMchem | kg m-2 s-1 | xy | dust4 wet depostion |
| BCDP_BCPI | GEOSCHEMchem | kg m-2 s-1 | xy | BCPI dry depostion |
| BCDP_BCPO | GEOSCHEMchem | kg m-2 s-1 | xy | BCPO dry depostion |
| BCWT_BCPI | GEOSCHEMchem | kg m-2 s-1 | xy | BCPI wet depostion |
| BCWT_BCPO | GEOSCHEMchem | kg m-2 s-1 | xy | BCPO wet depostion |
| OCDP_OCPI | GEOSCHEMchem | kg m-2 s-1 | xy | OCPI dry depostion |
| OCDP_OCPO | GEOSCHEMchem | kg m-2 s-1 | xy | OCPO dry depostion |
| OCWT_OCPI | GEOSCHEMchem | kg m-2 s-1 | xy | OCPI wet depostion |
| OCWT_OCPO | GEOSCHEMchem | kg m-2 s-1 | xy | OCPO wet depostion |
| AERO_OCphobic | GEOSCHEMchem | kg kg-1 | xyz | AERO OCphobic |
| AERO_OCphilic | GEOSCHEMchem | kg kg-1 | xyz | AERO OCphilic |
| AERO_BCphobic | GEOSCHEMchem | kg kg-1 | xyz | AERO BCphobic |
| AERO_BCphilic | GEOSCHEMchem | kg kg-1 | xyz | AERO BCphilic |
| AERO_SO4 | GEOSCHEMchem | kg kg-1 | xyz | AERO SO4 |
| AERO_du001 | GEOSCHEMchem | kg kg-1 | xyz | AERO du001 |
| AERO_du002 | GEOSCHEMchem | kg kg-1 | xyz | AERO du002 |
| AERO_du003 | GEOSCHEMchem | kg kg-1 | xyz | AERO du003 |
| AERO_du004 | GEOSCHEMchem | kg kg-1 | xyz | AERO du004 |
| AERO_du005 | GEOSCHEMchem | kg kg-1 | xyz | AERO du005 |
| AERO_ss001 | GEOSCHEMchem | kg kg-1 | xyz | AERO ss001 |
| AERO_ss002 | GEOSCHEMchem | kg kg-1 | xyz | AERO ss002 |
| AERO_ss003 | GEOSCHEMchem | kg kg-1 | xyz | AERO ss003 |
| AERO_ss004 | GEOSCHEMchem | kg kg-1 | xyz | AERO ss004 |
| AERO_ss005 | GEOSCHEMchem | kg kg-1 | xyz | AERO ss005 |
| N2O | GEOSCHEMchem | mol mol-1 | xyz | nitrous oxide volume mixing ratio |
| CFC11 | GEOSCHEMchem | mol mol-1 | xyz | CFC11 (CCl3F) volume mixing ratio |
| CFC12 | GEOSCHEMchem | mol mol-1 | xyz | CFC12 (CCl2F2) volume mixing ratio |
| HCFC22 | GEOSCHEMchem | mol mol-1 | xyz | HCFC22 (CHClF2) volume mixing ratio |
| CH4 | GEOSCHEMchem | mol mol-1 | xyz | methane volume mixing ratio |
| ANA_O3_INC | GEOSCHEMchem | kgkg | xyz | Applied ozone increment |
| UNKNOWN | GEOSCHEMchem | cm3 s-1 | xyz | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | s-1 | xyz | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | s-1 | xyz | UNKNOWN |
| UNKNOWN | GIGC_HistoryExports | UNKNOWN | xyz | UNKNOWN |
| UNKNOWN | GIGC_HistoryExports | UNKNOWN | xyz | UNKNOWN |
| UNKNOWN | GIGC_HistoryExports | UNKNOWN | xy | UNKNOWN |
| GMICHEMBCphobic | GMICHEM | kg kg-1 | xyz | prescribed hydrophobic black carbon from GMICHEM |
| GMICHEMBCphilic | GMICHEM | kg kg-1 | xyz | prescribed hydrophylic black carbon from GMICHEM |
| GMICHEMdu001 | GMICHEM | kg kg-1 | xyz | prescribed dust bin 1 from GMICHEM |
| GMICHEMdu002 | GMICHEM | kg kg-1 | xyz | prescribed dust bin 2 from GMICHEM |
| GMICHEMdu003 | GMICHEM | kg kg-1 | xyz | prescribed dust bin 3 from GMICHEM |
| GMICHEMdu004 | GMICHEM | kg kg-1 | xyz | prescribed dust bin 4 from GMICHEM |
| GMICHEMOCphobic | GMICHEM | kg kg-1 | xyz | prescribed hydrophobic organic carbon from GMICHEM |
| GMICHEMOCphilic | GMICHEM | kg kg-1 | xyz | prescribed hydrophylic organic carbon from GMICHEM |
| GMICHEMss001 | GMICHEM | kg kg-1 | xyz | prescribed sea salt bin 1 from GMICHEM |
| GMICHEMss003 | GMICHEM | kg kg-1 | xyz | prescribed sea salt bin 3 from GMICHEM |
| GMICHEMss004 | GMICHEM | kg kg-1 | xyz | prescribed sea salt bin 4 from GMICHEM |
| GMICHEMss005 | GMICHEM | kg kg-1 | xyz | prescribed sea salt bin 5 from GMICHEM |
| GMICHEMSO4 | GMICHEM | kg kg-1 | xyz | prescribed sulfate from GMICHEM |
| REFFICE | GMICHEM | cm | xyz | ice aerosol effective radius |
| REFFSTS | GMICHEM | cm | xyz | STS aerosol effective radius |
| VFALL | GMICHEM | cm s-1 | xyz | effective aerosol fall velocity |
| HO2PBLFLAG | GMICHEM | 0-1 | xyz | PBL flag for HO2 loss in aerosols |
| EMISOPSFC | GMICHEM | kg m-2 s-1 | xy | surface emission of isoprene |
| EMNOX | GMICHEM | kg m-2 s-1 | xy | surface emission of odd nitrogen |
| EMMONOT | GMICHEM | kg m-2 s-1 | xy | surface emission of monoterpenes |
| EMBIOCOMETH | GMICHEM | kg m-2 s-1 | xy | biogenic source of CO from oxidation of methanol |
| EMBIOCOMONOT | GMICHEM | kg m-2 s-1 | xy | biogenic source of CO from oxidation of monoterpenes |
| EMBIOPROPENE | GMICHEM | kg m-2 s-1 | xy | biogenic source of propene |
| EMSOILNOX | GMICHEM | kg m-2 s-1 | xy | soil source of odd nitrogen |
| EMSHIPHNO3 | GMICHEM | kg m-2 s-1 | xy | surface ship source of nitric acid |
| EMSHIPO3 | GMICHEM | kg m-2 s-1 | xy | surface ship source of ozone |
| EM_NO | GMICHEM | mol mol-1 s-1 | xyz | nitric oxide emissions |
| EM_CO | GMICHEM | mol mol-1 s-1 | xyz | carbon monoxide emissions |
| EM_MEK | GMICHEM | mol mol-1 s-1 | xyz | methyl ethyl ketone (C4H8O) emissions |
| EM_PRPE | GMICHEM | mol mol-1 s-1 | xyz | propene (C3H6) emissions |
| EM_C2H6 | GMICHEM | mol mol-1 s-1 | xyz | ethane emissions |
| EM_C3H8 | GMICHEM | mol mol-1 s-1 | xyz | propane emissions |
| EM_ALK4 | GMICHEM | mol mol-1 s-1 | xyz | C45 alkanes (C4H10) emissions |
| EM_ALD2 | GMICHEM | mol mol-1 s-1 | xyz | acetaldehyde (C2H4O) emissions |
| EM_CH2O | GMICHEM | mol mol-1 s-1 | xyz | formaldehyde emissions |
| EM_ACET | GMICHEM | mol mol-1 s-1 | xyz | acetone emissions |
| EM_CH4 | GMICHEM | mol mol-1 s-1 | xyz | methane emissions |
| EM_LGTNO | GMICHEM | mol mol-1 s-1 | xyz | NO emissions from lightning |
| SZAPHOT | GMICHEM | deg | xy | solar zenith angle for GMIchem photolysis |
| DUSTOD | GMICHEM | 1 | xyz | dust optical depth (400 nm) |
| DUSTSA | GMICHEM | cm+2 cm-3 | xyz | dust surface area |
| SO4OD | GMICHEM | 1 | xyz | sulfate optical depth (400 nm) |
| SO4HYGRO | GMICHEM | 1 | xyz | hygroscopic growth of sulfate |
| SO4SA | GMICHEM | cm+2 cm-3 | xyz | sulfate surface area |
| BCOD | GMICHEM | 1 | xyz | black carbon optical depth (400 nm) |
| BCHYGRO | GMICHEM | 1 | xyz | hygroscopic growth of black carbon |
| BCSA | GMICHEM | cm+2 cm-3 | xyz | black carbon surface area |
| OCOD | GMICHEM | 1 | xyz | organic carbon optical depth (400 nm) |
| OCHYGRO | GMICHEM | 1 | xyz | hygroscopic growth of organic carbon |
| OCSA | GMICHEM | cm+2 cm-3 | xyz | organic carbon surface area |
| SSAOD | GMICHEM | 1 | xyz | accumulated sea salt optical depth (400 nm) |
| SSAHYGRO | GMICHEM | 1 | xyz | hygroscopic growth of accumulated sea salt |
| SSASA | GMICHEM | cm+2 cm-3 | xyz | accumulated sea salt surface area |
| SSCOD | GMICHEM | 1 | xyz | coarse sea salt optical depth (400 nm) |
| SSCHYGRO | GMICHEM | 1 | xyz | hygroscopic growth of coarse sea salt |
| SSCSA | GMICHEM | cm+2 cm-3 | xyz | coarse sea salt surface area |
| O3 | GMICHEM | kg kg-1 | xyz | ozone mass mixing ratio |
| O3PPMV | GMICHEM | ppmv | xyz | ozone mass mixing ratio in ppm |
| OX_TEND | GMICHEM | kg kg-1 s-1 | xyz | tendency of odd oxygen mixing ratio due to chemistry |
| H2O_TEND | GMICHEM | kg kg-1 s-1 | xyz | tendency of water vapor mixing ratio due to chemistry |
| GMITO3 | GMICHEM | dobsons | xy | total ozone |
| GMITTO3 | GMICHEM | dobsons | xy | total tropospheric ozone |
| GMITROPP | GMICHEM | Pa | xy | tropopause pressure used in GMICHEM |
| AGCMTROPP | GMICHEM | Pa | xy | tropopause pressure imported into GMICHEM |
| GMIH2O | GMICHEM | mol mol-1 | xyz | gas phase water from GMICHEM |
| BOX_HEIGHT | GMICHEM | m | xyz | Height of GridBox |
| NATSAD | GMICHEM | cm+2 cm-3 | xyz | NAT surface area density |
| ICESAD | GMICHEM | cm+2 cm-3 | xyz | ice surface area density |
| LBSSAD | GMICHEM | cm+2 cm-3 | xyz | LBS surface area density |
| AIRMASS | GMICHEM | kg m-2 | xyz | mass of air in layer |
| AERO | GMIchem | kg kg-1 | xyz | aerosol mass mixing ratios |
| AERO_ACI | GMIchem | kg kg-1 | xyz | aerosol cloud interaction |
| AERO_DP | GMIchem | kg m-2 s-1 | xy | aerosol deposition |
| HNO3CONDsad | GMIchem | mixing_ratio | xyz | condensed phase hno3 |
| HNO3GASsad | GMIchem | mixing_ratio | xyz | gas phase-hno3 |
| jNO2val | GMIchem | s^-1 | xy | photolysis rate constants for NO |
| surfEmissForChem | GMIchem | kg m-2 s-1 | xy | surface emission for chemistry |
| gmiSAD | GMIchem | cm^2cm^3 | xyz | surface area densities |
| gmiQJ | GMIchem | cm3 s-1 | xyz | photolysis rate constants |
| gmiQQJ | GMIchem | cm-3 s-1 | xyz | photolysis reaction rates |
| gmiQK | GMIchem | 2-3body_varies | xyz | thermal rate constants |
| gmiQQK | GMIchem | cm-3 s-1 | xyz | thermal reaction rates |
| gmiERADIUS | GMIchem | cm | xyz | Aerosol Dust Radii |
| gmiTAREA | GMIchem | cm^2cm^3 | xyz | surface area aerosol dust |
| OVP10_NO2 | GMIchem | mol mol-1 | xyz | Nitrogen dioxide 10am local |
| OVP14_NO2 | GMIchem | mol mol-1 | xyz | Nitrogen dioxide 2pm local |
| OVP10_CH2O | GMIchem | mol mol-1 | xyz | Formaldehyde 10am local |
| OVP14_CH2O | GMIchem | mol mol-1 | xyz | Formaldehyde 2pm local |
| OVP10_CO | GMIchem | mol mol-1 | xyz | Carbon monoxide 10am local |
| OVP14_CO | GMIchem | mol mol-1 | xyz | Carbon monoxide 2pm local |
| OVP10_OX | GMIchem | mol mol-1 | xyz | Ozone 10am local |
| OVP14_OX | GMIchem | mol mol-1 | xyz | Ozone 2pm local |
| OVP10_CH4 | GMIchem | mol mol-1 | xyz | Methane 10am local |
| OVP14_CH4 | GMIchem | mol mol-1 | xyz | Methane 2pm local |
| OVP14_BrO | GMIchem | mol mol-1 | xyz | Bromine monoxide 2pm local |
| OVP14_PAN | GMIchem | mol mol-1 | xyz | Peroxyacetyl nitrate 2pm local |
| OVP14_ISOP | GMIchem | mol mol-1 | xyz | Isoprene 2pm local |
| OVP14_MOH | GMIchem | mol mol-1 | xyz | Methanol 2pm local |
| OVP14_HCOOH | GMIchem | mol mol-1 | xyz | Formic Acid 2pm local |
| OVP14_N2O | GMIchem | mol mol-1 | xyz | Nitrous oxide 2pm local |
| OVP14_HCl | GMIchem | mol mol-1 | xyz | Hydrochloric acid 2pm local |
| OVP14_HNO3 | GMIchem | mol mol-1 | xyz | Nitric acid 2pm local |
| OVP14_ClO | GMIchem | mol mol-1 | xyz | Chlorine monoxide radical 2pm local |
| OVP14_CH3Cl | GMIchem | mol mol-1 | xyz | Methyl chloride 2pm local |
| OVP10_NO | GMIchem | mol mol-1 | xyz | Nitric oxide 10am local |
| OVP14_NO | GMIchem | mol mol-1 | xyz | Nitric oxide 2pm local |
| OVP14_HOCl | GMIchem | mol mol-1 | xyz | Hypochlorous acid 2pm local |
| OVP14_ClONO2 | GMIchem | mol mol-1 | xyz | Chlorine nitrate 2pm local |
| OVP14_Cl2O2 | GMIchem | mol mol-1 | xyz | Chlorine peroxide 2pm local |
| OVP14_Cl | GMIchem | mol mol-1 | xyz | Ground state atomic chlorine 2pm local |
| OVP14_Cl2 | GMIchem | mol mol-1 | xyz | Molecular chlorine 2pm local |
| OVP14_OClO | GMIchem | mol mol-1 | xyz | Symmetrical chlorine dioxide 2pm local |
| OVP14_BrCl | GMIchem | mol mol-1 | xyz | Bromine chloride 2pm local |
| OVP14_Br | GMIchem | mol mol-1 | xyz | Ground state atomic bromine 2pm local |
| OVP14_BrONO2 | GMIchem | mol mol-1 | xyz | Bromine nitrate 2pm local |
| OVP14_HBr | GMIchem | mol mol-1 | xyz | Hydrogen bromide 2pm local |
| OVP14_HOBr | GMIchem | mol mol-1 | xyz | Hypobromous acid 2pm local |
| OVP14_HNO3COND | GMIchem | mol mol-1 | xyz | Condensed nitric acid 2pm local |
| OVP14_OH | GMIchem | mol mol-1 | xyz | Hydroxyl radical 2pm local |
| OVP14_HO2 | GMIchem | mol mol-1 | xyz | Perhydroxyl radical 2pm local |
| OVP14_R4N2 | GMIchem | mol mol-1 | xyz | C4-C5 alkylnitrates (C4H9O3N) 2pm local |
| OVP10_EM_LGTNO | GMIchem | mol mol-1 s-1 | xyz | NO emissions from lightning 10am local |
| OVP14_EM_LGTNO | GMIchem | mol mol-1 s-1 | xyz | NO emissions from lightning 2pm local |
| AERO | GOCART | kg kg-1 | xyz | aerosol mass mixing ratios |
| AERO_ACI | GOCART | kg kg-1 | xyz | aerosol cloud interaction |
| AERO_DP | GOCART | kg m-2 s-1 | xy | aerosol deposition |
| RH2 | GOCART | 1 | xyz | relative humidity after moist |
| DELP | GOCART | Pa | xyz | pressure thickness |
| PSO4TOT | GOCART | kg m-2 s-1 | xyz | Total Sulfate Produced in GOCART |
| TOTEXTTAU | GOCART | 1 | xy | Total Aerosol Extinction AOT \[550 nm\] |
| TOTSCATAU | GOCART | 1 | xy | Total Aerosol Scattering AOT \[550 nm\] |
| TOTEXTT25 | GOCART | 1 | xy | Total Aerosol Extinction AOT \[550 nm\] - PM2.5 |
| TOTSCAT25 | GOCART | 1 | xy | Total Aerosol Scattering AOT \[550 nm\] - PM2.5 |
| TOTEXTTFM | GOCART | 1 | xy | Total Aerosol Extinction AOT \[550 nm\] - PM1.0 |
| TOTSCATFM | GOCART | 1 | xy | Total Aerosol Scattering AOT \[550 nm\] - PM1.0 |
| TOTANGSTR | GOCART | 1 | xy | Total Aerosol Angstrom parameter \[470-870 nm\] |
| PM | GOCART | kg m-3 | xy | Total reconstructed PM |
| PM_RH35 | GOCART | kg m-3 | xy | Total reconstructed PM(RH |
| PM_RH50 | GOCART | kg m-3 | xy | Total reconstructed PM(RH |
| PM25 | GOCART | kg m-3 | xy | Total reconstructed PM2.5 |
| PM25_RH35 | GOCART | kg m-3 | xy | Total reconstructed PM2.5(RH |
| PM25_RH50 | GOCART | kg m-3 | xy | Total reconstructed PM2.5(RH |
| AK | Gcm |  |  |  |
| BK | Gcm |  |  |  |
| PS | Gcm |  |  |  |
| DELP | Gcm |  |  |  |
| TV | Gcm |  |  |  |
| U | Gcm |  |  |  |
| V | Gcm |  |  |  |
| PHIS | Gcm |  |  |  |
| Q | Gcm |  |  |  |
| QCTOT | Gcm |  |  |  |
| QITOT | Gcm |  |  |  |
| QLTOT | Gcm |  |  |  |
| O3PPMV | Gcm |  |  |  |
| U10N | Gcm |  |  |  |
| V10N | Gcm |  |  |  |
| SNOMAS | Gcm |  |  |  |
| WET1 | Gcm |  |  |  |
| TSOIL1 | Gcm |  |  |  |
| LWI | Gcm |  |  |  |
| TS | Gcm |  |  |  |
| Z0 | Gcm |  |  |  |
| FRLAND | Gcm |  |  |  |
| FRLANDICE& | Gcm |  |  |  |
| FRLAKE | Gcm |  |  |  |
| FROCEAN | Gcm |  |  |  |
| FRACI | Gcm |  |  |  |
| MASKO | GuestOcean | 1 | xy | ocean mask |
| SS_FOUND | GuestOcean | PSU | xy | foundation salinity for interface layer |
| FRZMLT | GuestOcean | W m-2 | xy | freeze melt potential |
| TAUX | GuestOcean | N m-2 | xy | Agrid eastward stress on ocean |
| TAUY | GuestOcean | N m-2 | xy | Agrid northward stress on ocean |
| SWHEAT | GuestOcean | W m-2 | xyz | solar heating rate |
| RFLUX | GuestOcean | W m-2 | xy | downward radiative heat flux at ocean bottom |
| DISCHARGE | GuestOcean | kg m-2 s-1 | xy | river discharge at ocean points |
| FROCEAN | GuestOcean | 1 | xy | fraction of gridbox covered by ocean |
| LWFLX | GuestOcean | W m-2 | xy | surface net downward longwave flux |
| SWFLX | GuestOcean | W m-2 | xy | surface net downward shortwave flux |
| SHFLX | GuestOcean | W m-2 | xy | upward sensible heat flux |
| QFLUX | GuestOcean | kg m-2 s-1 | xy | evaporation |
| SFLX | GuestOcean | kg m-2 s-1 | xy | salt flux due to ice dynamics |
| RAIN | GuestOcean | kg m-2 s-1 | xy | ocean rainfall |
| SNOW | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| TW | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| SW | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| UW | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| VW | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| DH | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| UWB | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| VWB | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| SSH | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| SLV | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| FRAZIL | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| PBO | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| T | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| S | GuestOcean | kg m-2 s-1 | xy | ocean snowfall |
| PLE | Gwd | Pa | xyz | air pressure |
| T | Gwd | K | xyz | air temperature |
| Q | Gwd | kg kg-1 | xyz | specific humidity |
| U | Gwd | m s-1 | xyz | eastward wind |
| V | Gwd | m s-1 | xyz | northward wind |
| SGH | Gwd | m | xy | standard deviation of topography |
| PREF | Gwd | Pa | z | reference air pressure |
| DTDT | Gwd | Pa K s-1 | xyz | mass weighted air temperature tendency due to GWD |
| TTMGW | Gwd | K s-1 | xyz | air temperature tendency due to GWD |
| DUDT | Gwd | m s-2 | xyz | tendency of eastward wind due to GWD |
| DVDT | Gwd | m s-2 | xyz | tendency of northward wind due to GWD |
| DTDT_ORO | Gwd | K s-1 | xyz | air temperature tendency due to orographic GWD |
| DUDT_ORO | Gwd | m s-2 | xyz | tendency of eastward wind due to orographic GWD |
| DVDT_ORO | Gwd | m s-2 | xyz | tendency of northward wind due to orographic GWD |
| DTDT_BKG | Gwd | K s-1 | xyz | air temperature tendency due to background GWD |
| DUDT_BKG | Gwd | m s-2 | xyz | tendency of eastward wind due to background GWD |
| DVDT_BKG | Gwd | m s-2 | xyz | tendency of northward wind due to background GWD |
| DTDT_RAY | Gwd | K s-1 | xyz | air temperature tendency due to Rayleigh friction |
| DUDT_RAY | Gwd | m s-2 | xyz | tendency of eastward wind due to Rayleigh friction |
| DVDT_RAY | Gwd | m s-2 | xyz | tendency of northward wind due to Rayleigh friction |
| TAUGWX | Gwd | N m-2 | xy | surface eastward gravity wave stress |
| TAUGWY | Gwd | N m-2 | xy | surface northward gravity wave stress |
| TAUOROX | Gwd | N m-2 | xy | surface eastward orographic gravity wave stress |
| TAUOROY | Gwd | N m-2 | xy | surface northward orographic gravity wave stress |
| TAUBKGX | Gwd | N m-2 | xy | surface eastward background gravity wave stress |
| TAUBKGY | Gwd | N m-2 | xy | surface northward background gravity wave stress |
| TAUMSTX | Gwd | N m-2 | xy | surface eastward gravity wave stress due to Moist Processes |
| TAUMSTY | Gwd | N m-2 | xy | surface northward gravity wave stress due to Moist Processes |
| CLDSTD | Gwd | m | xy | gravity wave drag standard deviation due to clouds |
| UBASE | Gwd | m s-1 | xy | eastward component of base level wind |
| VBASE | Gwd | m s-1 | xy | northward component of base level wind |
| UBAR | Gwd | m s-1 | xy | eastward component of mean level wind |
| VBAR | Gwd | m s-1 | xy | northward component of mean level wind |
| PEGWD | Gwd | W m-2 | xy | vertically integrated potential energy tendency across gwd |
| PEORO | Gwd | W m-2 | xy | vertically integrated potential energy tendency due to orographic gravity waves |
| PEBKG | Gwd | W m-2 | xy | vertically integrated potential energy tendency due to gravity wave background |
| PERAY | Gwd | W m-2 | xy | vertically integrated potential energy tendency due to Rayleigh friction |
| KEGWD | Gwd | W m-2 | xy | vertically integrated kinetic energy tendency across gwd |
| KEORO | Gwd | W m-2 | xy | vertically integrated kinetic energy dissipation due to orographic gravity waves |
| KERAY | Gwd | W m-2 | xy | vertically integrated kinetic energy dissipation due to Rayleigh friction |
| KEBKG | Gwd | W m-2 | xy | vertically integrated kinetic energy dissipation due to gravity wave background |
| KERES | Gwd | W m-2 | xy | vertically integrated kinetic energy residual for total energy conservation |
| BKGERR | Gwd | W m-2 | xy | vertically integrated kinetic energy residual for BKG energy conservation |
| DUDT | IAU | m s-1 | xyz | eastward wind analysis increment |
| DVDT | IAU | m s-1 | xyz | northward wind analysis increment |
| DTDT | IAU | K | xyz | temperature analysis increment |
| DPEDT | IAU | Pa | xyz | edge pressure analysis increment |
| DQVDT | IAU | kg kg-1 | xyz | specific humidity analysis increment |
| DO3DT | IAU | ppmv | xyz | ozone analysis increment |
| DTSDT | IAU | K | xy | skin temparature increment |
| FLX | Irrad | W m-2 | xyz | net downward longwave flux in air |
| FLXA | Irrad | W m-2 | xyz | net downward longwave flux in air and no aerosol |
| FLXD | Irrad | W m-2 | xyz | downward longwave flux in air |
| FLXAD | Irrad | W m-2 | xyz | downward longwave flux in air and no aerosol |
| FLXU | Irrad | W m-2 | xyz | upward longwave flux in air |
| FLXAU | Irrad | W m-2 | xyz | upward longwave flux in air and no aerosol |
| FLC | Irrad | W m-2 | xyz | net downward longwave flux in air assuming clear sky |
| FLCD | Irrad | W m-2 | xyz | downward longwave flux in air assuming clear sky |
| FLCU | Irrad | W m-2 | xyz | upward longwave flux in air assuming clear sky |
| FLA | Irrad | W m-2 | xyz | net downward longwave flux in air assuming clear sky and no aerosol |
| FLAD | Irrad | W m-2 | xyz | downward longwave flux in air assuming clear sky and no aerosol |
| FLAU | Irrad | W m-2 | xyz | upward longwave flux in air assuming clear sky and no aerosol |
| SFCEM | Irrad | W m-2 | xy | longwave flux emitted from surface |
| SFCEM0 | Irrad | W m-2 | xy | longwave flux emitted from surface at reference time |
| LWS0 | Irrad | W m-2 | xy | surface absorbed longwave radiation at reference time |
| DSFDTS | Irrad | W m-2 K-1 | xy | sensitivity of longwave flux emitted from surface to surface temperature |
| DSFDTS0 | Irrad | W m-2 K-1 | xy | sensitivity of longwave flux emitted from surface to surface temperature at reference time |
| TSREFF | Irrad | K | xy | surface temperature |
| OLR | Irrad | W m-2 | xy | upwelling longwave flux at toa |
| OLRA | Irrad | W m-2 | xy | upwelling longwave flux at toa and no aerosol |
| OLC | Irrad | W m-2 | xy | upwelling longwave flux at toa assuming clear sky |
| OLCC5 | Irrad | W m-2 | xy | upwelling longwave flux at toa assuming clear sky masked using cldtt LE 5 |
| OLA | Irrad | W m-2 | xy | upwelling longwave flux at toa assuming clear sky and no aerosol |
| OLRB09RG | Irrad | W m-2 | xy | upwelling longwave flux at toa in RRTMG band09 (1180-1390 cm-1) |
| TBRB09RG | Irrad | K | xy | brightness temperature in RRTMG band09 (1180-1390 cm-1) |
| OLRB10RG | Irrad | W m-2 | xy | upwelling longwave flux at toa in RRTMG band10 (1390-1480 cm-1) |
| TBRB10RG | Irrad | K | xy | brightness temperature in RRTMG band10 (1390-1480 cm-1) |
| OLRB11RG | Irrad | W m-2 | xy | upwelling longwave flux at toa in RRTMG band11 (1480-1800 cm-1) |
| TBRB11RG | Irrad | K | xy | brightness temperature in RRTMG band11 (1480-1800 cm-1) |
| FLNS | Irrad | W m-2 | xy | surface net downward longwave flux |
| FLNSNA | Irrad | W m-2 | xy | surface net downward longwave flux and no aerosol |
| FLNSC | Irrad | W m-2 | xy | surface net downward longwave flux assuming clear sky |
| FLNSA | Irrad | W m-2 | xy | surface net downward longwave flux assuming clear sky and no aerosol |
| LWS | Irrad | W m-2 | xy | surface absorbed longwave radiation |
| LWSA | Irrad | W m-2 | xy | surface absorbed longwave radiation and no aerosol |
| LCS | Irrad | W m-2 | xy | surface absorbed longwave radiation assuming clear sky |
| LCSC5 | Irrad | W m-2 | xy | surface absorbed longwave radiation assuming clear sky masked using cldtt LE 5 |
| LAS | Irrad | W m-2 | xy | surface absorbed longwave radiation assuming clear sky and no aerosol |
| CLDTMP | Irrad | K | xy | cloud top temperature |
| CLDPRS | Irrad | Pa | xy | cloud top pressure |
| TAUIR | Irrad | W m-2 | xyz | longwave cloud optical thickness at 800 cm-1 |
| CLDTT | Irrad | 1 | xy | total 2D cloud area fraction |
| CLDTTLW | Irrad | 1 | xy | total cloud area fraction rrtmg lw |
| CLDHILW | Irrad | 1 | xy | total hi-level cloud area fraction rrtmg lw |
| CLDMDLW | Irrad | 1 | xy | total mid-level cloud area fraction rrtmg lw |
| CLDLOLW | Irrad | 1 | xy | total low level cloud area fraction rrtmg lw |
| EMIS | Lake | 1 | tile | surface emissivity |
| ALBVR | Lake | 1 | tile | surface albedo for visible beam |
| ALBVF | Lake | 1 | tile | surface albedo for visible diffuse |
| ALBNR | Lake | 1 | tile | surface albedo for near infrared beam |
| ALBNF | Lake | 1 | tile | surface albedo for near infrared diffuse |
| EVAPOUT | Lake | kg m-2 s-1 | tile | evaporation |
| SUBLIM | Lake | kg m-2 s-1 | tile | sublimation |
| RUNOFF | Lake | kg m-2 s-1 | tile | runoff flux |
| SHOUT | Lake | W m-2 | tile | upward sensible heat flux |
| HLWUP | Lake | W m-2 | tile | surface outgoing longwave flux |
| LWNDSRF | Lake | W m-2 | tile | surface net downward longwave flux |
| SWNDSRF | Lake | W m-2 | tile | surface net downward shortwave flux |
| HLATN | Lake | W m-2 | tile | total latent energy flux |
| TST | Lake | K | tile | surface skin temperature |
| QST | Lake | kg kg-1 | tile | surface specific humidity |
| TH | Lake | K | tile | turbulence surface skin temperature |
| QH | Lake | kg kg-1 | tile | turbulence surface specific humidity |
| UH | Lake | m s-1 | tile | turbulence surface zonal velocity |
| VH | Lake | m s-1 | tile | turbulence surface meridional velocity |
| DELTS | Lake | K | tile | change of surface skin temperature |
| DELQS | Lake | kg kg-1 | tile | change of surface specific humidity |
| CHT | Lake | kg m-2 s-1 | tile | surface heat exchange coefficient |
| CMT | Lake | kg m-2 s-1 | tile | surface momentum exchange coefficient |
| CQT | Lake | kg m-2 s-1 | tile | surface moisture exchange coefficient |
| CNT | Lake | 1 | tile | neutral drag coefficient |
| RIT | Lake | 1 | tile | surface bulk richardson number |
| PS | Lake | Pa | tile | surface pressure |
| GUST | Lake | m s-1 | tile | gustiness |
| VENT | Lake | m s-1 | tile | surface ventilation velocity |
| Z0 | Lake | m | tile | surface roughness |
| Z0H | Lake | m | tile | surface roughness for heat |
| MOT10M | Lake | K | tile | temperature 10m wind from MO sfc |
| MOQ10M | Lake | kg kg-1 | tile | humidity 10m wind from MO sfc |
| MOU10M | Lake | m s-1 | tile | zonal 10m wind from MO sfc |
| MOV10M | Lake | m s-1 | tile | meridional 10m wind from MO sfc |
| MOT2M | Lake | K | tile | temperature 2m wind from MO sfc |
| MOQ2M | Lake | kg kg-1 | tile | humidity 2m wind from MO sfc |
| MOU2M | Lake | m s-1 | tile | zonal 2m wind from MO sfc |
| MOV2M | Lake | m s-1 | tile | meridional 2m wind from MO sfc |
| MOU50M | Lake | m s-1 | tile | zonal 50m wind from MO sfc |
| MOV50M | Lake | m s-1 | tile | meridional 50m wind from MO sfc |
| OUSTAR3 | Lake | m+3 s-3 | tile | ocean ustar cubed |
| PENUVF | Lake | W m-2 | tile | downwelling uvr diffuse flux at skin base |
| PENUVR | Lake | W m-2 | tile | downwelling uvr direct flux at skin base |
| PENPAF | Lake | W m-2 | tile | downwelling par diffuse flux at skin base |
| PENPAR | Lake | W m-2 | tile | downwelling par direct flux at skin base |
| LST | Land |  |  |  |
| TST | Land |  |  |  |
| QST | Land |  |  |  |
| DELTS | Land |  |  |  |
| DELQS | Land |  |  |  |
| ALBVR | Land |  |  |  |
| ALBVF | Land |  |  |  |
| ALBNR | Land |  |  |  |
| ALBNF | Land |  |  |  |
| EMIS | Land |  |  |  |
| SNOWMASS | Land |  |  |  |
| SNOWDP | Land |  |  |  |
| GHFLX | Land |  |  |  |
| TPUNST | Land |  |  |  |
| TPSURF | Land |  |  |  |
| TPSNOW | Land |  |  |  |
| TPWLT | Land |  |  |  |
| TPSAT | Land |  |  |  |
| ASNOW | Land |  |  |  |
| SHSNOW | Land |  |  |  |
| AVETSNOW | Land |  |  |  |
| FRSAT | Land |  |  |  |
| FRUST | Land |  |  |  |
| FRWLT | Land |  |  |  |
| WET1 | Land |  |  |  |
| WET2 | Land |  |  |  |
| WET3 | Land |  |  |  |
| WCSF | Land |  |  |  |
| WCRZ | Land |  |  |  |
| WCPR | Land |  |  |  |
| TP1 | Land |  |  |  |
| TP2 | Land |  |  |  |
| TP3 | Land |  |  |  |
| TP4 | Land |  |  |  |
| TP5 | Land |  |  |  |
| TP6 | Land |  |  |  |
| EVAPOUT | Land |  |  |  |
| SUBLIM | Land |  |  |  |
| SHOUT | Land |  |  |  |
| RUNOFF | Land |  |  |  |
| EVPINT | Land |  |  |  |
| EVPSOI | Land |  |  |  |
| EVPVEG | Land |  |  |  |
| EVPICE | Land |  |  |  |
| WAT10CM | Land |  |  |  |
| WATSOI | Land |  |  |  |
| ICESOI | Land |  |  |  |
| EVPSNO | Land |  |  |  |
| BASEFLOW | Land |  |  |  |
| RUNSURF | Land |  |  |  |
| SMELT | Land |  |  |  |
| HLWUP& | Land |  |  |  |
| SWNDSRF | Land |  |  |  |
| LWNDSRF | Land |  |  |  |
| HLATN | Land |  |  |  |
| QINFIL | Land |  |  |  |
| ACCUM | Land |  |  |  |
| EVLAND | Land |  |  |  |
| PRLAND | Land |  |  |  |
| SNOLAND | Land |  |  |  |
| DRPARLAND | Land |  |  |  |
| DFPARLAND | Land |  |  |  |
| LHSNOW | Land |  |  |  |
| SWNETSNOW | Land |  |  |  |
| LWUPSNOW | Land |  |  |  |
| LWDNSNOW | Land |  |  |  |
| TCSORIG | Land |  |  |  |
| TPSN1IN | Land |  |  |  |
| TPSN1OUT | Land |  |  |  |
| LHLAND | Land |  |  |  |
| SHLAND | Land |  |  |  |
| SWLAND | Land |  |  |  |
| SWDOWNLAND | Land |  |  |  |
| LWLAND | Land |  |  |  |
| GHLAND | Land |  |  |  |
| GHSNOW | Land |  |  |  |
| GHTSKIN | Land |  |  |  |
| SMLAND | Land |  |  |  |
| TWLAND | Land |  |  |  |
| TELAND | Land |  |  |  |
| TSLAND | Land |  |  |  |
| DWLAND | Land |  |  |  |
| DHLAND | Land |  |  |  |
| SPLAND | Land |  |  |  |
| SPWATR | Land |  |  |  |
| SPSNOW | Land |  |  |  |
| WESNN1 | Land |  |  |  |
| WESNN2 | Land |  |  |  |
| WESNN3 | Land |  |  |  |
| CAPAC& | Land |  |  |  |
| TC | Land |  |  |  |
| QC | Land |  |  |  |
| CATDEF | Land |  |  |  |
| RZEXC | Land |  |  |  |
| SRFEXC | Land |  |  |  |
| HTSNNN1 | Land |  |  |  |
| HTSNNN2 | Land |  |  |  |
| HTSNNN3 | Land |  |  |  |
| SNDZN1 | Land |  |  |  |
| SNDZN2 | Land |  |  |  |
| SNDZN3 | Land |  |  |  |
| GHTCNT1 | Land |  |  |  |
| GHTCNT2 | Land |  |  |  |
| GHTCNT3 | Land |  |  |  |
| GHTCNT4 | Land |  |  |  |
| GHTCNT5 | Land |  |  |  |
| GHTCNT6 | Land |  |  |  |
| TH | Land |  |  |  |
| QH | Land |  |  |  |
| CHT | Land |  |  |  |
| CQT | Land |  |  |  |
| CMT | Land |  |  |  |
| CNT | Land |  |  |  |
| RIT | Land |  |  |  |
| Z0 | Land |  |  |  |
| D0 | Land |  |  |  |
| Z0H | Land |  |  |  |
| VENT | Land |  |  |  |
| GUST | Land |  |  |  |
| MOU50M | Land |  |  |  |
| MOV50M | Land |  |  |  |
| MOT10M | Land |  |  |  |
| MOQ10M | Land |  |  |  |
| MOU10M | Land |  |  |  |
| MOV10M | Land |  |  |  |
| MOT2M | Land |  |  |  |
| MOQ2M | Land |  |  |  |
| MOU2M | Land |  |  |  |
| MOV2M | Land |  |  |  |
| ITY | Land |  |  |  |
| LAI | Land |  |  |  |
| GRN | Land |  |  |  |
| ROOTL | Land |  |  |  |
| NDVI | Land |  |  |  |
| Z2CH | Land |  |  |  |
| EMIS | Landice | 1 | tile | surface emissivity |
| ALBVR | Landice | 1 | tile | surface albedo for visible beam |
| ALBVF | Landice | 1 | tile | surface albedo for visible diffuse |
| ALBNR | Landice | 1 | tile | surface albedo for near infrared beam |
| ALBNF | Landice | 1 | tile | surface albedo for near infrared diffuse |
| TST | Landice | K | tile | surface skin temperature |
| LST | Landice | K | tile | land surface skin temperature |
| QST | Landice | kg kg-1 | tile | surface specific humidity |
| TH | Landice | K | tile | turbulence surface skin temperature |
| QH | Landice | kg kg-1 | tile | turbulence surface specific humidity |
| DELTS | Landice | K | tile | change of surface skin temperature |
| DELQS | Landice | kg kg-1 | tile | change of surface specific humidity |
| CHT | Landice | kg m-2 s-1 | tile | surface heat exchange coefficient |
| CMT | Landice | kg m-2 s-1 | tile | surface momentum exchange coefficient |
| CQT | Landice | kg m-2 s-1 | tile | surface moisture exchange coefficient |
| CNT | Landice | 1 | tile | neutral drag coefficient |
| RIT | Landice | 1 | tile | surface bulk richardson number |
| ACCUM | Landice | kg m-2 s-1 | tile | net ice accumulation rate |
| EVPICE_GL | Landice | W m-2 | tile | snow ice evaporation energy flux over glaciated surface |
| SUBLIM | Landice | kg m-2 s-1 | tile | sublimation |
| SNOMAS_GL | Landice | kg m-2 | tile | snow mass over glaciated surface |
| SNOWMASS | Landice | kg m-2 | tile | snow mass over glaciated surface |
| SNOWDP_GL | Landice | m | tile | snow depth over glaciated surface |
| ASNOW_GL | Landice | 1 | tile | fractional area of glaciated surface snowcover |
| RHOSNOW | Landice | kg m-3 | tile | snow layer density |
| TSNOW | Landice | deg C | tile | snow layer temperature |
| TICE0 | Landice | deg C | tile | aggregated ice layer temperature |
| WSNOW | Landice | kg m-2 | tile | snow layer water content |
| ZSNOW | Landice | m | tile | snow layer thickness |
| DRHOS0 | Landice | kg m-3 | tile | snow layer density change due to densification |
| WESNEX | Landice | kg m-2 s-1 | tile | snow layer mass residual due to densification |
| WESNEXT | Landice | kg m-2 s-1 | tile | total snow mass residual due to densification |
| WESNSC | Landice | kg m-2 s-1 | tile | top snow layer mass change due to sub con |
| SNDZSC | Landice | m s-1 | tile | top snow layer thickness change due to sub con |
| WESNPREC | Landice | kg m-2 s-1 | tile | top snow layer mass change due to precip |
| SNDZPREC | Landice | m s-1 | tile | top snow layer thickness change due to precip |
| SNDZ1PERC | Landice | m s-1 | tile | top snow layer thickness change due to percolation |
| WESNPERC | Landice | kg m-2 s-1 | tile | snow layer mass change due to percolation |
| WESNDENS | Landice | kg m-2 s-1 | tile | snow layer mass change due to densification |
| WESNREPAR | Landice | kg m-2 s-1 | tile | snow layer mass change due to repartition |
| WESNBOT | Landice | kg m-2 s-1 | tile | frozen runoff due to fixed max depth |
| RAINRFZ | Landice | kg m-2 s-1 | tile | contribution to smb from refreezed rain over bare ice |
| SMELT | Landice | kg m-2 s-1 | tile | snowmelt flux |
| IMELT | Landice | kg m-2 s-1 | tile | icemelt flux |
| SNOWALB | Landice | 1 | tile | snow broadband albedo |
| SNICEALB | Landice | 1 | tile | aggregated snow ice broadband albedo |
| MELTWTR | Landice | kg m-2 s-1 | tile | melt water production |
| MELTWTRCONT | Landice | kg m-2 | tile | melt water content |
| LWC | Landice | 1 | tile | liquid water content in top x m |
| RUNOFF | Landice | kg m-2 s-1 | tile | runoff flux |
| GUST | Landice | m s-1 | tile | gustiness |
| VENT | Landice | m s-1 | tile | surface ventilation velocity |
| Z0 | Landice | m | tile | surface roughness |
| Z0H | Landice | m | tile | surface roughness for heat |
| MOT2M | Landice | K | tile | temperature 2m wind from MO sfc |
| MOQ2M | Landice | kg kg-1 | tile | humidity 2m wind from MO sfc |
| MOU2M | Landice | m s-1 | tile | zonal 2m wind from MO sfc |
| MOV2M | Landice | m s-1 | tile | meridional 2m wind from MO sfc |
| MOT10M | Landice | K | tile | temperature 10m wind from MO sfc |
| MOQ10M | Landice | kg kg-1 | tile | humidity 10m wind from MO sfc |
| MOU10M | Landice | m s-1 | tile | zonal 10m wind from MO sfc |
| MOV10M | Landice | m s-1 | tile | meridional 10m wind from MO sfc |
| MOU50M | Landice | m s-1 | tile | zonal 50m wind from MO sfc |
| MOV50M | Landice | m s-1 | tile | meridional 50m wind from MO sfc |
| EVAPOUT | Landice | kg m-2 s-1 | tile | evaporation |
| SHOUT | Landice | W m-2 | tile | upward sensible heat flux |
| HLWUP | Landice | W m-2 | tile | surface outgoing longwave flux |
| LWNDSRF | Landice | W m-2 | tile | surface net downward longwave flux |
| SWNDSRF | Landice | W m-2 | tile | surface net downward shortwave flux |
| HLATN | Landice | W m-2 | tile | total latent energy flux |
| DNICFLX | Landice | W m-2 | tile | downward heat flux in ice |
| GHSNOW | Landice | W m-2 | tile | Ground heating snow |
| GHTSKIN | Landice | W m-2 | tile | Ground heating for tskin |
| ITY | Landice | 1 | tile | vegetation type |
| RMELTDU001 | Landice | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 1 |
| RMELTDU002 | Landice | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 2 |
| RMELTDU003 | Landice | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 3 |
| RMELTDU004 | Landice | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 4 |
| RMELTDU005 | Landice | kg m-2 s-1 | tile | flushed out dust mass flux from the bottom layer bin 5 |
| RMELTBC001 | Landice | kg m-2 s-1 | tile | flushed out black carbon mass flux from the bottom layer bin 1 |
| RMELTBC002 | Landice | kg m-2 s-1 | tile | flushed out black carbon mass flux from the bottom layer bin 2 |
| RMELTOC001 | Landice | kg m-2 s-1 | tile | flushed out organic carbon mass flux from the bottom layer bin 1 |
| RMELTOC002 | Landice | kg m-2 s-1 | tile | flushed out organic carbon mass flux from the bottom layer bin 2 |
|  | MAMchem | kg kg-1 | xyz | aerosol mixing ratios |
|  | MAMchem | kg kg-1 | xyz | aerosol cloud interaction |
|  | MAMchem | \# m-2 s-1 | xy | UNKNOWN |
|  | MAMchem | kg m-2 s-1 | xy | UNKNOWN |
|  | MAMchem | \# m-2 s-1 | xy | UNKNOWN |
|  | MAMchem | kg m-2 s-1 | xy | UNKNOWN |
|  | MAMchem | kg m-2 s-1 | xy | aerosol deposition |
| SSMASS | MAMchem | kg kg-1 | xyz | Sea Salt Mass Mixing Ratio |
| SSMASS25 | MAMchem | kg kg-1 | xyz | Sea Salt Mass Mixing Ratio - PM 2.5 |
| SSCONC | MAMchem | kg m-3 | xyz | Sea Salt Mass Concentration |
| SSSMASS | MAMchem | kg m-3 | xy | Sea Salt Surface Mass Concentration |
| SSCMASS | MAMchem | kg m-2 | xy | Sea Salt Column Mass Density |
| SSSMASS25 | MAMchem | kg m-3 | xy | Sea Salt Surface Mass Concentration - PM 2.5 |
| SSCMASS25 | MAMchem | kg m-2 | xy | Sea Salt Column Mass Density - PM 2.5 |
| SSEMAIT | MAMchem | kg m-2 s-1 | xy | Sea Salt Emission Aitken mode |
| SSEMACC | MAMchem | kg m-2 s-1 | xy | Sea Salt Emission Accumulation mode |
| SSEMFSS | MAMchem | kg m-2 s-1 | xy | Sea Salt Emission Fine Seasalt mode |
| SSEMCSS | MAMchem | kg m-2 s-1 | xy | Sea Salt Emission Coarse Seasalt mode |
| DP_SS_AIT | MAMchem | kg m-2 s-1 | xy | Sea Salt Dry Deposition Aitken mode |
| DP_SS_ACC | MAMchem | kg m-2 s-1 | xy | Sea Salt Dry Deposition Accumulation mode |
| DP_SS_FSS | MAMchem | kg m-2 s-1 | xy | Sea Salt Dry Deposition Fine Seasalt mode |
| DP_SS_CSS | MAMchem | kg m-2 s-1 | xy | Sea Salt Dry Deposition Coarse Seasalt mode |
| SSFLUXU | MAMchem | kg m-1 s-1 | xy | Sea Salt column u-wind mass flux |
| SSFLUXV | MAMchem | kg m-1 s-1 | xy | Sea Salt column v-wind mass flux |
| DUMASS | MAMchem | kg kg-1 | xyz | Dust Mass Mixing Ratio |
| DUMASS25 | MAMchem | kg kg-1 | xyz | Dust Mass Mixing Ratio - PM 2.5 |
| DUCONC | MAMchem | kg m-3 | xyz | Dust Mass Concentration |
| DUSMASS | MAMchem | kg m-3 | xy | Dust Surface Mass Concentration |
| DUCMASS | MAMchem | kg m-2 | xy | Dust Column Mass Density |
| DUSMASS25 | MAMchem | kg m-3 | xy | Dust Surface Mass Concentration - PM 2.5 |
| DUCMASS25 | MAMchem | kg m-2 | xy | Dust Column Mass Density - PM 2.5 |
| DUEMFDU | MAMchem | kg m-2 s-1 | xy | Dust Emission Fine Dust mode |
| DUEMCDU | MAMchem | kg m-2 s-1 | xy | Dust Emission Coarse Dust mode |
| DP_DU_FDU | MAMchem | kg m-2 s-1 | xy | Dust Dry Deposition Fine Seasalt mode |
| DP_DU_CDU | MAMchem | kg m-2 s-1 | xy | Dust Dry Deposition Coarse Seasalt mode |
| DUFLUXU | MAMchem | kg m-1 s-1 | xy | Dust column u-wind mass flux |
| DUFLUXV | MAMchem | kg m-1 s-1 | xy | Dust column v-wind mass flux |
| DP_SU_AIT | MAMchem | kg m-2 s-1 | xy | Sulfate Sedimentation Aitken mode |
| DP_SU_ACC | MAMchem | kg m-2 s-1 | xy | Sulfate Sedimentation Accumulation mode |
| DP_SU_FSS | MAMchem | kg m-2 s-1 | xy | Sulfate Sedimentation Fine Seasalt mode |
| DP_SU_FDU | MAMchem | kg m-2 s-1 | xy | Sulfate Sedimentation Fine Dust mode |
| DP_SU_CSS | MAMchem | kg m-2 s-1 | xy | Sulfate Sedimentation Coarse Seasalt mode |
| DP_SU_CDU | MAMchem | kg m-2 s-1 | xy | Sulfate Sedimentation Coarse Dust mode |
| DP_AMM_AIT | MAMchem | kg m-2 s-1 | xy | Ammonium Sedimentation Aitken mode |
| DP_AMM_ACC | MAMchem | kg m-2 s-1 | xy | Ammonium Sedimentation Accumulation mode |
| DP_AMM_FSS | MAMchem | kg m-2 s-1 | xy | Ammonium Sedimentation Fine Seasalt mode |
| DP_AMM_FDU | MAMchem | kg m-2 s-1 | xy | Ammonium Sedimentation Fine Dust mode |
| DP_AMM_CSS | MAMchem | kg m-2 s-1 | xy | Ammonium Sedimentation Coarse Seasalt mode |
| DP_AMM_CDU | MAMchem | kg m-2 s-1 | xy | Ammonium Sedimentation Coarse Dust mode |
| DP_SOA_AIT | MAMchem | kg m-2 s-1 | xy | SOA Sedimentation Aitken mode |
| DP_SOA_ACC | MAMchem | kg m-2 s-1 | xy | SOA Sedimentation Accumulation mode |
| POMEMPCM | MAMchem | kg m-2 s-1 | xy | POM Emission Primary Carbon mode |
| DP_POM_ACC | MAMchem | kg m-2 s-1 | xy | POM Sedimentation Accumulation mode |
| DP_POM_PCM | MAMchem | kg m-2 s-1 | xy | POM Sedimentation Primary Carbon mode |
| BCEMPCM | MAMchem | kg m-2 s-1 | xy | Black Carbon Emission Primary Carbon mode |
| DP_BC_ACC | MAMchem | kg m-2 s-1 | xy | Black Carbon Sedimentation Accumulation mode |
| DP_BC_PCM | MAMchem | kg m-2 s-1 | xy | Black Carbon Sedimentation Primary Carbon mode |
| SUEMACC | MAMchem | kg m-2 s-1 | xy | SO4 Emission Accumulation mode |
| AITCMASS | MAMchem | kg m-2 | xy | Column Mass Density Aitken mode |
| ACCCMASS | MAMchem | kg m-2 | xy | Column Mass Density Accumulation mode |
| PCMCMASS | MAMchem | kg m-2 | xy | Column Mass Density Primary Carbon mode |
| FSSCMASS | MAMchem | kg m-2 | xy | Column Mass Density Fine Seasalt mode |
| CSSCMASS | MAMchem | kg m-2 | xy | Column Mass Density Coarse Seasalt mode |
| FDUCMASS | MAMchem | kg m-2 | xy | Column Mass Density Fine Dust mode |
| CDUCMASS | MAMchem | kg m-2 | xy | Column Mass Density Coarse Dust mode |
| TOTEXTTAU | MAMchem | 1 | xy | Aerosol Optical Thickness |
| TOTSCATAU | MAMchem | 1 | xy | Aerosol Scattering Optical Thickness |
| AITEXTTAU | MAMchem | 1 | xy | Aerosol Optical Thickness Aitken mode |
| AITSCATAU | MAMchem | 1 | xy | Scattering Optical Thickness Aitken mode |
| ACCEXTTAU | MAMchem | 1 | xy | Aerosol Optical Thickness Accumulation mode |
| ACCSCATAU | MAMchem | 1 | xy | Aerosol Scattering Optical Thickness Accumulation mode |
| PCMEXTTAU | MAMchem | 1 | xy | Aerosol Optical Thickness Primary Carbon mode |
| PCMSCATAU | MAMchem | 1 | xy | Aerosol Scattering Optical Thickness Primary Carbon mode |
| FSSEXTTAU | MAMchem | 1 | xy | Aerosol Optical Thickness Fine Seasalt mode |
| FSSSCATAU | MAMchem | 1 | xy | Aerosol Scattering Optical Thickness Fine Seasalt mode |
| CSSEXTTAU | MAMchem | 1 | xy | Aerosol Optical Thickness Coarse Seasalt mode |
| CSSSCATAU | MAMchem | 1 | xy | Aerosol Scattering Optical Thickness Coarse Seasalt mode |
| FDUEXTTAU | MAMchem | 1 | xy | Aerosol Optical Thickness Fine Dust mode |
| FDUSCATAU | MAMchem | 1 | xy | Aerosol Scattering Optical Thickness Fine Dust mode |
| CDUEXTTAU | MAMchem | 1 | xy | Aerosol Optical Thickness Coarse Dust mode |
| CDUSCATAU | MAMchem | 1 | xy | Aerosol Scattering Optical Thickness Coarse Dust mode |
| SFC_NUM_AIT | MAMchem | m-3 | xy | Number of particles in Aitken mode in the surface model layer |
| SFC_WTR_AIT | MAMchem | kg m-3 | xy | Aerosol water in Aitken mode in the surface model layer |
| SFC_DGN_DRY_AIT | MAMchem | m | xy | Dry size of Aitken mode number size distribution in the surface model layer |
| SFC_DGN_WET_AIT | MAMchem | m | xy | Wet size of Aitken mode number size distribution in the surface model layer |
| SFC_NUM_ACC | MAMchem | m-3 | xy | Number of particles in Accumulation mode in the surface model layer |
| SFC_WTR_ACC | MAMchem | kg m-3 | xy | Aerosol water in Accumulation mode in the surface model layer |
| SFC_DGN_DRY_ACC | MAMchem | m | xy | Dry size of Accumulation mode number size distribution in the surface model layer |
| SFC_DGN_WET_ACC | MAMchem | m | xy | Wet size of Accumulation mode number size distribution in the surface model layer |
| SFC_NUM_PCM | MAMchem | m-3 | xy | Number of particles in Primary Carbon mode in the surface model layer |
| SFC_WTR_PCM | MAMchem | kg m-3 | xy | Aerosol water in Primary Carbon mode in the surface model layer |
| SFC_DGN_DRY_PCM | MAMchem | m | xy | Dry size of Primary Carbon mode number size distribution in the surface model layer |
| SFC_DGN_WET_PCM | MAMchem | m | xy | Wet size of Primary Carbon mode number size distribution in the surface model layer |
| SFC_NUM_FSS | MAMchem | m-3 | xy | Number of particles in Fine Sea Salt mode in the surface model layer |
| SFC_WTR_FSS | MAMchem | kg m-3 | xy | Aerosol water in Fine Sea Salt mode in the surface model layer |
| SFC_DGN_DRY_FSS | MAMchem | m | xy | Dry size of Fine Sea Salt mode number size distribution in the surface model layer |
| SFC_DGN_WET_FSS | MAMchem | m | xy | Wet size of Fine Sea Salt mode number size distribution in the surface model layer |
| SFC_NUM_FDU | MAMchem | m-3 | xy | Number of particles in Fine Dust mode in the surface model layer |
| SFC_WTR_FDU | MAMchem | kg m-3 | xy | Aerosol water in Fine Dust mode in the surface model layer |
| SFC_DGN_DRY_FDU | MAMchem | m | xy | Dry size of Fine Dust mode number size distribution in the surface model layer |
| SFC_DGN_WET_FDU | MAMchem | m | xy | Wet size of Fine Dust mode number size distribution in the surface model layer |
| SFC_NUM_CSS | MAMchem | m-3 | xy | Number of particles in Coarse Sea Salt mode in the surface model layer |
| SFC_WTR_CSS | MAMchem | kg m-3 | xy | Aerosol water in Coarse Sea Salt mode in the surface model layer |
| SFC_DGN_DRY_CSS | MAMchem | m | xy | Dry size of Coarse Sea Salt mode number size distribution in the surface model layer |
| SFC_DGN_WET_CSS | MAMchem | m | xy | Wet size of Coarse Sea Salt mode number size distribution in the surface model layer |
| SFC_NUM_CDU | MAMchem | m-3 | xy | Number of particles in Coarse Dust mode in the surface model layer |
| SFC_WTR_CDU | MAMchem | kg m-3 | xy | Aerosol water in Coarse Dust mode in the surface model layer |
| SFC_DGN_DRY_CDU | MAMchem | m | xy | Dry size of Coarse Dust mode number size distribution in the surface model layer |
| SFC_DGN_WET_CDU | MAMchem | m | xy | Wet size of Coarse Dust mode number size distribution in the surface model layer |
| TOTAL_SU | MATRIXchem | ug m-3 | xyz |  |
| TOTAL_DU | MATRIXchem | ug m-3 | xyz |  |
| TOTAL_SS | MATRIXchem | ug m-3 | xyz |  |
| TOTAL_OC | MATRIXchem | ug m-3 | xyz |  |
| TOTAL_BC | MATRIXchem | ug m-3 | xyz |  |
| EMISS_SSA | MATRIXchem | ug m-3 | xy | aitken seasalt emissions |
| EMISS_SSC | MATRIXchem | ug m-3 | xy | coarse seasalt emissions |
| EMISS_SS | MATRIXchem | ug m-3 | xy | seasalt emissions |
| EMISS_DUF | MATRIXchem | ug m-3 | xy | fine dust emissions |
| EMISS_DUC | MATRIXchem | ug m-3 | xy | coarse dust emissions |
| EMISS_DU | MATRIXchem | ug m-3 | xy | dust emissions |
| UW | MOM_GEOS5Plug | m s-1 | xy | surface Agrid eastward velocity |
| VW | MOM_GEOS5Plug | m s-1 | xy | surface Agrid northward velocity |
| UWB | MOM_GEOS5Plug | m s-1 | xy | surface Bgrid X velocity |
| VWB | MOM_GEOS5Plug | m s-1 | xy | surface Bgrid Y velocity |
| TW | MOM_GEOS5Plug | K | xy | surface temperature |
| SW | MOM_GEOS5Plug | psu | xy | surface salinity |
| MOM_3D_MASK | MOM_GEOS5Plug | 1 | xyz | Mom4 ocean mask at t-points |
| AREA | MOM_GEOS5Plug | m+2 | xy | Mom4 ocean area at t-points |
| SSH | MOM_GEOS5Plug | m | xy | sea level height |
| SLV | MOM_GEOS5Plug | m | xy | sea level with ice loading |
| FRAZIL | MOM_GEOS5Plug | J m-2 | xy | heating from frazil formation |
| DH | MOM_GEOS5Plug | m | xyz | layer thickness |
| RHO | MOM_GEOS5Plug | kg m-3 | xyz | density |
| MASSCELLO | MOM_GEOS5Plug | kg m-2 | xyz | mass per unit area |
| HC | MOM_GEOS5Plug | J m-2 | xyz | heat content |
| U | MOM_GEOS5Plug | m s-1 | xyz | eastward current |
| V | MOM_GEOS5Plug | m s-1 | xyz | northward current |
| UX | MOM_GEOS5Plug | m s-1 | xyz | x current |
| VX | MOM_GEOS5Plug | m s-1 | xyz | y current |
| T | MOM_GEOS5Plug | K | xyz | potential temperature |
| TCON | MOM_GEOS5Plug | K | xyz | conservative temperature |
| S | MOM_GEOS5Plug | psu | xyz | salinity |
| WMO | MOM_GEOS5Plug | tonne s-1 | xyz | upward mass transport |
| WMOSQ | MOM_GEOS5Plug | tonne2 s-2 | xyz | upward mass transport squared |
| TOSSQ | MOM_GEOS5Plug | K2 | xy | surface temperature squared |
| PBO | MOM_GEOS5Plug | dbar | xy | pressure at sea floor |
| OMLDAMAX | MOM_GEOS5Plug | m | xy | maximum mixed layer thickness |
| DEPTH | MOM_GEOS5Plug | m | xyz | layer depth |
| MLD | MOM_GEOS5Plug | m | xy | mixed layer depth |
| PSI | MOM_GEOS5Plug | kg s-1 | xy | barotropic streamfunction |
| SWFRAC | MOM_GEOS5Plug | 1 | xyz | shortwave fractional decay |
| QCTOT | Moist | kg kg-1 | xyz | mass fraction of total cloud water |
| QLTOT | Moist | kg kg-1 | xyz | grid box mass fraction of cloud liquid water |
| QITOT | Moist | kg kg-1 | xyz | grid box mass fraction of cloud ice water |
| QRTOT | Moist | kg kg-1 | xyz | mass fraction of falling rain |
| QSTOT | Moist | kg kg-1 | xyz | mass fraction of falling snow |
| QPTOTLS | Moist | kg kg-1 | xyz | mass fraction of large scale falling precip |
| MTRI | Moist | X s-1 | xyz | tracer tendencies due to moist |
| DTHDT | Moist | Pa K s-1 | xyz | pressure weighted potential temperature tendency due to moist |
| DTDTFRIC | Moist | Pa K s-1 | xyz | pressure weighted temperature tendency due to moist friction |
| DQDT | Moist | kg kg-1 s-1 | xyz | specific humidity tendency due to moist |
| DUDT | Moist | m s-2 | xyz | zonal wind tendency due to moist |
| DVDT | Moist | m s-2 | xyz | meridional wind tendency due to moist |
| DWDT | Moist | m s-2 | xyz | vertical velocity tendency due to moist |
| DTHDTCN | Moist | K s-1 | xyz | potential temperature tendency due to convection |
| DQDTCN | Moist | kg kg-1 s-1 | xyz | specific humidity tendency due to convection |
| DQLDT | Moist | kg kg-1 s-1 | xyz | total liq water tendency due to moist |
| DQIDT | Moist | kg kg-1 s-1 | xyz | total ice water tendency due to moist |
| DQCDTCN | Moist | kg kg-1 s-1 | xyz | condensate tendency due to convection |
| CNV_DQLDT | Moist | kg m-2 s-1 | xyz | convective condensate source |
| CNV_PRC3 | Moist | kg m-2 s-1 | xyz | convective precipitation from RAS |
| DQRL | Moist | kg kg-1 s-1 | xyz | large scale rainwater source |
| DQRC | Moist | kg kg-1 s-1 | xyz | convective rainwater source |
| CNV_MF0 | Moist | kg m-2 s-1 | xyz | cloud base mass flux |
| CNV_MFD | Moist | kg m-2 s-1 | xyz | detraining mass flux |
| CNV_MFC | Moist | kg m-2 s-1 | xyz | cumulative mass flux |
| CNV_FREQ | Moist | fraction | xy | convective frequency |
| CNV_BASEP | Moist | Pa | xy | pressure at convective cloud base |
| CNV_TOPP | Moist | Pa | xy | pressure at convective cloud top |
| CNV_UPDF | Moist | 1 | xyz | updraft areal fraction |
| CNV_CVW | Moist | hPa s-1 | xyz | updraft vertical velocity |
| CNV_QC | Moist | kg kg-1 | xyz | grid mean convective condensate |
| SHLW_PRC3 | Moist | kg m-2 s-1 | xyz | shallow convective rain |
| SHLW_SNO3 | Moist | kg m-2 s-1 | xyz | shallow convective snow |
| CUFRC_SC | Moist | fraction | xyz | shallow cumulus cloud fraction |
| DQRDT_SC | Moist | kg kg-1 s-1 | xyz | shallow cumulus precipitating condensate |
| DQCDT_SC | Moist | kg kg-1 s-1 | xyz | shallow cumulus condensate tendency |
| DQSDT_SC | Moist | kg kg-1 s-1 | xyz | shallow cumulus precipitating frozen condensate |
| DTHDT_SC | Moist | K s-1 | xyz | Potential temperature tendency from shallow convection |
| DQIDT_SC | Moist | kg ks-1 s-1 | xyz | Ice tendency from shallow convection |
| DQLDT_SC | Moist | kg kg-1 s-1 | xyz | Liquid water tendency from shallow convection |
| DQVDT_SC | Moist | kg kg-1 s-1 | xyz | Specific humidity tendency from shallow convection |
| DUDT_SC | Moist | m s-2 | xyz | Zonal wind tendency from shallow convection |
| DVDT_SC | Moist | m s-2 | xyz | Meridional wind tendency from shallow convection |
| WLCL_SC | Moist | m s-1 | xy | Vertical velocity at LCL for shallow convection |
| QTSRC_SC | Moist | kg kg-1 | xy | Total water in source air for shallow convection |
| THLSRC_SC | Moist | K | xy | Liquid potential temperature of source air for shallow convection |
| THVLSRC_SC | Moist | K | xy | Liquid virtual potential temperature source air shallow convection |
| TKEAVG_SC | Moist | m2 s-2 | xy | Average boundary layer TKE used for shallow convection |
| CLDTOP_SC | Moist | m | xy | Cloud top height from shallow convection |
| WUP_SC | Moist | m s-1 | xyz | Vertical velocity in shallow convection updraft |
| QTUP_SC | Moist | kg kg-1 | xyz | Total water in shallow convection updraft |
| THLUP_SC | Moist | K | xyz | Liquid potential temperature in shallow convection updraft |
| THVUP_SC | Moist | K | xyz | Virtual potential temperature in shallow convection updraft |
| UUP_SC | Moist | m s-1 | xyz | Zonal wind in shallow convection updraft |
| VUP_SC | Moist | m s-1 | xyz | Meridional wind in shallow convection updraft |
| ENTR_SC | Moist | Pa-1 | xyz | Lateral entrainment rate in shallow convection updraft |
| DETR_SC | Moist | Pa-1 | xyz | Lateral detrainment rate in shallow convection updraft |
| XC_SC | Moist | Pa-1 | xyz | Critical mixing fraction in shallow updraft |
| QLDET_SC | Moist | kg kg-1 s-1 | xyz | Detrained liquid water from shallow convection |
| QIDET_SC | Moist | kg kg-1 s-1 | xyz | Detrained ice water from shallow convection |
| QLENT_SC | Moist | kg kg-1 s-1 | xyz | Sink from entrained liquid water by shallow convection |
| QIENT_SC | Moist | kg kg-1 s-1 | xyz | Sink from entrained ice water by shallow convection |
| QLSUB_SC | Moist | kg kg-1 s-1 | xyz | Shallow convective subsidence liquid water tendency |
| QISUB_SC | Moist | kg kg-1 s-1 | xyz | Shallow convective subsidence ice water tendency |
| CNT_SC | Moist | index | xy | Shallow cloud top interface |
| CNB_SC | Moist | index | xy | Shallow cloud bottom interface |
| QCU_SC | Moist | kg kg-1 | xyz | Shallow updraft condensate |
| QLU_SC | Moist | kg kg-1 | xyz | Shallow updraft liquid condensate |
| QIU_SC | Moist | kg kg-1 | xyz | Shallow updraft frozen condensate |
| UMF_SC | Moist | kg m-2 s-1 | xyz | Shallow updraft mass flux at interfaces |
| MFD_SC | Moist | kg m-2 s-1 | xyz | Shallow updraft detrained mass flux |
| CIN_SC | Moist | J kg-1 | xy | Convective inhibition for shallow convection |
| PLCL_SC | Moist | Pa | xy | Pressure at lift condensation level |
| PLFC_SC | Moist | Pa | xy | Pressure at level of free convection |
| PINV_SC | Moist | Pa | xy | Pressure at inversion level |
| PREL_SC | Moist | Pa | xy | Pressure at release level |
| PBUP_SC | Moist | Pa | xy | Pressure at level neutral buoyancy |
| CBMF_SC | Moist | kg s-1 m-2 | xy | cloud base mass flux due to shallow convection |
| RL | Moist | m | xyz | liquid cloud particle effective radius |
| RI | Moist | m | xyz | ice phase cloud particle effective radius |
| RR | Moist | m | xyz | falling rain particle effective radius |
| RS | Moist | m | xyz | falling ice particle effective radius |
| CLDNCCN | Moist | m-3 | xyz | number concentration of cloud particles |
| QSATI | Moist | kg kg-1 | xyz | saturation spec hum over ice |
| QSATL | Moist | kg kg-1 | xyz | saturation spec hum over liquid |
| ALPHT | Moist | 1 | xyz | pdf spread for condensation over qsat total |
| ALPH1 | Moist | 1 | xyz | pdf spread for condensation over qsat term1 |
| ALPH2 | Moist | 1 | xyz | pdf spread for condensation over qsat term2 |
| CFPDFX | Moist | 1 | xyz | cloud fraction internal in PDF scheme |
| RHCLR | Moist | 1 | xyz | RH clear sky |
| CFPDF | Moist | 1 | xyz | cloud fraction after PDF |
| FCLD | Moist | 1 | xyz | cloud fraction for radiation |
| QV | Moist | kg kg-1 | xyz | water vapor for radiation |
| QL | Moist | kg kg-1 | xyz | in cloud cloud liquid for radiation |
| QI | Moist | kg kg-1 | xyz | in cloud cloud ice for radiation |
| QR | Moist | kg kg-1 | xyz | Falling rain for radiation |
| QS | Moist | kg kg-1 | xyz | Falling snow for radiation |
| QG | Moist | kg kg-1 | xyz | Falling graupel for radiation |
| DBZ | Moist | dBZ | xyz | Simulated radar reflectivity |
| DBZ_MAX | Moist | dBZ | xy | Maximum simulated radar reflectivity |
| PRCP_RAIN | Moist | kg m-2 s-1 | xy | falling rain precipitation at surface |
| PRCP_SNOW | Moist | kg m-2 s-1 | xy | falling snow precipitation at surface |
| PRCP_ICE | Moist | kg m-2 s-1 | xy | falling ice precipitation at surface |
| PRCP_GRAUPEL | Moist | kg m-2 s-1 | xy | falling graupel precipitation at surface |
| LS_PRCP | Moist | kg m-2 s-1 | xy | nonanvil large scale precipitation |
| AN_PRCP | Moist | kg m-2 s-1 | xy | anvil precipitation |
| CN_PRCP | Moist | kg m-2 s-1 | xy | convective precipitation |
| SC_PRCP | Moist | kg m-2 s-1 | xy | shallow convective precipitation |
| ER_PRCP | Moist | kg m-2 s-1 | xy | spurious rain from RH cleanup |
| FILLNQV | Moist | kg m-2 s-1 | xy | filling of negative Q |
| PGENTOT | Moist | kg m-2 s-1 | xy | Total column production of precipitation |
| PREVTOT | Moist | kg m-2 s-1 | xy | Total column re-evapsubl of precipitation |
| LS_ARF | Moist | 1 | xy | areal fraction of nonanvil large scale showers |
| AN_ARF | Moist | 1 | xy | areal fraction of anvil showers |
| CN_ARF | Moist | 1 | xy | areal fraction of convective showers |
| SC_ARF | Moist | 1 | xy | areal fraction of shallow showers |
| PTYPE | Moist | 1 | xy | surface precipitation type |
| FRZR | Moist | kg m-2 s-1 | xy | freezing rain fall |
| ICE | Moist | kg m-2 s-1 | xy | icefall |
| SNO | Moist | kg m-2 s-1 | xy | snowfall |
| PCU | Moist | kg m-2 s-1 | xy | convective rainfall |
| PLS | Moist | kg m-2 s-1 | xy | large scale rainfall |
| TPREC | Moist | kg m-2 s-1 | xy | total precipitation |
| HOURNORAIN | Moist | s | xy | time-during an hour with no precipitation |
| TPW | Moist | kg m-2 | xy | total precipitable water |
| CCWP | Moist | kg m-2 | xy | grid mean conv cond water path diagnostic |
| CWP | Moist | kg m-2 | xy | condensed water path |
| LWP | Moist | kg m-2 | xy | liquid water path |
| IWP | Moist | kg m-2 | xy | ice water path |
| BYNCY | Moist | m s-2 | xyz | buoyancy of surface parcel |
| CAPE | Moist | J kg-1 | xy | cape for surface parcel |
| INHB | Moist | J kg-1 | xy | inhibition for surface parcel |
| TVQ0 | Moist | kg m-2 | xy | Total Water Substance Before |
| TVQ1 | Moist | kg m-2 | xy | Total Water Substance After |
| DCPTE | Moist | J m-2 | xy | Total VI DcpT |
| TVE0 | Moist | J m-2 | xy | Total VI MSE Before |
| TVE1 | Moist | J m-2 | xy | Total VI MSE After |
| TVEX | Moist | J m-2 | xy | Total VI MSE Somewhere |
| ZPBLCN | Moist | m | xy | boundary layer depth |
| ZLCL | Moist | m | xy | lifting condensation level |
| ZLFC | Moist | m | xy | level of free convection |
| ZCBL | Moist | m | xy | height of cloud base layer |
| MXDIAM | Moist | m | xy | diameter of largest RAS plume |
| RH600 | Moist | kgkg | xy | rh at 600mb |
| Q600 | Moist | kgkg | xy | q at 600mb |
| QCBL | Moist | kgkg | xy | q at cloud base level |
| CNV_FRC | Moist |  | xy | convective fraction |
| RAS_TIME | Moist | s | xy | timescale for RAS plumes |
| RAS_TRG | Moist |  | xy | rh trigger for RAS plumes |
| RAS_TOKI | Moist |  | xy | tokioka factor for RAS plumes |
| RAS_PBL | Moist |  | xy | pbl fraction for RAS plumes |
| RAS_WFN | Moist |  | xy | RAS work function before scaling |
| ENTLAM | Moist | m-1 | xyz | entrainment parameter |
| QLCN | Moist | 1 | xyz | mass fraction of convective cloud liquid water |
| QICN | Moist | 1 | xyz | mass fraction of convective cloud ice water |
| CLLS | Moist | 1 | xyz | large scale cloud volume fraction |
| CLCN | Moist | 1 | xyz | convective cloud volume fraction |
| RH1 | Moist | 1 | xyz | relative humidity before moist |
| RH2 | Moist | 1 | xyz | relative humidity after moist |
| TH_moist | Moist | K | xyz | potential temp before moist |
| Q_moist | Moist | kg kg-1 | xyz | specific humidity before moist |
| KCBL_moist | Moist | 1 | xy | KCBL before moist |
| ctop_moist | Moist | 1 | xy | ctop after ras |
| TS_moist | Moist | K | xy | surface temp before moist |
| KHu_moist | Moist | 1 | xy | upper index where Kh greater than 2 |
| KHl_moist | Moist | 1 | xy | lower index where Kh greater than 2 |
| KHX | Moist | m+2 s-1 | xyz | scalar diffusivity for pbl clouds |
| DTSX | Moist | 1 | xy | dts for pbl clouds |
| RHX | Moist | 1 | xyz | relative humidity after PDF |
| REVSU_CN | Moist | kg kg-1 s-1 | xyz | evap subl of convective precipitation |
| REVSU_LSAN | Moist | kg kg-1 s-1 | xyz | evap subl of non convective precipitation |
| REV_CN | Moist | kg kg-1 s-1 | xyz | evaporation of convective precipitation |
| REV_SC | Moist | kg kg-1 s-1 | xyz | evaporation of shallow precipitation |
| REV_AN | Moist | kg kg-1 s-1 | xyz | evaporation of anvil precipitation |
| REV_LS | Moist | kg kg-1 s-1 | xyz | evaporation of nonanvil large scale precipitation |
| RSU_CN | Moist | kg kg-1 s-1 | xyz | sublimation of convective precipitation |
| RSU_SC | Moist | kg kg-1 s-1 | xyz | sublimation of shallow precipitation |
| RSU_AN | Moist | kg kg-1 s-1 | xyz | sublimation of anvil precipitation |
| RSU_LS | Moist | kg kg-1 s-1 | xyz | sublimation of nonanvil large scale precipitation |
| ACR_TOT | Moist | kg kg-1 s-1 | xyz | total accretion of precipitation |
| ACRLL_CN | Moist | kg kg-1 s-1 | xyz | liq liq accretion of convective precipitation |
| ACRLL_SC | Moist | kg kg-1 s-1 | xyz | liq liq accretion of shallow precipitation |
| ACRLL_AN | Moist | kg kg-1 s-1 | xyz | liq liq accretion of anvil precipitation |
| ACRLL_LS | Moist | kg kg-1 s-1 | xyz | liq liq accretion of nonanvil large scale precipitation |
| ACRIL_CN | Moist | kg kg-1 s-1 | xyz | ice liq accretion of convective precipitation |
| ACRIL_SC | Moist | kg kg-1 s-1 | xyz | ice liq accretion of shallow convective precipitation |
| ACRIL_AN | Moist | kg kg-1 s-1 | xyz | ice liq accretion of anvil precipitation |
| ACRIL_LS | Moist | kg kg-1 s-1 | xyz | ice liq accretion of nonanvil large scale precipitation |
| PFI_CN | Moist | kg m-2 s-1 | xyz | 3D flux of ice convective precipitation |
| PFI_SC | Moist | kg m-2 s-1 | xyz | 3D flux of ice shallow convective precipitation |
| PFI_AN | Moist | kg m-2 s-1 | xyz | 3D flux of ice anvil precipitation |
| PFI_LS | Moist | kg m-2 s-1 | xyz | 3D flux of ice nonanvil large scale precipitation |
| PFI_LSAN | Moist | kg m-2 s-1 | xyz | 3D flux of ice nonconvective precipitation |
| PFL_CN | Moist | kg m-2 s-1 | xyz | 3D flux of liquid convective precipitation |
| PFL_SC | Moist | kg m-2 s-1 | xyz | 3D flux of liquid shallow convective precipitation |
| PFL_AN | Moist | kg m-2 s-1 | xyz | 3D flux of liquid anvil precipitation |
| PFL_LS | Moist | kg m-2 s-1 | xyz | 3D flux of liquid nonanvil large scale precipitation |
| PFL_LSAN | Moist | kg m-2 s-1 | xyz | 3D flux of liquid nonconvective precipitation |
| DPDTMST | Moist | Pa s-1 | xyz | layer pressure thickness tendency from moist |
| DCNVL | Moist | kg kg-1 s-1 | xyz | convective source of cloud liq |
| DCNVI | Moist | kg kg-1 s-1 | xyz | convective source of cloud ice |
| DLPDF | Moist | kg kg-1 s-1 | xyz | pdf source sink of cloud liq |
| DIPDF | Moist | kg kg-1 s-1 | xyz | pdf source sink of cloud ice |
| DLFIX | Moist | kg kg-1 s-1 | xyz | fix source sink of cloud liq |
| DIFIX | Moist | kg kg-1 s-1 | xyz | fix source sink of cloud ice |
| AUT | Moist | kg kg-1 s-1 | xyz | autoconv sink of cloud liq |
| EVAPC | Moist | kg kg-1 s-1 | xyz | evaporation of cloud liq |
| SDM | Moist | kg kg-1 s-1 | xyz | sedimentation sink of cloud ice |
| VFALLICE_AN | Moist | m s-1 | xyz | autoconversion fall velocity of anvil snow |
| VFALLICE_LS | Moist | m s-1 | xyz | autoconversion fall velocity of largescale snow |
| VFALLWAT_AN | Moist | m s-1 | xyz | autoconversion fall velocity of anvil rain |
| VFALLWAT_LS | Moist | m s-1 | xyz | autoconversion fall velocity of largescale rain |
| VFALLRN_AN | Moist | m s-1 | xyz | reevaporation fall velocity of anvil rain |
| VFALLRN_LS | Moist | m s-1 | xyz | reevaporation fall velocity of largescale rain |
| VFALLRN_CN | Moist | m s-1 | xyz | reevaporation fall velocity of convective rain |
| VFALLRN_SC | Moist | m s-1 | xyz | reevaporation fall velocity of shallow rain |
| VFALLSN_AN | Moist | m s-1 | xyz | reevaporation fall velocity of anvil snow |
| VFALLSN_LS | Moist | m s-1 | xyz | reevaporation fall velocity of largescale snow |
| VFALLSN_CN | Moist | m s-1 | xyz | reevaporation fall velocity of convective snow |
| VFALLSN_SC | Moist | m s-1 | xyz | reevaporation fall velocity of shallow snow |
| SUBLC | Moist | kg kg-1 s-1 | xyz | sublimation of cloud ice |
| FRZ_TT | Moist | kg kg-1 s-1 | xyz | freezing of cloud condensate |
| FRZ_PP | Moist | kg kg-1 s-1 | xyz | freezing of precip condensate |
| PFRZ | Moist | 1 | xyz | Probability of freezing of aerosol part |
| PFLCNMOVE | Moist | kg kg-1 s-1 | xyz | moved source of cnv rain |
| PFICNMOVE | Moist | kg kg-1 s-1 | xyz | moved source of cnv snow |
| CU2DRAINMOVE | Moist | kg kg-1 s-1 | xy | moved 2d source of cnv rain |
| CU2DSNOWMOVE | Moist | kg kg-1 s-1 | xy | moved 2d source of cnv snow |
| PDFLZ | Moist | kg m-2 s-1 | xy | statistical source of cloud water |
| PDFIZ | Moist | kg m-2 s-1 | xy | statistical source of cloud ice |
| CNVRNZ | Moist | kg m-2 s-1 | xy | convective production of rain water |
| CNVLZ | Moist | kg m-2 s-1 | xy | convective source of cloud water |
| CNVIZ | Moist | kg m-2 s-1 | xy | convective source of cloud ice |
| EVPCZ | Moist | kg m-2 s-1 | xy | evaporation loss of cloud water |
| SUBCZ | Moist | kg m-2 s-1 | xy | sublimation loss of cloud ice |
| EVPPZ | Moist | kg m-2 s-1 | xy | evaporation loss of precip water |
| SUBPZ | Moist | kg m-2 s-1 | xy | sublimation loss of precip ice |
| AUTZ | Moist | kg m-2 s-1 | xy | autoconversion loss of cloud water |
| SDMZ | Moist | kg m-2 s-1 | xy | sedimentation loss of cloud ice |
| COLLLZ | Moist | kg m-2 s-1 | xy | accretion loss of cloud water to rain |
| COLLIZ | Moist | kg m-2 s-1 | xy | accretion loss of cloud water to snow |
| FRZCZ | Moist | kg m-2 s-1 | xy | net freezing of cloud condensate |
| FRZPZ | Moist | kg m-2 s-1 | xy | net freezing of precip condensate |
| RCCODE | Moist | codes | xyz | Convection return codes |
| TRIEDLV | Moist | 0 or 1 | xyz | Tested for convection at this level |
| QVRAS | Moist | kg kg-1 | xyz | water vapor after ras |
| THRAS | Moist | K | xyz | potential temperature after ras |
| URAS | Moist | m s-1 | xyz | eastward wind after ras |
| VRAS | Moist | m s-1 | xyz | northward wind after ras |
| THOI | Moist | K | xyz | potential temperature before ras |
| QHOI | Moist | kg kg-1 | xyz | specific humidity before ras |
| QSSI | Moist | kg kg-1 | xyz | saturation specific humidity before ras |
| DQSI | Moist | kg kg-1 K-1 | xyz | deriv sat specific humidity wrt t before ras |
| PLEI | Moist | Pa | xyz | air pressure before ras |
| TPERTI | Moist | K | xy | temperature perturbation before ras |
| KCBLI | Moist | 1 | xy | cloud base layer before ras |
| QX0 | Moist | kg kg-1 | xyz | specific humidity |
| QLLSX0 | Moist | kg kg-1 | xyz | initial mass fraction of large scale cloud liquid water |
| QLLSX1 | Moist | kg kg-1 | xyz | final mass fraction of large scale cloud liquid water |
| QLCNX0 | Moist | kg kg-1 | xyz | initial mass fraction of convective cloud liquid water |
| QLCNX1 | Moist | kg kg-1 | xyz | final mass fraction of convective cloud liquid water |
| CLLSX0 | Moist | 1 | xyz | large scale cloud area fraction |
| CLCNX0 | Moist | 1 | xyz | convective cloud area fraction |
| QILSX0 | Moist | kg kg-1 | xyz | initial mass fraction of large scale cloud ice water |
| QILSX1 | Moist | kg kg-1 | xyz | final mass fraction of large scale cloud ice water |
| QICNX0 | Moist | kg kg-1 | xyz | initial mass fraction of convective cloud ice water |
| QICNX1 | Moist | kg kg-1 | xyz | final mass fraction of convective cloud ice water |
| QCCNX0 | Moist | kg kg-1 | xyz | initial mass fraction of convective cloud condensate |
| QCLSX0 | Moist | kg kg-1 | xyz | initial mass fraction of large scale cloud condensate |
| KHX0 | Moist | m+2 s-1 | xyz | scalar diffusivity |
| THX0 | Moist | K | xyz | potential temperature |
| UX0 | Moist | m s-1 | xyz | eastward wind |
| VX0 | Moist | m s-1 | xyz | northward wind |
| TSX0 | Moist | K | xy | surface temperature |
| FRLANDX0 | Moist | 1 | xy | areal land fraction |
| DDF_MFC | Moist | kg m-2 s-1 | xyz | Downdraft mass flux |
| DDF_RH1 | Moist | 1 | xyz | Downdraft in cloud RH before |
| DDF_RH2 | Moist | 1 | xyz | Downdraft in cloud RH after |
| DDF_TC | Moist | K | xyz | Temperature excess in DDF |
| DDF_QVC | Moist | kg kg-1 | xyz | Spec hum excess in DDF |
| DDF_BYNC | Moist | m s-2 | xyz | Buoyancy of DDF |
| DDF_MUPH | Moist | kg kg-1 s-1 | xyz | Downdraft moistening from evap subl |
| DDF_DQDT | Moist | kg kg-1 s-1 | xyz | Total Downdraft moistening |
| DDF_DTDT | Moist | K s-1 | xyz | Total Downdraft heating |
| DDF_ZSCALE | Moist | m | xy | vertical scale for downdraft |
| KEDISS | Moist | W m-2 | xyz | kinetic energy diss in RAS |
| KEMST | Moist | W m-2 | xy | vertically integrated kinetic energy tendency across moist |
| KEMST2 | Moist | W m-2 | xy | vertically integrated KE dissipation in RAS |
| DDUDT | Moist | kg m-2 s-1 | xy | dust tendency due to conv scav |
| DSSDT | Moist | kg m-2 s-1 | xy | sea salt tendency due to conv scav |
| DOCDT | Moist | kg m-2 s-1 | xy | organic carbon tendency due to conv scav |
| DBCDT | Moist | kg m-2 s-1 | xy | black carbon tendency due to conv scav |
| DSUDT | Moist | kg m-2 s-1 | xy | sulfate tendency due to conv scav |
| DDUDTcarma | Moist | kg m-2 s-1 | xy | carma dust tendency due to conv scav |
| DSSDTcarma | Moist | kg m-2 s-1 | xy | carma seasalt tendency due to conv scav |
| LFR | Moist | km-2 s-1 | xy | lightning flash rate |
| A1X1 | Moist | km-2 s-1 | xy | LFR Term number 1 |
| A2X2 | Moist | km-2 s-1 | xy | LFR Term number 2 |
| A3X3 | Moist | km-2 s-1 | xy | LFR Term number 3 |
| A4X4 | Moist | km-2 s-1 | xy | LFR Term number 4 |
| A5X5 | Moist | km-2 s-1 | xy | LFR Term number 5 |
| THMOIST | Moist | K | xyz | potential temperature after all of moist |
| SMOIST | Moist | m+2 s-2 | xyz | dry static energy after all of moist |
| SMAX_LIQ | Moist | % | xyz | Maximum incloud supersaturation for liquid |
| WSUB | Moist | m s-1 | xyz | Subgrid Scale in-cloud vertical velocity |
| CCN01 | Moist | m-3 | xyz | CCN conc at 0.1 % supersaturation (grid avg) |
| CCN04 | Moist | m-3 | xyz | CCN conc at 0.4 % supersaturation (grid avg) |
| CCN1 | Moist | m-3 | xyz | CCN conc at 1.0 % supersaturation (grid avg) |
| SMAX_ICE | Moist | % | xyz | Maximum incloud supersaturation for ice |
| CDNC_NUC | Moist | m-3 | xyz | Nucleated cloud droplet concentration (grid avg) |
| INC_NUC | Moist | m-3 | xyz | Nucleated ice crystal concentration (grid avg) |
| NCPL_VOL | Moist | m-3 | xyz | particle number for liquid cloud |
| NCPI_VOL | Moist | m-3 | xyz | particle number for ice cloud |
| SO4 | Moist | m-3 | xyz | Sulfate number conc. |
| ORG | Moist | m-3 | xyz | Organic number conc. (hydrophilic) |
| BCARBON | Moist | m-3 | xyz | Black carbon number conc. (hydrophilic) |
| DUST | Moist | m-3 | xyz | Total dust number conc |
| SEASALT | Moist | m-3 | xyz | Total sea number conc |
| NHET_NUC | Moist | m-3 | xyz | Nucleated ice crystal concentration by het freezing (grid avg) |
| NLIM_NUC | Moist | m-3 | xyz | Limiting IN concentration allowing hom freezing |
| SAT_RAT | Moist | 1 | xyz | saturation ratio after moist |
| NSNOW | Moist | m-3 | xyz | Snow number concentration |
| NRAIN | Moist | m-3 | xyz | Rain number concentration |
| DQVDT_micro | Moist | kg kg-1 s-1 | xyz | Q tendency due to microphysics |
| DQLDT_micro | Moist | kg kg-1 s-1 | xyz | QL tendency due to microphysics |
| DQIDT_micro | Moist | kg kg-1 s-1 | xyz | QI tendency due to microphysics |
| DQRDT_micro | Moist | kg kg-1 s-1 | xyz | QR tendency due to microphysics |
| DQSDT_micro | Moist | kg kg-1 s-1 | xyz | QS tendency due to microphysics |
| DQGDT_micro | Moist | kg kg-1 s-1 | xyz | QG tendency due to microphysics |
| DQADT_micro | Moist | kg kg-1 s-1 | xyz | QA tendency due to microphysics |
| DTDT_micro | Moist | K s-1 | xyz | T tendency due to microphysics |
| DUDT_micro | Moist | m s-2 | xyz | U tendency due to microphysics |
| DVDT_micro | Moist | m s-2 | xyz | V tendency due to microphysics |
| TVQX1 | Moist | kg m-2 | xy | Total Water Substance bef macro |
| TVQX2 | Moist | kg m-2 | xy | Total Water Substance bef micro |
| RL_MASK | Moist | m | xyz | volumetric liquid cloud particle volume radius |
| RI_MASK | Moist | m | xyz | volumetric ice cloud particle volume radius |
| KAPPA | Moist | 1 | xyz | kappa parameter for activation |
| CFLIQ | Moist | 1 | xyz | liquid cloud area fraction (LS) |
| CFICE | Moist | 1 | xyz | ice cloud area fraction (LS) |
| RHICE | Moist | 1 | xyz | Relative humidity wrt ice |
| RHLIQ | Moist | 1 | xyz | Relative humidity wrt liquid |
| SC_ICE | Moist | 1 | xyz | Effective Freezing RHi |
| NHET_IMM | Moist | m-3 | xyz | Immersion IN |
| NHET_DEP | Moist | m-3 | xyz | Deposition IN |
| DUST_IMM | Moist | m-3 | xyz | Immersion IN from dust |
| DUST_DEP | Moist | m-3 | xyz | deposition IN from dust |
| SCF | Moist | 1 | xyz | Supercooled cloud fraction |
| SCF_ALL | Moist | 1 | xyz | Supercooled cloud fraction including snow and rain |
| SIGW_GW | Moist | m2 s-2 | xyz | Subgrid Scale vertical velocity variance from GW |
| SIGW_CNV | Moist | m2 s-2 | xyz | Subgrid Scale vertical velocity variance from convection |
| SIGW_TURB | Moist | m2 s-2 | xyz | Subgrid Scale vertical velocity variance from turbulence |
| SIGW_RC | Moist | m s-1 | xyz | Mean subgrid Scale vertical velocity from rad cooling |
| CNV_FICE | Moist | 1 | xyz | Ice fraction in convective tower |
| CNV_NDROP | Moist | m-3 | xyz | Droplet number conc. in conv. detrainment |
| CNV_NICE | Moist | m-3 | xyz | Ice crystal number conc. in conv. detrainment |
| SC_NDROP | Moist | m-3 | xyz | Droplet number conc. in shallow detrainment |
| SC_NICE | Moist | m-3 | xyz | Ice crystal number conc. in shallow detrainment |
| RHCmicro | Moist | 1 | xyz | Corrected RHc after micro |
| CCNCOLUMN | Moist | m-2 | xy | Vertically integrated CCN at 1% ssat |
| NDCOLUMN | Moist | m-2 | xy | Vertically integrated NCPL |
| NCCOLUMN | Moist | m-2 | xy | Vertically integrated NCPI |
| BERG | Moist | Kg Kg-1 s-1 | xyz | ice mixing ration tendency due to Bergeron process |
| BERGS | Moist | Kg Kg-1 s-1 | xyz | Snow mixing ration tendency due to Bergeron process |
| MELT | Moist | Kg Kg-1 s-1 | xyz | Melting of cloud ice |
| QCRES | Moist | Kg Kg-1 s-1 | xyz | Residual cloud tendency in micro |
| QIRES | Moist | Kg Kg-1 s-1 | xyz | Residual ice cloud tendency in micro |
| AUTICE | Moist | kg kg-1 s-1 | xyz | autoconv sink of cloud ice |
| DT_RASP | Moist | K s-1 | xyz | T tendency from ras precip |
| DNHET_IMM | Moist | Kg-1 s-1 | xyz | Ice number tendency due to immersion freezing |
| DNHET_CT | Moist | Kg-1 s-1 | xyz | Ice number tendency due to contact freezing |
| DTDT_macro | Moist | K s-1 | xyz | T tendency due to macrophysics |
| DTDT_moist | Moist | K s-1 | xyz | T tendency due to moist |
| DTDTCN | Moist | K s-1 | xyz | T tendency due to convection |
| FRZPP_LS | Moist | K s-1 | xyz | Tendency in T from micro precip freezing |
| SNOWMELT_LS | Moist | K s-1 | xyz | Tendency in T from micro snow melting |
| DNCNUC | Moist | m-3 s-1 | xyz | Ice number tendency due to nucleation on aerosol |
| DNCHMSPLIT | Moist | m-3 s-1 | xyz | Ice number tendency due to H-M splittering |
| DNCSUBL | Moist | m-3 s-1 | xyz | Ice number tendency due to sublimation |
| DNCAUTICE | Moist | m-3 s-1 | xyz | Ice number tendency due to autoconversion to snow |
| DNCACRIS | Moist | m-3 s-1 | xyz | Ice number tendency due to accretion by snow |
| DNCCNV | Moist | m-3 s-1 | xyz | Ice crystal number tendency from convective detrainment |
| DNDCCN | Moist | m-3 s-1 | xyz | Cloud droplet number tendency due to activation |
| DNDACRLS | Moist | m-3 s-1 | xyz | Cloud droplet number tendency due to accretion by snow |
| DNDEVAPC | Moist | m-3 s-1 | xyz | Cloud droplet number tendency due to evaporation |
| DNDACRLR | Moist | m-3 s-1 | xyz | Cloud droplet number tendency due to accretion by rain |
| DNDAUTLIQ | Moist | m-3 s-1 | xyz | Cloud droplet number tendency due to autoconversion |
| DNDCNV | Moist | m-3 s-1 | xyz | Cloud droplet number tendency from convective detrainment |
| CLDREFFL_TOP | Moist | m | xy | Droplet effective radius at cloud top |
| CLDREFFI_TOP | Moist | m | xy | ice crystal effective radius at cloud top |
| NCPL_TOP | Moist | m-3 | xy | Grid-averaged NCPL at cloud top |
| NCPI_TOP | Moist | m-3 | xy | Grid-averaged NCPI at cloud top |
| NCPL_CLDBASE | Moist | m-3 | xy | IN-CLOUD NCPL at cloud base |
| LWC | Moist | kg m-3 | xyz | liquid water content |
| IWC | Moist | kg m-3 | xyz | ice water content |
| QCVAR_EXP | Moist | 1 | xy | inverse relative variance of cloud water |
| LTS | Moist | K | xy | Lower tropospheric stability |
| EIS | Moist | K | xy | Estimated Inversion Strength |
| RAS_ALPHA | Moist | 1 | xyz | RAS relaxation parameter |
| RAS_TAU | Moist | 1 | xyz | RAS total relaxation timescale |
| DNDDT | Moist | m-3 s-1 | xyz | total liq droplet number tendency due to moist |
| DNCDT | Moist | m-3 s-1 | xyz | total ice crystal number tendency due to moist |
| DTRDT_GF | Moist | kg kg-1 s-1 | xyz | tendency of tracer due GF |
| DQDT_GF | Moist | kg kg-1 s-1 | xyz | tendency of spec humidity due GF |
| DTDT_GF | Moist | K s-1 | xyz | tendency of temp due GF |
| MUPDP | Moist | kg m-2 s-1 | xyz | Mass flux deep GF |
| MUPSH | Moist | kg m-2 s-1 | xyz | Mass flux shallow GF |
| MUPMD | Moist | kg m-2 s-1 | xyz | Mass flux congestus GF |
| MFDP | Moist | kg m-2 s-1 | xy | mass flux cloud base deep GF |
| MFSH | Moist | kg m-2 s-1 | xy | mass flux cloud base shal GF |
| MFMD | Moist | kg m-2 s-1 | xy | mass flux cloud base mid GF |
| ERRDP | Moist | 1 | xy | convection code deep GF |
| ERRSH | Moist | 1 | xy | convection code shallow GF |
| ERRMD | Moist | 1 | xy | convection code mid GF |
| AA0 | Moist | J kg-1 | xy | cloud work function 0 |
| AA1 | Moist | J kg-1 | xy | cloud work function 1 |
| AA2 | Moist | J kg-1 | xy | cloud work function 2 |
| AA3 | Moist | J kg-1 | xy | cloud work function 3 |
| AA1_CIN | Moist | J kg-1 | xy | cloud work function CIN |
| AA1_BL | Moist | J kg-1 s-1 | xy | Bound layer AA1 |
| TAU_BL | Moist | s | xy | Bound layer time scale |
| TAU_EC | Moist | s | xy | cape removal time scale |
| NACTL | Moist | m-3 | xyz | activ aero \# conc liq phase for 1-mom |
| NACTI | Moist | m-3 | xyz | activ aero \# conv ice phase for 1-mom |
| NH3MASS | NI | kgkg | xyz | Ammonia Mass Mixing Ratio ENSEMBLE |
| NH4MASS | NI | kgkg | xyz | Ammonium Aerosol Mass Mixing Ratio ENSEMBLE |
| NIMASS | NI | kgkg | xyz | Nitrate Mass Mixing Ratio ENSEMBLE |
| NIMASS25 | NI | kgkg | xyz | Nitrate Mass Mixing Ratio \[PM2.5\] ENSEMBLE |
| HNO3CONC | NI | kg m-3 | xyz | Nitric Acid Mass Concentration ENSEMBLE |
| NH3CONC | NI | kg m-3 | xyz | Ammonia Mass Concentration ENSEMBLE |
| NH4CONC | NI | kg m-3 | xyz | Ammonium Mass Concentration ENSEMBLE |
| NICONC | NI | kg m-3 | xyz | Nitrate Mass Concentration ENSEMBLE |
| NICONC25 | NI | kg m-3 | xyz | Nitrate Mass Concentration \[PM2.5\] ENSEMBLE |
| NIEXTCOEF | NI | m-1 | xyz | Nitrate Extinction Coefficient \[550 nm\] ENSEMBLE |
| NISCACOEF | NI | m-1 | xyz | Nitrate Scattering Coefficient \[550 nm\] ENSEMBLE |
| NIPNO3AQ | NI | kg m-2 s-1 | xy | Nitrate Production from Aqueous Chemistry ENSEMBLE |
| NIPNH4AQ | NI | kg m-2 s-1 | xy | Ammonium Production from Aqueous Chemistry ENSEMBLE |
| NIPNH3AQ | NI | kg m-2 s-1 | xy | Ammonia Change from Aqueous Chemistry ENSEMBLE |
| NIHT001 | NI | kg m-2 s-1 | xy | Nitrate Production from Het Chem Bin 001 ENSEMBLE |
| NIHT002 | NI | kg m-2 s-1 | xy | Nitrate Production from Het Chem Bin 002 ENSEMBLE |
| NIHT003 | NI | kg m-2 s-1 | xy | Nitrate Production from Het Chem Bin 003 ENSEMBLE |
| NISD001 | NI | kg m-2 s-1 | xy | Nitrate Sedimentation Bin 001 ENSEMBLE |
| NISD002 | NI | kg m-2 s-1 | xy | Nitrate Sedimentation Bin 002 ENSEMBLE |
| NISD003 | NI | kg m-2 s-1 | xy | Nitrate Sedimentation Bin 003 ENSEMBLE |
| NIDP001 | NI | kg m-2 s-1 | xy | Nitrate Dry Deposition Bin 001 ENSEMBLE |
| NIDP002 | NI | kg m-2 s-1 | xy | Nitrate Dry Deposition Bin 002 ENSEMBLE |
| NIDP003 | NI | kg m-2 s-1 | xy | Nitrate Dry Deposition Bin 003 ENSEMBLE |
| NIWT001 | NI | kg m-2 s-1 | xy | Nitrate Wet Deposition Bin 001 ENSEMBLE |
| NIWT002 | NI | kg m-2 s-1 | xy | Nitrate Wet Deposition Bin 002 ENSEMBLE |
| NIWT003 | NI | kg m-2 s-1 | xy | Nitrate Wet Deposition Bin 003 ENSEMBLE |
| NISV001 | NI | kg m-2 s-1 | xy | Nitrate Convective Scavenging Bin 001 ENSEMBLE |
| NISV002 | NI | kg m-2 s-1 | xy | Nitrate Convective Scavenging Bin 002 ENSEMBLE |
| NISV003 | NI | kg m-2 s-1 | xy | Nitrate Convective Scavenging Bin 003 ENSEMBLE |
| NH3EM | NI | kg m-2 s-1 | xy | Ammonia Emission ENSEMBLE |
| NH3DP | NI | kg m-2 s-1 | xy | Ammonia Dry Deposition ENSEMBLE |
| NH3WT | NI | kg m-2 s-1 | xy | Ammonia Wet Deposition ENSEMBLE |
| NH3SV | NI | kg m-2 s-1 | xy | Ammonia Convective Scavenging ENSEMBLE |
| NH4SD | NI | kg m-2 s-1 | xy | Ammonium Settling ENSEMBLE |
| NH4DP | NI | kg m-2 s-1 | xy | Ammonium Dry Deposition ENSEMBLE |
| NH4WT | NI | kg m-2 s-1 | xy | Ammonium Wet Deposition ENSEMBLE |
| NH4SV | NI | kg m-2 s-1 | xy | Ammonium Convective Scavenging ENSEMBLE |
| HNO3SMASS | NI | kg m-3 | xy | Nitric Acid Surface Mass Concentration ENSEMBLE |
| NH3SMASS | NI | kg m-3 | xy | Ammonia Surface Mass Concentration ENSEMBLE |
| NH4SMASS | NI | kg m-3 | xy | Ammonium Surface Mass Concentration ENSEMBLE |
| NISMASS | NI | kg m-3 | xy | Nitrate Surface Mass Concentration ENSEMBLE |
| NISMASS25 | NI | kg m-3 | xy | Nitrate Surface Mass Concentration \[PM2.5\] ENSEMBLE |
| HNO3CMASS | NI | kg m-3 | xy | Nitric Acid Column Mass Density ENSEMBLE |
| NH3CMASS | NI | kg m-3 | xy | Ammonia Column Mass Density ENSEMBLE |
| NH4CMASS | NI | kg m-3 | xy | Ammonium Column Mass Density ENSEMBLE |
| NICMASS | NI | kg m-2 | xy | Nitrate Column Mass Density ENSEMBLE |
| NICMASS25 | NI | kg m-2 | xy | Nitrate Column Mass Density \[PM2.5\] ENSEMBLE |
| NIEXTTFM | NI | 1 | xy | Nitrate Extinction AOT \[550 nm\] - PM 1.0 um ENSEMBLE |
| NISCATFM | NI | 1 | xy | Nitrate Scattering AOT \[550 nm\] - PM 1.0 um ENSEMBLE |
| NIEXTT25 | NI | 1 | xy | Nitrate Extinction AOT \[550 nm\] - PM 2.5 um ENSEMBLE |
| NISCAT25 | NI | 1 | xy | Nitrate Scattering AOT \[550 nm\] - PM 2.5 um ENSEMBLE |
| NIEXTTAU | NI | 1 | xy | Nitrate Extinction AOT \[550 nm\] ENSEMBLE |
| NISCATAU | NI | 1 | xy | Nitrate Scattering AOT \[550 nm\] ENSEMBLE |
| NIANGSTR | NI | 1 | xy | Nitrate Angstrom parameter \[470-870 nm\] ENSEMBLE |
| NIFLUXU | NI | kg m-1 s-1 | xy | Nitrate column u-wind mass flux ENSEMBLE |
| NIFLUXV | NI | kg m-1 s-1 | xy | Nitrate column v-wind mass flux ENSEMBLE |
| O3 | O3 | kg kg-1 | xyz | Ozone mass mixing ratio |
| OX | O3 | mol mol-1 | xyz | Ozone volume mixing ratio |
| O3DDV | O3 | m s-1 | xy | Dry deposition speed |
| O3PPMV | O3 | ppmv | xyz | Ozone |
| O3TOT | O3 | Dobsons | xy | Total ozone |
| O3DDP | O3 | kg m-2 s-1 | xy | Ozone dry deposition |
| DO3DT | O3 | kg kg-1 s-1 | xyz | Ozone tendency |
| OX_TEND | O3 | mol mol-1 s-1 | xyz | tendency of odd oxygen mixing ratio due to chemistry |
| OCMASS | OC | kg kg-1 | xyz | Organic Carbon Mass Mixing Ratio ENSEMBLE |
| OCCONC | OC | kg m-3 | xyz | Organic Carbon Mass Concentration ENSEMBLE |
| OCEXTCOEF | OC | m-1 | xyz | Organic Carbon Ext. Coefficient \[550 nm\] ENSEMBLE |
| OCSCACOEF | OC | m-1 | xyz | Organic Carbon Scatt. Coefficient \[550 nm\] ENSEMBLE |
| OCEM001 | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 001 ENSEMBLE |
| OCEM002 | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 002 ENSEMBLE |
| OCSD001 | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 001 ENSEMBLE |
| OCSD002 | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 002 ENSEMBLE |
| OCDP001 | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 001 ENSEMBLE |
| OCDP002 | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 002 ENSEMBLE |
| OCWT001 | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 001 ENSEMBLE |
| OCWT002 | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 002 ENSEMBLE |
| OCSV001 | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 001 ENSEMBLE |
| OCSV002 | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 002 ENSEMBLE |
| OCHYPHIL | OC | kg m-2 s-1 | xy | Organic Carbon Hydrophobic to Hydrophilic ENSEMBLE |
| OCEMAN | OC | kg m-2 s-1 | xy | Organic Carbon Anthropogenic Emissions ENSEMBLE |
| OCEMBB | OC | kg m-2 s-1 | xy | Organic Carbon Biomass Burning Emissions ENSEMBLE |
| OCEMBF | OC | kg m-2 s-1 | xy | Organic Carbon Biofuel Emissions ENSEMBLE |
| OCEMBG | OC | kg m-2 s-1 | xy | Organic Carbon Biogenic Emissions ENSEMBLE |
| OCPSOA | OC | kg m-2 s-1 | xy | Organic Carbon SOA Production ENSEMBLE |
| OCSMASS | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration ENSEMBLE |
| OCCMASS | OC | kg m-2 | xy | Organic Carbon Column Mass Density ENSEMBLE |
| OCEXTTAU | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] ENSEMBLE |
| OCSCATAU | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] ENSEMBLE |
| OCANGSTR | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] ENSEMBLE |
| OCFLUXU | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux ENSEMBLE |
| OCFLUXV | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux ENSEMBLE |
| OCMASSbiob | OC | kg kg-1 | xyz | Organic Carbon Mass Mixing Ratio biob |
| OCCONCbiob | OC | kg m-3 | xyz | Organic Carbon Mass Concentration biob |
| OCEXTCOEFbiob | OC | m-1 | xyz | Organic Carbon Ext. Coefficient \[550 nm\] biob |
| OCSCACOEFbiob | OC | m-1 | xyz | Organic Carbon Scatt. Coefficient \[550 nm\] biob |
| OCEM001biob | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 001 biob |
| OCEM002biob | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 002 biob |
| OCSD001biob | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 001 biob |
| OCSD002biob | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 002 biob |
| OCDP001biob | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 001 biob |
| OCDP002biob | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 002 biob |
| OCWT001biob | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 001 biob |
| OCWT002biob | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 002 biob |
| OCSV001biob | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 001 biob |
| OCSV002biob | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 002 biob |
| OCHYPHILbiob | OC | kg m-2 s-1 | xy | Organic Carbon Hydrophobic to Hydrophilic biob |
| OCEMANbiob | OC | kg m-2 s-1 | xy | Organic Carbon Anthropogenic Emissions biob |
| OCEMBBbiob | OC | kg m-2 s-1 | xy | Organic Carbon Biomass Burning Emissions biob |
| OCEMBFbiob | OC | kg m-2 s-1 | xy | Organic Carbon Biofuel Emissions biob |
| OCEMBGbiob | OC | kg m-2 s-1 | xy | Organic Carbon Biogenic Emissions biob |
| OCPSOAbiob | OC | kg m-2 s-1 | xy | Organic Carbon SOA Production biob |
| OCSMASSbiob | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration biob |
| OCCMASSbiob | OC | kg m-2 | xy | Organic Carbon Column Mass Density biob |
| OCEXTTAUbiob | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] biob |
| OCSCATAUbiob | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] biob |
| OCANGSTRbiob | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] biob |
| OCFLUXUbiob | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux biob |
| OCFLUXVbiob | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux biob |
| OCMASSanth | OC | kg kg-1 | xyz | Organic Carbon Mass Mixing Ratio anth |
| OCCONCanth | OC | kg m-3 | xyz | Organic Carbon Mass Concentration anth |
| OCEXTCOEFanth | OC | m-1 | xyz | Organic Carbon Ext. Coefficient \[550 nm\] anth |
| OCSCACOEFanth | OC | m-1 | xyz | Organic Carbon Scatt. Coefficient \[550 nm\] anth |
| OCEM001anth | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 001 anth |
| OCEM002anth | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 002 anth |
| OCSD001anth | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 001 anth |
| OCSD002anth | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 002 anth |
| OCDP001anth | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 001 anth |
| OCDP002anth | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 002 anth |
| OCWT001anth | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 001 anth |
| OCWT002anth | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 002 anth |
| OCSV001anth | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 001 anth |
| OCSV002anth | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 002 anth |
| OCHYPHILanth | OC | kg m-2 s-1 | xy | Organic Carbon Hydrophobic to Hydrophilic anth |
| OCEMANanth | OC | kg m-2 s-1 | xy | Organic Carbon Anthropogenic Emissions anth |
| OCEMBBanth | OC | kg m-2 s-1 | xy | Organic Carbon Biomass Burning Emissions anth |
| OCEMBFanth | OC | kg m-2 s-1 | xy | Organic Carbon Biofuel Emissions anth |
| OCEMBGanth | OC | kg m-2 s-1 | xy | Organic Carbon Biogenic Emissions anth |
| OCPSOAanth | OC | kg m-2 s-1 | xy | Organic Carbon SOA Production anth |
| OCSMASSanth | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration anth |
| OCCMASSanth | OC | kg m-2 | xy | Organic Carbon Column Mass Density anth |
| OCEXTTAUanth | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] anth |
| OCSCATAUanth | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] anth |
| OCANGSTRanth | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] anth |
| OCFLUXUanth | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux anth |
| OCFLUXVanth | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux anth |
| OCMASSbsun | OC | kg kg-1 | xyz | Organic Carbon Mass Mixing Ratio bsun |
| OCCONCbsun | OC | kg m-3 | xyz | Organic Carbon Mass Concentration bsun |
| OCEXTCOEFbsun | OC | m-1 | xyz | Organic Carbon Ext. Coefficient \[550 nm\] bsun |
| OCSCACOEFbsun | OC | m-1 | xyz | Organic Carbon Scatt. Coefficient \[550 nm\] bsun |
| OCEM001bsun | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 001 bsun |
| OCEM002bsun | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 002 bsun |
| OCSD001bsun | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 001 bsun |
| OCSD002bsun | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 002 bsun |
| OCDP001bsun | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 001 bsun |
| OCDP002bsun | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 002 bsun |
| OCWT001bsun | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 001 bsun |
| OCWT002bsun | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 002 bsun |
| OCSV001bsun | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 001 bsun |
| OCSV002bsun | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 002 bsun |
| OCHYPHILbsun | OC | kg m-2 s-1 | xy | Organic Carbon Hydrophobic to Hydrophilic bsun |
| OCEMANbsun | OC | kg m-2 s-1 | xy | Organic Carbon Anthropogenic Emissions bsun |
| OCEMBBbsun | OC | kg m-2 s-1 | xy | Organic Carbon Biomass Burning Emissions bsun |
| OCEMBFbsun | OC | kg m-2 s-1 | xy | Organic Carbon Biofuel Emissions bsun |
| OCEMBGbsun | OC | kg m-2 s-1 | xy | Organic Carbon Biogenic Emissions bsun |
| OCPSOAbsun | OC | kg m-2 s-1 | xy | Organic Carbon SOA Production bsun |
| OCSMASSbsun | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration bsun |
| OCCMASSbsun | OC | kg m-2 | xy | Organic Carbon Column Mass Density bsun |
| OCEXTTAUbsun | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] bsun |
| OCSCATAUbsun | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] bsun |
| OCANGSTRbsun | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] bsun |
| OCFLUXUbsun | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux bsun |
| OCFLUXVbsun | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux bsun |
| OCMASSbmon | OC | kg kg-1 | xyz | Organic Carbon Mass Mixing Ratio bmon |
| OCCONCbmon | OC | kg m-3 | xyz | Organic Carbon Mass Concentration bmon |
| OCEXTCOEFbmon | OC | m-1 | xyz | Organic Carbon Ext. Coefficient \[550 nm\] bmon |
| OCSCACOEFbmon | OC | m-1 | xyz | Organic Carbon Scatt. Coefficient \[550 nm\] bmon |
| OCEM001bmon | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 001 bmon |
| OCEM002bmon | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 002 bmon |
| OCSD001bmon | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 001 bmon |
| OCSD002bmon | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 002 bmon |
| OCDP001bmon | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 001 bmon |
| OCDP002bmon | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 002 bmon |
| OCWT001bmon | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 001 bmon |
| OCWT002bmon | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 002 bmon |
| OCSV001bmon | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 001 bmon |
| OCSV002bmon | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 002 bmon |
| OCHYPHILbmon | OC | kg m-2 s-1 | xy | Organic Carbon Hydrophobic to Hydrophilic bmon |
| OCEMANbmon | OC | kg m-2 s-1 | xy | Organic Carbon Anthropogenic Emissions bmon |
| OCEMBBbmon | OC | kg m-2 s-1 | xy | Organic Carbon Biomass Burning Emissions bmon |
| OCEMBFbmon | OC | kg m-2 s-1 | xy | Organic Carbon Biofuel Emissions bmon |
| OCEMBGbmon | OC | kg m-2 s-1 | xy | Organic Carbon Biogenic Emissions bmon |
| OCPSOAbmon | OC | kg m-2 s-1 | xy | Organic Carbon SOA Production bmon |
| OCSMASSbmon | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration bmon |
| OCCMASSbmon | OC | kg m-2 | xy | Organic Carbon Column Mass Density bmon |
| OCEXTTAUbmon | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] bmon |
| OCSCATAUbmon | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] bmon |
| OCANGSTRbmon | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] bmon |
| OCFLUXUbmon | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux bmon |
| OCFLUXVbmon | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux bmon |
| OCMASSbtue | OC | kg kg-1 | xyz | Organic Carbon Mass Mixing Ratio btue |
| OCCONCbtue | OC | kg m-3 | xyz | Organic Carbon Mass Concentration btue |
| OCEXTCOEFbtue | OC | m-1 | xyz | Organic Carbon Ext. Coefficient \[550 nm\] btue |
| OCSCACOEFbtue | OC | m-1 | xyz | Organic Carbon Scatt. Coefficient \[550 nm\] btue |
| OCEM001btue | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 001 btue |
| OCEM002btue | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 002 btue |
| OCSD001btue | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 001 btue |
| OCSD002btue | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 002 btue |
| OCDP001btue | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 001 btue |
| OCDP002btue | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 002 btue |
| OCWT001btue | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 001 btue |
| OCWT002btue | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 002 btue |
| OCSV001btue | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 001 btue |
| OCSV002btue | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 002 btue |
| OCHYPHILbtue | OC | kg m-2 s-1 | xy | Organic Carbon Hydrophobic to Hydrophilic btue |
| OCEMANbtue | OC | kg m-2 s-1 | xy | Organic Carbon Anthropogenic Emissions btue |
| OCEMBBbtue | OC | kg m-2 s-1 | xy | Organic Carbon Biomass Burning Emissions btue |
| OCEMBFbtue | OC | kg m-2 s-1 | xy | Organic Carbon Biofuel Emissions btue |
| OCEMBGbtue | OC | kg m-2 s-1 | xy | Organic Carbon Biogenic Emissions btue |
| OCPSOAbtue | OC | kg m-2 s-1 | xy | Organic Carbon SOA Production btue |
| OCSMASSbtue | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration btue |
| OCCMASSbtue | OC | kg m-2 | xy | Organic Carbon Column Mass Density btue |
| OCEXTTAUbtue | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] btue |
| OCSCATAUbtue | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] btue |
| OCANGSTRbtue | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] btue |
| OCFLUXUbtue | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux btue |
| OCFLUXVbtue | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux btue |
| OCMASSbwed | OC | kg kg-1 | xyz | Organic Carbon Mass Mixing Ratio bwed |
| OCCONCbwed | OC | kg m-3 | xyz | Organic Carbon Mass Concentration bwed |
| OCEXTCOEFbwed | OC | m-1 | xyz | Organic Carbon Ext. Coefficient \[550 nm\] bwed |
| OCSCACOEFbwed | OC | m-1 | xyz | Organic Carbon Scatt. Coefficient \[550 nm\] bwed |
| OCEM001bwed | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 001 bwed |
| OCEM002bwed | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 002 bwed |
| OCSD001bwed | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 001 bwed |
| OCSD002bwed | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 002 bwed |
| OCDP001bwed | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 001 bwed |
| OCDP002bwed | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 002 bwed |
| OCWT001bwed | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 001 bwed |
| OCWT002bwed | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 002 bwed |
| OCSV001bwed | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 001 bwed |
| OCSV002bwed | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 002 bwed |
| OCHYPHILbwed | OC | kg m-2 s-1 | xy | Organic Carbon Hydrophobic to Hydrophilic bwed |
| OCEMANbwed | OC | kg m-2 s-1 | xy | Organic Carbon Anthropogenic Emissions bwed |
| OCEMBBbwed | OC | kg m-2 s-1 | xy | Organic Carbon Biomass Burning Emissions bwed |
| OCEMBFbwed | OC | kg m-2 s-1 | xy | Organic Carbon Biofuel Emissions bwed |
| OCEMBGbwed | OC | kg m-2 s-1 | xy | Organic Carbon Biogenic Emissions bwed |
| OCPSOAbwed | OC | kg m-2 s-1 | xy | Organic Carbon SOA Production bwed |
| OCSMASSbwed | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration bwed |
| OCCMASSbwed | OC | kg m-2 | xy | Organic Carbon Column Mass Density bwed |
| OCEXTTAUbwed | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] bwed |
| OCSCATAUbwed | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] bwed |
| OCANGSTRbwed | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] bwed |
| OCFLUXUbwed | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux bwed |
| OCFLUXVbwed | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux bwed |
| OCMASSbthu | OC | kg kg-1 | xyz | Organic Carbon Mass Mixing Ratio bthu |
| OCCONCbthu | OC | kg m-3 | xyz | Organic Carbon Mass Concentration bthu |
| OCEXTCOEFbthu | OC | m-1 | xyz | Organic Carbon Ext. Coefficient \[550 nm\] bthu |
| OCSCACOEFbthu | OC | m-1 | xyz | Organic Carbon Scatt. Coefficient \[550 nm\] bthu |
| OCEM001bthu | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 001 bthu |
| OCEM002bthu | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 002 bthu |
| OCSD001bthu | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 001 bthu |
| OCSD002bthu | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 002 bthu |
| OCDP001bthu | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 001 bthu |
| OCDP002bthu | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 002 bthu |
| OCWT001bthu | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 001 bthu |
| OCWT002bthu | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 002 bthu |
| OCSV001bthu | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 001 bthu |
| OCSV002bthu | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 002 bthu |
| OCHYPHILbthu | OC | kg m-2 s-1 | xy | Organic Carbon Hydrophobic to Hydrophilic bthu |
| OCEMANbthu | OC | kg m-2 s-1 | xy | Organic Carbon Anthropogenic Emissions bthu |
| OCEMBBbthu | OC | kg m-2 s-1 | xy | Organic Carbon Biomass Burning Emissions bthu |
| OCEMBFbthu | OC | kg m-2 s-1 | xy | Organic Carbon Biofuel Emissions bthu |
| OCEMBGbthu | OC | kg m-2 s-1 | xy | Organic Carbon Biogenic Emissions bthu |
| OCPSOAbthu | OC | kg m-2 s-1 | xy | Organic Carbon SOA Production bthu |
| OCSMASSbthu | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration bthu |
| OCCMASSbthu | OC | kg m-2 | xy | Organic Carbon Column Mass Density bthu |
| OCEXTTAUbthu | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] bthu |
| OCSCATAUbthu | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] bthu |
| OCANGSTRbthu | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] bthu |
| OCFLUXUbthu | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux bthu |
| OCFLUXVbthu | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux bthu |
| OCMASSbfri | OC | kg kg-1 | xyz | Organic Carbon Mass Mixing Ratio bfri |
| OCCONCbfri | OC | kg m-3 | xyz | Organic Carbon Mass Concentration bfri |
| OCEXTCOEFbfri | OC | m-1 | xyz | Organic Carbon Ext. Coefficient \[550 nm\] bfri |
| OCSCACOEFbfri | OC | m-1 | xyz | Organic Carbon Scatt. Coefficient \[550 nm\] bfri |
| OCEM001bfri | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 001 bfri |
| OCEM002bfri | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 002 bfri |
| OCSD001bfri | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 001 bfri |
| OCSD002bfri | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 002 bfri |
| OCDP001bfri | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 001 bfri |
| OCDP002bfri | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 002 bfri |
| OCWT001bfri | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 001 bfri |
| OCWT002bfri | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 002 bfri |
| OCSV001bfri | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 001 bfri |
| OCSV002bfri | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 002 bfri |
| OCHYPHILbfri | OC | kg m-2 s-1 | xy | Organic Carbon Hydrophobic to Hydrophilic bfri |
| OCEMANbfri | OC | kg m-2 s-1 | xy | Organic Carbon Anthropogenic Emissions bfri |
| OCEMBBbfri | OC | kg m-2 s-1 | xy | Organic Carbon Biomass Burning Emissions bfri |
| OCEMBFbfri | OC | kg m-2 s-1 | xy | Organic Carbon Biofuel Emissions bfri |
| OCEMBGbfri | OC | kg m-2 s-1 | xy | Organic Carbon Biogenic Emissions bfri |
| OCPSOAbfri | OC | kg m-2 s-1 | xy | Organic Carbon SOA Production bfri |
| OCSMASSbfri | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration bfri |
| OCCMASSbfri | OC | kg m-2 | xy | Organic Carbon Column Mass Density bfri |
| OCEXTTAUbfri | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] bfri |
| OCSCATAUbfri | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] bfri |
| OCANGSTRbfri | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] bfri |
| OCFLUXUbfri | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux bfri |
| OCFLUXVbfri | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux bfri |
| OCMASSbsat | OC | kg kg-1 | xyz | Organic Carbon Mass Mixing Ratio bsat |
| OCCONCbsat | OC | kg m-3 | xyz | Organic Carbon Mass Concentration bsat |
| OCEXTCOEFbsat | OC | m-1 | xyz | Organic Carbon Ext. Coefficient \[550 nm\] bsat |
| OCSCACOEFbsat | OC | m-1 | xyz | Organic Carbon Scatt. Coefficient \[550 nm\] bsat |
| OCEM001bsat | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 001 bsat |
| OCEM002bsat | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 002 bsat |
| OCSD001bsat | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 001 bsat |
| OCSD002bsat | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 002 bsat |
| OCDP001bsat | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 001 bsat |
| OCDP002bsat | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 002 bsat |
| OCWT001bsat | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 001 bsat |
| OCWT002bsat | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 002 bsat |
| OCSV001bsat | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 001 bsat |
| OCSV002bsat | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 002 bsat |
| OCHYPHILbsat | OC | kg m-2 s-1 | xy | Organic Carbon Hydrophobic to Hydrophilic bsat |
| OCEMANbsat | OC | kg m-2 s-1 | xy | Organic Carbon Anthropogenic Emissions bsat |
| OCEMBBbsat | OC | kg m-2 s-1 | xy | Organic Carbon Biomass Burning Emissions bsat |
| OCEMBFbsat | OC | kg m-2 s-1 | xy | Organic Carbon Biofuel Emissions bsat |
| OCEMBGbsat | OC | kg m-2 s-1 | xy | Organic Carbon Biogenic Emissions bsat |
| OCPSOAbsat | OC | kg m-2 s-1 | xy | Organic Carbon SOA Production bsat |
| OCSMASSbsat | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration bsat |
| OCCMASSbsat | OC | kg m-2 | xy | Organic Carbon Column Mass Density bsat |
| OCEXTTAUbsat | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] bsat |
| OCSCATAUbsat | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] bsat |
| OCANGSTRbsat | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] bsat |
| OCFLUXUbsat | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux bsat |
| OCFLUXVbsat | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux bsat |
| OCMASSbbgl | OC | kg kg-1 | xyz | Organic Carbon Mass Mixing Ratio bbgl |
| OCCONCbbgl | OC | kg m-3 | xyz | Organic Carbon Mass Concentration bbgl |
| OCEXTCOEFbbgl | OC | m-1 | xyz | Organic Carbon Ext. Coefficient \[550 nm\] bbgl |
| OCSCACOEFbbgl | OC | m-1 | xyz | Organic Carbon Scatt. Coefficient \[550 nm\] bbgl |
| OCEM001bbgl | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 001 bbgl |
| OCEM002bbgl | OC | kg m-2 s-1 | xy | Organic Carbon Emission Bin 002 bbgl |
| OCSD001bbgl | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 001 bbgl |
| OCSD002bbgl | OC | kg m-2 s-1 | xy | Organic Carbon Sedimentation Bin 002 bbgl |
| OCDP001bbgl | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 001 bbgl |
| OCDP002bbgl | OC | kg m-2 s-1 | xy | Organic Carbon Dry Deposition Bin 002 bbgl |
| OCWT001bbgl | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 001 bbgl |
| OCWT002bbgl | OC | kg m-2 s-1 | xy | Organic Carbon Wet Deposition Bin 002 bbgl |
| OCSV001bbgl | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 001 bbgl |
| OCSV002bbgl | OC | kg m-2 s-1 | xy | Organic Carbon Convective Scavenging Bin 002 bbgl |
| OCHYPHILbbgl | OC | kg m-2 s-1 | xy | Organic Carbon Hydrophobic to Hydrophilic bbgl |
| OCEMANbbgl | OC | kg m-2 s-1 | xy | Organic Carbon Anthropogenic Emissions bbgl |
| OCEMBBbbgl | OC | kg m-2 s-1 | xy | Organic Carbon Biomass Burning Emissions bbgl |
| OCEMBFbbgl | OC | kg m-2 s-1 | xy | Organic Carbon Biofuel Emissions bbgl |
| OCEMBGbbgl | OC | kg m-2 s-1 | xy | Organic Carbon Biogenic Emissions bbgl |
| OCPSOAbbgl | OC | kg m-2 s-1 | xy | Organic Carbon SOA Production bbgl |
| OCSMASSbbgl | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration bbgl |
| OCCMASSbbgl | OC | kg m-2 | xy | Organic Carbon Column Mass Density bbgl |
| OCEXTTAUbbgl | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] bbgl |
| OCSCATAUbbgl | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] bbgl |
| OCANGSTRbbgl | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] bbgl |
| OCFLUXUbbgl | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux bbgl |
| OCFLUXVbbgl | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux bbgl |
| TURB | Oceanbio | m-1 | xy | water turbidity |
| OCEANCOLOR | Oceanbio | mg m-3 | xy | surface chlorophyll concentration |
| PCO2 | Oceanbiogeochem | uatm | xy | partial pressure of co2 |
| FCO2 | Oceanbiogeochem | ugC m-2 s-1 | xy | co2 flux atm-to-ocean |
| BIO | Oceanbiogeochem | variable | xy | bio variables |
| PPDIATOM | Oceanbiogeochem | mg C m-2 d-1 | xy | primary production diatoms |
| PPCHLORO | Oceanbiogeochem | mg C m-2 d-1 | xy | primary production chlorophytes |
| PPCYANO | Oceanbiogeochem | mg C m-2 d-1 | xy | primary production cyanobacteria |
| PPCOCCO | Oceanbiogeochem | mg C m-2 d-1 | xy | primary production coccolithophores |
| PPDINO | Oceanbiogeochem | mg C m-2 d-1 | xy | primary production dinoflagellates |
| PPPHAEO | Oceanbiogeochem | mg C m-2 d-1 | xy | primary production phaeocystis |
| OCEANCOLOR | Oceanbiogeochem | mg m-3 | xy | surface chlorophyll concentration |
| UW | Ogcm | m s-1 | tile | zonal velocity of surface water |
| VW | Ogcm | m s-1 | tile | meridional velocity of surface water |
| UI | Ogcm | m s-1 | tile | zonal velocity of surface seaice |
| VI | Ogcm | m s-1 | tile | meridional velocity of surface seaice |
| TILELONS | Ogcm | degrees | tile | longitude |
| TILELATS | Ogcm | degrees | tile | latitude |
| KPAR | Ogcm | m-1 | tile | PAR extinction coefficient |
| TS_FOUND | Ogcm | K | tile | foundation temperature for interface layer |
| SS_FOUND | Ogcm | PSU | tile | foundation salinity for interface layer |
| FRZMLT | Ogcm | W m-2 | tile | freeze melt potential |
| FRACICE | Ogcm | 1 | tile | fractional cover of seaice |
| TAUXIBOT | Ogcm | N m-2 | tile | eastward stress at base of ice |
| TAUYIBOT | Ogcm | N m-2 | tile | northward stress at base of ice |
| EMIS | Openwater | 1 | tile | surface emissivity |
| ALBVR | Openwater | 1 | tile | surface albedo for visible beam |
| ALBVF | Openwater | 1 | tile | surface albedo for visible diffuse |
| ALBNR | Openwater | 1 | tile | surface albedo for near infrared beam |
| ALBNF | Openwater | 1 | tile | surface albedo for near infrared diffuse |
| EVAPOUT | Openwater | kg m-2 s-1 | tile | evaporation |
| SNOWOCN | Openwater | kg m-2 s-1 | tile | ocean snowfall |
| RAINOCN | Openwater | kg m-2 s-1 | tile | ocean rainfall |
| SHOUT | Openwater | W m-2 | tile | upward sensible heat flux |
| SHWTR | Openwater | W m-2 | tile | open water upward sensible heat flux |
| HLWUP | Openwater | W m-2 | tile | surface outgoing longwave flux |
| LWNDWTR | Openwater | W m-2 | tile | open water net downward longwave flux |
| LWNDSRF | Openwater | W m-2 | tile | surface net downward longwave flux |
| SWNDWTR | Openwater | W m-2 | tile | open water net downward shortwave flux |
| SWNDSRF | Openwater | W m-2 | tile | surface net downward shortwave flux |
| HLATN | Openwater | W m-2 | tile | total latent energy flux |
| HLATWTR | Openwater | W m-2 | tile | open water latent energy flux |
| TST | Openwater | K | tile | surface skin temperature |
| QST | Openwater | kg kg-1 | tile | surface specific humidity |
| TH | Openwater | K | tile | turbulence surface temperature |
| QH | Openwater | kg kg-1 | tile | turbulence surface specific humidity |
| UH | Openwater | m s-1 | tile | turbulence surface zonal velocity |
| VH | Openwater | m s-1 | tile | turbulence surface meridional velocity |
| DELTS | Openwater | K | tile | change of surface skin temperature |
| DELQS | Openwater | kg kg-1 | tile | change of surface specific humidity |
| CHT | Openwater | kg m-2 s-1 | tile | surface heat exchange coefficient |
| CMT | Openwater | kg m-2 s-1 | tile | surface momentum exchange coefficient |
| CQT | Openwater | kg m-2 s-1 | tile | surface moisture exchange coefficient |
| CNT | Openwater | 1 | tile | neutral drag coefficient |
| RIT | Openwater | 1 | tile | surface bulk richardson number |
| RET | Openwater | 1 | tile | surface reynolds number |
| FRACW | Openwater | 1 | tile | water covered fraction of tile |
| GUST | Openwater | m s-1 | tile | gustiness |
| VENT | Openwater | m s-1 | tile | surface ventilation velocity |
| Z0 | Openwater | m | tile | surface roughness |
| Z0H | Openwater | m | tile | surface roughness for heat |
| MOT2M | Openwater | K | tile | temperature 2m wind from MO sfc |
| MOQ2M | Openwater | kg kg-1 | tile | humidity 2m wind from MO sfc |
| MOU2M | Openwater | m s-1 | tile | zonal 2m wind from MO sfc |
| MOV2M | Openwater | m s-1 | tile | meridional 2m wind from MO sfc |
| MOT10M | Openwater | K | tile | temperature 10m wind from MO sfc |
| MOQ10M | Openwater | kg kg-1 | tile | humidity 10m wind from MO sfc |
| MOU10M | Openwater | m s-1 | tile | zonal 10m wind from MO sfc |
| MOV10M | Openwater | m s-1 | tile | meridional 10m wind from MO sfc |
| MOU50M | Openwater | m s-1 | tile | zonal 50m wind from MO sfc |
| MOV50M | Openwater | m s-1 | tile | meridional 50m wind from MO sfc |
| TAUXW | Openwater | N m-2 | tile | eastward stress over water |
| TAUYW | Openwater | N m-2 | tile | northward stress over water |
| PENUVF | Openwater | W m-2 | tile | downwelling uvr diffuse flux at skin base |
| PENUVR | Openwater | W m-2 | tile | downwelling uvr direct flux at skin base |
| PENPAF | Openwater | W m-2 | tile | downwelling par diffuse flux at skin base |
| PENPAR | Openwater | W m-2 | tile | downwelling par direct flux at skin base |
| DCOOL | Openwater | m | tile | depth of cool layer |
| DWARM | Openwater | m | tile | depth at base of warm layer |
| TDROP | Openwater | K | tile | temperature drop across cool layer |
| QCOOL | Openwater | W m-2 | tile | net heating in cool layer |
| QWARM | Openwater | W m-2 | tile | net heating in warm layer |
| SWCOOL | Openwater | W m-2 | tile | solar heating in cool layer |
| SWWARM | Openwater | W m-2 | tile | solar heating in warm layer |
| PHIW | Openwater | 1 | tile | Similarity function in warm layer |
| LANGM | Openwater | 1 | tile | Langmuir number |
| USTARW | Openwater | m s-1 | tile | ustar over water |
| TBAR | Openwater | K | tile | mean temperature of interface layer |
| LCOOL | Openwater | 1 | tile | Saunders parameter |
| BCOOL | Openwater | m+2 s-3 | tile | bouyancy generation in cool layer |
| TDEL | Openwater | K | tile | temperature at base of cool layer |
| TS_FOUND | Openwater | K | tile | foundation temperature for interface layer |
| TAUTW | Openwater | s | tile | relaxation time of TW to TS FOUND |
| ZETA_W | Openwater | 1 | tile | Stability parameter in Warm Layer |
| SS_FOUND | Openwater | PSU | tile | foundation salinity for interface layer |
| FSURF | Openwater | W m-2 | tile | total surface heat flux over the whole tile |
| QSAT1 | Openwater | kg kg-1 | tile | saturation specific humidity using geos formula |
| QSAT2 | Openwater | kg kg-1 | tile | saturation specific humidity using bulk formula |
| AO_SHFLX | Openwater | W m-2 | tile | atmosphere ocean sensible heat flux |
| AO_QFLUX | Openwater | kg m-2 s-1 | tile | atmosphere ocean evaporation |
| AO_LWFLX | Openwater | W m-2 | tile | atmosphere ocean net longwave radiation |
| AO_SNOW | Openwater | kg m-2 s-1 | tile | atmosphere ocean snowfall |
| AO_RAIN | Openwater | kg m-2 s-1 | tile | atmosphere ocean rainfall |
| AO_DRNIR | Openwater | W m-2 | tile | net surface downwelling nir beam flux |
| AO_DFNIR | Openwater | W m-2 | tile | net surface downwelling nir diffuse flux |
| TWMTF | Openwater | K | tile | departure of mean interface temperature from foundation temperature |
| SWHEAT | Orad | W m-2 | xyz | solar heating rate |
| KPAR | Orad | m-1 | xy | PAR extinction coefficient |
| PENUVR | Orad | W m-2 | xy | net downward penetrating direct UV flux |
| PENPAR | Orad | W m-2 | xy | net downward penetrating direct PAR flux |
| PENUVF | Orad | W m-2 | xy | net downward penetrating diffuse UV flux |
| PENPAF | Orad | W m-2 | xy | net downward penetrating diffuse PAR flux |
| DRNIR | Orad | W m-2 | xy | net surface downwelling nir beam flux |
| DFNIR | Orad | W m-2 | xy | net surface downwelling nir diffuse flux |
| SWFLX | Orad | W m-2 | xy | surface net downward shortwave flux |
| FROCEAN | Orad | 1 | xy | ocean fraction of grid cell |
| DH | Orad | dyn-m | xyz | Layer mass |
| SWHEAT | OradBio | W m-2 | xyz | delta irradiance at each depth |
| KPAR | OradBio | m-1 | xy | PAR extinction coefficient |
| TIRRQ | OradBio | umol quanta m-2 s-1 | xyz | total irradiance |
| CDOMABSQ | OradBio | umol quanta m-2 s-1 | xyz | absorption of quanta by CDOM |
| OX_TEND | PChem | mol mol-1 s-1 | xyz | tendency of odd oxygen mixing ratio due to chemistry |
| H2O_TEND | PChem | kg kg-1 s-1 | xyz | tendency of water vapor mixing ratio due to chemistry |
| OX_PROD | PChem | mol mol-1 s-1 | xyz | tendency of odd oxygen volume mixing ratio due to production |
| OX_LOSS | PChem | mol mol-1 s-1 | xyz | tendency of odd oxygen volume mixing ratio due to loss |
| N2O_PROD | PChem | mol mol-1 s-1 | xyz | tendency of nitrous oxide volume mixing ratio due to production |
| N2O_LOSS | PChem | mol mol-1 s-1 | xyz | tendency of nitrous oxide volume mixing ratio due to loss |
| CFC11_PROD | PChem | mol mol-1 s-1 | xyz | tendency of CFC11 volume mixing ratio due to production |
| CFC11_LOSS | PChem | mol mol-1 s-1 | xyz | tendency of CFC11 volume mixing ratio due to loss |
| CFC12_PROD | PChem | mol mol-1 s-1 | xyz | tendency of CFC12 volume mixing ratio due to production |
| CFC12_LOSS | PChem | mol mol-1 s-1 | xyz | tendency of CFC12 volume mixing ratio due to loss |
| HCFC22_PROD | PChem | mol mol-1 s-1 | xyz | tendency of HCFC22 volume mixing ratio due to production |
| HCFC22_LOSS | PChem | mol mol-1 s-1 | xyz | tendency of HCFC22 volume mixing ratio due to loss |
| CH4_PROD | PChem | mol mol-1 s-1 | xyz | tendency of methane volume mixing ratio due to production |
| CH4_LOSS | PChem | mol mol-1 s-1 | xyz | tendency of methane volume mixing ratio due to loss |
| H2O_PROD | PChem | s-1 | xyz | tendency of specific humidity due to production |
| H2O_LOSS | PChem | s-1 | xyz | tendency of specific humidity due to loss |
| O3 | PChem | kg kg-1 | xyz | ozone mass mixing ratio |
| O3PPMV | PChem | ppmv | xyz | ozone volume mixing ratio |
| TO3 | PChem | Dobsons | xy | total column ozone |
| TTO3 | PChem | Dobsons | xy | tropospheric column ozone |
| DTDT | Physics | Pa K s-1 | xyz | pressure weighted tendency of air temperature due to physics |
| DTDTTOT | Physics | K s-1 | xyz | tendency of air temperature due to physics |
| DTDTRAD | Physics | K s-1 | xyz | tendency of air temperature due to radiation |
| DUDT | Physics | m s-2 | xyz | tendency of eastward wind due to physics |
| DVDT | Physics | m s-2 | xyz | tendency of northward wind due to physics |
| DWDT | Physics | m s-2 | xyz | tendency of vertical velocity due to physics |
| DPDTPHY | Physics | Pa s-1 | xyz | tendency of pressure at bottom edges levels due to physics |
| DPEDT | Physics | Pa s-1 | xyz | tendency of pressure at layer edges due to physics |
| DMDT | Physics | kg m-2 s-1 | xy | vertically integrated mass tendency due to physics |
| THIM | Physics | Pa K s-1 | xyz | pressure weighted tendency of potential temperature due to moist processes |
| TIM | Physics | K s-1 | xyz | tendency of air temperature due to moist processes |
| TIMFRIC | Physics | K s-1 | xyz | tendency of air temperature due to moist processes friction |
| SIT | Physics | Pa m+2 s-3 | xyz | pressure weighted tendency of dry static energy due to turbulence |
| TIT | Physics | K s-1 | xyz | tendency of air temperature due to turbulence |
| UIT | Physics | m s-2 | xyz | tendency of eastward wind due to turbulence |
| VIT | Physics | m s-2 | xyz | tendency of northward wind due to turbulence |
| QVIT | Physics | kg kg-1 s-1 | xyz | tendency of specific humidity due to turbulence |
| QLLSIT | Physics | kg kg-1 s-1 | xyz | tendency of liquid condensate due to turbulence |
| QILSIT | Physics | kg kg-1 s-1 | xyz | tendency of frozen condensate due to turbulence |
| OXIT | Physics | mol mol-1 s-1 | xyz | tendency of odd oxygen due to turbulence |
| OXIM | Physics | mol mol-1 s-1 | xyz | tendency of odd oxygen due to moist processes |
| TIF | Physics | K s-1 | xyz | tendency of air temperature due to friction |
| TRADV | Physics | X | xyz | advected quantities |
| FTB | Physics | W m-2 | xyz | upward net turbulence heat flux |
| FTU | Physics | m+2 s-2 | xyz | upward net turbulence eastward momentum flux |
| FTV | Physics | m+2 s-2 | xyz | upward net turbulence northward momentum flux |
| TRANA | Physics | X | xyz | analyzed quantities |
| KEPHY | Physics | W m-2 | xy | vertically integrated kinetic energy tendency across physics |
| PEPHY | Physics | W m-2 | xy | vertically integrated potential energy tendency across physics |
| PERAD | Physics | W m-2 | xy | vertically integrated potential energy tendency across radiation |
| PETRB | Physics | W m-2 | xy | vertically integrated potential energy tendency across turbulence |
| PEMST | Physics | W m-2 | xy | vertically integrated potential energy tendency across moist |
| PEFRI | Physics | W m-2 | xy | vertically integrated potential energy tendency due to friction |
| PEGWD | Physics | W m-2 | xy | vertically integrated potential energy tendency across gwd |
| PECUF | Physics | W m-2 | xy | vertically integrated potential energy tendency due to cumulus friction |
| DQVDTTRBINT | Physics | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to turbulence |
| DQVDTMSTINT | Physics | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to moist processes |
| DQVDTCHMINT | Physics | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to chemistry |
| DQLDTMSTINT | Physics | kg m-2 s-1 | xy | vertically integrated liquid water tendency due to moist processes |
| DQIDTMSTINT | Physics | kg m-2 s-1 | xy | vertically integrated ice tendency due to moist processes |
| DOXDTCHMINT | Physics | kg m-2 s-1 | xy | vertically integrated odd oxygen tendency due to chemistry |
| DQVDTPHYINT | Physics | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to physics |
| DQLDTPHYINT | Physics | kg m-2 s-1 | xy | vertically integrated liquid water tendency due to physics |
| DQIDTPHYINT | Physics | kg m-2 s-1 | xy | vertically integrated ice tendency due to physics |
| DOXDTPHYINT | Physics | kg m-2 s-1 | xy | vertically integrated odd oxygen tendency due to physics |
| DQVDTSCL | Physics | kg m-2 s-1 | xyz | tendency of water vapor due to mass scaling |
| DQLDTSCL | Physics | kg m-2 s-1 | xyz | tendency of cloud water due to mass scaling |
| DQIDTSCL | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| TUNPERT | Physics | K s-1 | xyz | unperturbed air temperature tendency |
| UUNPERT | Physics | m s-2 | xyz | unperturtbed tendency of eastward wind |
| VUNPERT | Physics | m s-2 | xyz | unperturtbed tendency of northward wind |
| QUNPERT | Physics | na | xyz | unperturbed tendency of water vapor |
| QPERT | Physics | kg m-2 s-1 | xyz | stochastically pert tendency of water vapor |
| DUDTSTOCH | Physics | m s-2 | xyz | eastward wind tendency due to stochastic physics |
| DVDTSTOCH | Physics | m s-2 | xyz | northward wind tendency due to stochastic physics |
| DTDTSTOCH | Physics | K s-1 | xyz | air temperature tendency due to stochastic physics |
| DQDTSTOCH | Physics | kg m-2 s-1 | xyz | water vapor tendency due to stochastic physics |
| RNDPTR | Physics | na | xyz | sppt stochastic pattern |
| SKEBU | Physics | m s-2 | xyz | skeb perturbation for eastward wind tendency |
| SKEBV | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| O3PPMV | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| OX | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| Q | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| QCTOT | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| U10M | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| V10M | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| U10N | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| V10N | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| SNOMAS | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| WET1 | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| TSOIL1 | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| LWI | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| TS | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| FRLAND | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| FRLANDICE | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| FRLAKE | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| FROCEAN | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| FRACI | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| Z0 | Physics | m s-2 | xyz | skeb perturbation for northward wind tendency |
| DTDT | Radiation | Pa K s-1 | xyz | pressure weighted air temperature tendency due to radiation |
| RADLW | Radiation | K s-1 | xyz | air temperature tendency due to longwave |
| RADSW | Radiation | K s-1 | xyz | air temperature tendency due to shortwave |
| RADLWC | Radiation | K s-1 | xyz | air temperature tendency due to longwave for clear skies |
| RADSWC | Radiation | K s-1 | xyz | air temperature tendency due to shortwave for clear skies |
| RADSWNA | Radiation | K s-1 | xyz | air temperature tendency due to shortwave no aerosol |
| RADLWCNA | Radiation | K s-1 | xyz | air temperature tendency due to longwave for clear skies no aerosol |
| RADSWCNA | Radiation | K s-1 | xyz | air temperature tendency due to shortwave for clear skies no aerosol |
| RADSRF | Radiation | W m-2 | xy | net downwelling radiation at surface |
| ALW | Radiation | W m-2 | xy | linearization of surface upwelling longwave flux |
| BLW | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DRPAR | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DFPAR | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DRNIR | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DFNIR | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DRUVR | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DFUVR | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DRPARN | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DFPARN | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DRNIRN | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DFNIRN | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DRUVRN | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| DFUVRN | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| FCLD | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| TAUCLI | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| TAUCLW | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| LWS | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| LWS0 | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| CLDTT | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| ALBEDO | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| FSWBAND | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| FSWBANDNA | Radiation | W m-2 K-1 | xy | linearization of surface upwelling longwave flux |
| RnEM | Rn | kg m-2 s-1 | xy | Rn Emission ENSEMBLE |
| RnEMAsia | Rn | kg m-2 s-1 | xy | Rn Emission Asia |
| RnEMEuro | Rn | kg m-2 s-1 | xy | Rn Emission Europe |
| RnEMNoAm | Rn | kg m-2 s-1 | xy | Rn Emission North America |
| RnEMSoAm | Rn | kg m-2 s-1 | xy | Rn Emission South America |
| RnEMAfri | Rn | kg m-2 s-1 | xy | Rn Emission Africa |
| RnEMAust | Rn | kg m-2 s-1 | xy | Rn Emission Australia |
| RnLS | Rn | kg m-2 s-1 | xy | Rn Decay ENSEMBLE |
| RnLSAsia | Rn | kg m-2 s-1 | xy | Rn Decay Asia |
| RnLSEuro | Rn | kg m-2 s-1 | xy | Rn Decay Europe |
| RnLSNoAm | Rn | kg m-2 s-1 | xy | Rn Decay North America |
| RnLSSoAm | Rn | kg m-2 s-1 | xy | Rn Decay South America |
| RnLSAfri | Rn | kg m-2 s-1 | xy | Rn Decay Africa |
| RnLSAust | Rn | kg m-2 s-1 | xy | Rn Decay Australia |
| RnSC | Rn | molmol | xy | Rn Surface Concentration ENSEMBLE |
| RnSCAsia | Rn | molmol | xy | Rn Surface Concentration Asia |
| RnSCEuro | Rn | molmol | xy | Rn Surface Concentration Europe |
| RnSCNoAm | Rn | molmol | xy | Rn Surface Concentration North America |
| RnSCSoAm | Rn | molmol | xy | Rn Surface Concentration South America |
| RnSCAfri | Rn | molmol | xy | Rn Surface Concentration Africa |
| RnSCAust | Rn | molmol | xy | Rn Surface Concentration Australia |
| RnCL | Rn | kg m-2 | xy | Rn Column Burden ENSEMBLE |
| RnCLAsia | Rn | kg m-2 | xy | Rn Column Burden Asia |
| RnCLEuro | Rn | kg m-2 | xy | Rn Column Burden Europe |
| RnCLNoAm | Rn | kg m-2 | xy | Rn Column Burden North America |
| RnCLSoAm | Rn | kg m-2 | xy | Rn Column Burden South America |
| RnCLAfri | Rn | kg m-2 | xy | Rn Column Burden Africa |
| RnCLAust | Rn | kg m-2 | xy | Rn Column Burden Australia |
| QSFLOW | Route | m+3 s-1 | unk | transfer of moisture from stream variable to river variable |
| QINFLOW | Route | m+3 s-1 | unk | transfer of river water from upstream catchments |
| QOUTFLOW | Route | m+3 s-1 | unk | transfer of river water to downstream catchments |
| SSMASS | SS | kg kg-1 | xyz | Sea Salt Mass Mixing Ratio ENSEMBLE |
| SSMASS25 | SS | kg kg-1 | xyz | Sea Salt Mass Mixing Ratio - PM 2.5 ENSEMBLE |
| SSCONC | SS | kg m-3 | xyz | Sea Salt Mass Concentration ENSEMBLE |
| SSEXTCOEF | SS | m-1 | xyz | Sea Salt Extinction Coefficient \[550 nm\] ENSEMBLE |
| SSSCACOEF | SS | m-1 | xyz | Sea Salt Scattering Coefficient \[550 nm\] ENSEMBLE |
| SSEM001 | SS | kg m-2 s-1 | xy | Sea Salt Emission Bin 001 ENSEMBLE |
| SSEM002 | SS | kg m-2 s-1 | xy | Sea Salt Emission Bin 002 ENSEMBLE |
| SSEM003 | SS | kg m-2 s-1 | xy | Sea Salt Emission Bin 003 ENSEMBLE |
| SSEM004 | SS | kg m-2 s-1 | xy | Sea Salt Emission Bin 004 ENSEMBLE |
| SSEM005 | SS | kg m-2 s-1 | xy | Sea Salt Emission Bin 005 ENSEMBLE |
| SSSD001 | SS | kg m-2 s-1 | xy | Sea Salt Sedimentation Bin 001 ENSEMBLE |
| SSSD002 | SS | kg m-2 s-1 | xy | Sea Salt Sedimentation Bin 002 ENSEMBLE |
| SSSD003 | SS | kg m-2 s-1 | xy | Sea Salt Sedimentation Bin 003 ENSEMBLE |
| SSSD004 | SS | kg m-2 s-1 | xy | Sea Salt Sedimentation Bin 004 ENSEMBLE |
| SSSD005 | SS | kg m-2 s-1 | xy | Sea Salt Sedimentation Bin 005 ENSEMBLE |
| SSDP001 | SS | kg m-2 s-1 | xy | Sea Salt Dry Deposition Bin 001 ENSEMBLE |
| SSDP002 | SS | kg m-2 s-1 | xy | Sea Salt Dry Deposition Bin 002 ENSEMBLE |
| SSDP003 | SS | kg m-2 s-1 | xy | Sea Salt Dry Deposition Bin 003 ENSEMBLE |
| SSDP004 | SS | kg m-2 s-1 | xy | Sea Salt Dry Deposition Bin 004 ENSEMBLE |
| SSDP005 | SS | kg m-2 s-1 | xy | Sea Salt Dry Deposition Bin 005 ENSEMBLE |
| SSWT001 | SS | kg m-2 s-1 | xy | Sea Salt Wet Deposition Bin 001 ENSEMBLE |
| SSWT002 | SS | kg m-2 s-1 | xy | Sea Salt Wet Deposition Bin 002 ENSEMBLE |
| SSWT003 | SS | kg m-2 s-1 | xy | Sea Salt Wet Deposition Bin 003 ENSEMBLE |
| SSWT004 | SS | kg m-2 s-1 | xy | Sea Salt Wet Deposition Bin 004 ENSEMBLE |
| SSWT005 | SS | kg m-2 s-1 | xy | Sea Salt Wet Deposition Bin 005 ENSEMBLE |
| SSSV001 | SS | kg m-2 s-1 | xy | Sea Salt Convective Scavenging Bin 001 ENSEMBLE |
| SSSV002 | SS | kg m-2 s-1 | xy | Sea Salt Convective Scavenging Bin 002 ENSEMBLE |
| SSSV003 | SS | kg m-2 s-1 | xy | Sea Salt Convective Scavenging Bin 003 ENSEMBLE |
| SSSV004 | SS | kg m-2 s-1 | xy | Sea Salt Convective Scavenging Bin 004 ENSEMBLE |
| SSSV005 | SS | kg m-2 s-1 | xy | Sea Salt Convective Scavenging Bin 005 ENSEMBLE |
| SSSMASS | SS | kg m-3 | xy | Sea Salt Surface Mass Concentration ENSEMBLE |
| SSCMASS | SS | kg m-2 | xy | Sea Salt Column Mass Density ENSEMBLE |
| SSEXTTAU | SS | 1 | xy | Sea Salt Extinction AOT \[550 nm\] ENSEMBLE |
| SSSCATAU | SS | 1 | xy | Sea Salt Scattering AOT \[550 nm\] ENSEMBLE |
| SSSMASS25 | SS | kg m-3 | xy | Sea Salt Surface Mass Concentration - PM 2.5 ENSEMBLE |
| SSCMASS25 | SS | kg m-2 | xy | Sea Salt Column Mass Density - PM 2.5 ENSEMBLE |
| SSEXTT25 | SS | 1 | xy | Sea Salt Extinction AOT \[550 nm\] - PM 2.5 ENSEMBLE |
| SSSCAT25 | SS | 1 | xy | Sea Salt Scattering AOT \[550 nm\] - PM 2.5 ENSEMBLE |
| SSAERIDX | SS | 1 | xy | Sea Salt TOMS UV Aerosol Index ENSEMBLE |
| SSEXTTFM | SS | 1 | xy | Sea Salt Extinction AOT \[550 nm\] - PM 1.0 um ENSEMBLE |
| SSSCATFM | SS | 1 | xy | Sea Salt Scattering AOT \[550 nm\] - PM 1.0 um ENSEMBLE |
| SSANGSTR | SS | 1 | xy | Sea Salt Angstrom parameter \[470-870 nm\] ENSEMBLE |
| SSFLUXU | SS | kg m-1 s-1 | xy | Sea Salt column u-wind mass flux ENSEMBLE |
| SSFLUXV | SS | kg m-1 s-1 | xy | Sea Salt column v-wind mass flux ENSEMBLE |
| SUEM001 | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 001 ENSEMBLE |
| SUEM002 | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 002 ENSEMBLE |
| SUEM003 | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 003 ENSEMBLE |
| SUEM004 | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 004 ENSEMBLE |
| SUDP001 | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 001 ENSEMBLE |
| SUDP002 | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 002 ENSEMBLE |
| SUDP003 | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 003 ENSEMBLE |
| SUDP004 | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 004 ENSEMBLE |
| SUSD001 | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 001 ENSEMBLE |
| SUSD002 | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 002 ENSEMBLE |
| SUSD003 | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 003 ENSEMBLE |
| SUSD004 | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 004 ENSEMBLE |
| SUWT001 | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 001 ENSEMBLE |
| SUWT002 | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 002 ENSEMBLE |
| SUWT003 | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 003 ENSEMBLE |
| SUWT004 | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 004 ENSEMBLE |
| SUSV001 | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 001 ENSEMBLE |
| SUSV002 | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 002 ENSEMBLE |
| SUSV003 | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 003 ENSEMBLE |
| SUSV004 | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 004 ENSEMBLE |
| SO4EMAN | SU | kg m-2 s-1 | xy | SO4 Anthropogenic Emissions ENSEMBLE |
| SO2EMAN | SU | kg m-2 s-1 | xy | SO2 Anthropogenic Emissions ENSEMBLE |
| SO2EMBB | SU | kg m-2 s-1 | xy | SO2 Biomass Burning Emissions ENSEMBLE |
| SO2EMVN | SU | kg m-2 s-1 | xy | SO2 Volcanic (non-explosive) Emissions ENSEMBLE |
| SO2EMVE | SU | kg m-2 s-1 | xy | SO2 Volcanic (explosive) Emissions ENSEMBLE |
| PSO2 | SU | kg m-2 s-1 | xyz | SO2 Prod from DMS oxidation ENSEMBLE |
| PMSA | SU | kg m-2 s-1 | xyz | MSA Prod from DMS oxidation ENSEMBLE |
| PSO4 | SU | kg m-2 s-1 | xyz | SO4 Prod from all SO2 oxidation ENSEMBLE |
| PSO4G | SU | kg m-2 s-1 | xyz | SO4 Prod from gaseous SO2 oxidation ENSEMBLE |
| PSO4WET | SU | kg m-2 s-1 | xyz | SO4 Prod from wet SO2 oxidation ENSEMBLE |
| PSO4AQ | SU | kg m-2 s-1 | xyz | SO4 Prod from aqueous SO2 oxidation ENSEMBLE |
| SUPSO2 | SU | kg m-2 s-1 | xy | SO2 Prod from DMS Oxidation \[column\] ENSEMBLE |
| SUPSO4 | SU | kg m-2 s-1 | xy | SO4 Prod from All SO2 Oxidation \[column\] ENSEMBLE |
| SUPSO4G | SU | kg m-2 s-1 | xy | SO4 Prod from Gaseous SO2 Oxidation \[column\] ENSEMBLE |
| SUPSO4AQ | SU | kg m-2 s-1 | xy | SO4 Prod from Aqueous SO2 Oxidation \[column\] ENSEMBLE |
| SUPSO4WT | SU | kg m-2 s-1 | xy | SO4 Prod from Aqueous SO2 Oxidation (wet dep) \[column\] ENSEMBLE |
| SUPMSA | SU | kg m-2 s-1 | xy | MSA Prod from DMS Oxidation \[column\] ENSEMBLE |
| SO2SMASS | SU | kg m-3 | xy | SO2 Surface Mass Concentration ENSEMBLE |
| SO2CMASS | SU | kg m-2 | xy | SO2 Column Mass Density ENSEMBLE |
| SO4SMASS | SU | kg m-3 | xy | SO4 Surface Mass Concentration ENSEMBLE |
| SO4CMASS | SU | kg m-2 | xy | SO4 Column Mass Density ENSEMBLE |
| DMSSMASS | SU | kg m-3 | xy | DMS Surface Mass Concentration ENSEMBLE |
| DMSCMASS | SU | kg m-2 | xy | DMS Column Mass Density ENSEMBLE |
| MSASMASS | SU | kg m-3 | xy | MSA Surface Mass Concentration ENSEMBLE |
| MSACMASS | SU | kg m-2 | xy | MSA Column Mass Density ENSEMBLE |
| SUCONC | SU | kg m-3 | xyz | SO4 Aerosol Mass Concentration ENSEMBLE |
| SUEXTCOEF | SU | m-1 | xyz | SO4 Extinction Coefficient \[550 nm\] ENSEMBLE |
| SUSCACOEF | SU | m-1 | xyz | SO4 Scattering Coefficient \[550 nm\] ENSEMBLE |
| SUANGSTR | SU | 1 | xy | SO4 Angstrom parameter \[470-870 nm\] ENSEMBLE |
| SUFLUXU | SU | kg m-1 s-1 | xy | SO4 column u-wind mass flux ENSEMBLE |
| SUFLUXV | SU | kg m-1 s-1 | xy | SO4 column v-wind mass flux ENSEMBLE |
| SO4MASS | SU | kg kg-1 | xyz | SO4 Aerosol Mass Mixing Ratio ENSEMBLE |
| SUEXTTAU | SU | 1 | xy | SO4 Extinction AOT \[550 nm\] ENSEMBLE |
| SUSCATAU | SU | 1 | xy | SO4 Scattering AOT \[550 nm\] ENSEMBLE |
| SO4SAREA | SU | m2 m-3 | xyz | SO4 Surface Area Density ENSEMBLE |
| SO4SNUM | SU | m-3 | xyz | SO4 Number Density ENSEMBLE |
| SUEM001anth | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 001 (Anthropogenic) |
| SUEM002anth | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 002 (Anthropogenic) |
| SUEM003anth | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 003 (Anthropogenic) |
| SUEM004anth | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 004 (Anthropogenic) |
| SUDP001anth | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 001 (Anthropogenic) |
| SUDP002anth | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 002 (Anthropogenic) |
| SUDP003anth | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 003 (Anthropogenic) |
| SUDP004anth | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 004 (Anthropogenic) |
| SUSD001anth | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 001 (Anthropogenic) |
| SUSD002anth | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 002 (Anthropogenic) |
| SUSD003anth | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 003 (Anthropogenic) |
| SUSD004anth | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 004 (Anthropogenic) |
| SUWT001anth | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 001 (Anthropogenic) |
| SUWT002anth | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 002 (Anthropogenic) |
| SUWT003anth | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 003 (Anthropogenic) |
| SUWT004anth | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 004 (Anthropogenic) |
| SUSV001anth | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 001 (Anthropogenic) |
| SUSV002anth | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 002 (Anthropogenic) |
| SUSV003anth | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 003 (Anthropogenic) |
| SUSV004anth | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 004 (Anthropogenic) |
| SO4EMANanth | SU | kg m-2 s-1 | xy | SO4 Anthropogenic Emissions (Anthropogenic) |
| SO2EMANanth | SU | kg m-2 s-1 | xy | SO2 Anthropogenic Emissions (Anthropogenic) |
| SO2EMBBanth | SU | kg m-2 s-1 | xy | SO2 Biomass Burning Emissions (Anthropogenic) |
| SO2EMVNanth | SU | kg m-2 s-1 | xy | SO2 Volcanic (non-explosive) Emissions (Anthropogenic) |
| SO2EMVEanth | SU | kg m-2 s-1 | xy | SO2 Volcanic (explosive) Emissions (Anthropogenic) |
| PSO2anth | SU | kg m-2 s-1 | xyz | SO2 Prod from DMS oxidation (Anthropogenic) |
| PMSAanth | SU | kg m-2 s-1 | xyz | MSA Prod from DMS oxidation (Anthropogenic) |
| PSO4anth | SU | kg m-2 s-1 | xyz | SO4 Prod from all SO2 oxidation (Anthropogenic) |
| PSO4Ganth | SU | kg m-2 s-1 | xyz | SO4 Prod from gaseous SO2 oxidation (Anthropogenic) |
| PSO4WETanth | SU | kg m-2 s-1 | xyz | SO4 Prod from wet SO2 oxidation (Anthropogenic) |
| PSO4AQanth | SU | kg m-2 s-1 | xyz | SO4 Prod from aqueous SO2 oxidation (Anthropogenic) |
| SUPSO2anth | SU | kg m-2 s-1 | xy | SO2 Prod from DMS Oxidation \[column\] (Anthropogenic) |
| SUPSO4anth | SU | kg m-2 s-1 | xy | SO4 Prod from All SO2 Oxidation \[column\] (Anthropogenic) |
| SUPSO4Ganth | SU | kg m-2 s-1 | xy | SO4 Prod from Gaseous SO2 Oxidation \[column\] (Anthropogenic) |
| SUPSO4AQanth | SU | kg m-2 s-1 | xy | SO4 Prod from Aqueous SO2 Oxidation \[column\] (Anthropogenic) |
| SUPSO4WTanth | SU | kg m-2 s-1 | xy | SO4 Prod from Aqueous SO2 Oxidation (wet dep) \[column\] (Anthropogenic) |
| SUPMSAanth | SU | kg m-2 s-1 | xy | MSA Prod from DMS Oxidation \[column\] (Anthropogenic) |
| SO2SMASSanth | SU | kg m-3 | xy | SO2 Surface Mass Concentration (Anthropogenic) |
| SO2CMASSanth | SU | kg m-2 | xy | SO2 Column Mass Density (Anthropogenic) |
| SO4SMASSanth | SU | kg m-3 | xy | SO4 Surface Mass Concentration (Anthropogenic) |
| SO4CMASSanth | SU | kg m-2 | xy | SO4 Column Mass Density (Anthropogenic) |
| DMSSMASSanth | SU | kg m-3 | xy | DMS Surface Mass Concentration (Anthropogenic) |
| DMSCMASSanth | SU | kg m-2 | xy | DMS Column Mass Density (Anthropogenic) |
| MSASMASSanth | SU | kg m-3 | xy | MSA Surface Mass Concentration (Anthropogenic) |
| MSACMASSanth | SU | kg m-2 | xy | MSA Column Mass Density (Anthropogenic) |
| SUCONCanth | SU | kg m-3 | xyz | SO4 Aerosol Mass Concentration (Anthropogenic) |
| SUEXTCOEFanth | SU | m-1 | xyz | SO4 Extinction Coefficient \[550 nm\] (Anthropogenic) |
| SUSCACOEFanth | SU | m-1 | xyz | SO4 Scattering Coefficient \[550 nm\] (Anthropogenic) |
| SUANGSTRanth | SU | 1 | xy | SO4 Angstrom parameter \[470-870 nm\] (Anthropogenic) |
| SUFLUXUanth | SU | kg m-1 s-1 | xy | SO4 column u-wind mass flux (Anthropogenic) |
| SUFLUXVanth | SU | kg m-1 s-1 | xy | SO4 column v-wind mass flux (Anthropogenic) |
| SO4MASSanth | SU | kg kg-1 | xyz | SO4 Aerosol Mass Mixing Ratio (Anthropogenic) |
| SUEXTTAUanth | SU | 1 | xy | SO4 Extinction AOT \[550 nm\] (Anthropogenic) |
| SUSCATAUanth | SU | 1 | xy | SO4 Scattering AOT \[550 nm\] (Anthropogenic) |
| SO4SAREAanth | SU | m2 m-3 | xyz | SO4 Surface Area Density (Anthropogenic) |
| SO4SNUManth | SU | m-3 | xyz | SO4 Number Density (Anthropogenic) |
| SUEM001volc | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 001 (Volcanic) |
| SUEM002volc | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 002 (Volcanic) |
| SUEM003volc | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 003 (Volcanic) |
| SUEM004volc | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 004 (Volcanic) |
| SUDP001volc | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 001 (Volcanic) |
| SUDP002volc | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 002 (Volcanic) |
| SUDP003volc | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 003 (Volcanic) |
| SUDP004volc | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 004 (Volcanic) |
| SUSD001volc | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 001 (Volcanic) |
| SUSD002volc | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 002 (Volcanic) |
| SUSD003volc | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 003 (Volcanic) |
| SUSD004volc | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 004 (Volcanic) |
| SUWT001volc | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 001 (Volcanic) |
| SUWT002volc | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 002 (Volcanic) |
| SUWT003volc | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 003 (Volcanic) |
| SUWT004volc | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 004 (Volcanic) |
| SUSV001volc | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 001 (Volcanic) |
| SUSV002volc | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 002 (Volcanic) |
| SUSV003volc | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 003 (Volcanic) |
| SUSV004volc | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 004 (Volcanic) |
| SO4EMANvolc | SU | kg m-2 s-1 | xy | SO4 Anthropogenic Emissions (Volcanic) |
| SO2EMANvolc | SU | kg m-2 s-1 | xy | SO2 Anthropogenic Emissions (Volcanic) |
| SO2EMBBvolc | SU | kg m-2 s-1 | xy | SO2 Biomass Burning Emissions (Volcanic) |
| SO2EMVNvolc | SU | kg m-2 s-1 | xy | SO2 Volcanic (non-explosive) Emissions (Volcanic) |
| SO2EMVEvolc | SU | kg m-2 s-1 | xy | SO2 Volcanic (explosive) Emissions (Volcanic) |
| PSO2volc | SU | kg m-2 s-1 | xyz | SO2 Prod from DMS oxidation (Volcanic) |
| PMSAvolc | SU | kg m-2 s-1 | xyz | MSA Prod from DMS oxidation (Volcanic) |
| PSO4volc | SU | kg m-2 s-1 | xyz | SO4 Prod from all SO2 oxidation (Volcanic) |
| PSO4Gvolc | SU | kg m-2 s-1 | xyz | SO4 Prod from gaseous SO2 oxidation (Volcanic) |
| PSO4WETvolc | SU | kg m-2 s-1 | xyz | SO4 Prod from wet SO2 oxidation (Volcanic) |
| PSO4AQvolc | SU | kg m-2 s-1 | xyz | SO4 Prod from aqueous SO2 oxidation (Volcanic) |
| SUPSO2volc | SU | kg m-2 s-1 | xy | SO2 Prod from DMS Oxidation \[column\] (Volcanic) |
| SUPSO4volc | SU | kg m-2 s-1 | xy | SO4 Prod from All SO2 Oxidation \[column\] (Volcanic) |
| SUPSO4Gvolc | SU | kg m-2 s-1 | xy | SO4 Prod from Gaseous SO2 Oxidation \[column\] (Volcanic) |
| SUPSO4AQvolc | SU | kg m-2 s-1 | xy | SO4 Prod from Aqueous SO2 Oxidation \[column\] (Volcanic) |
| SUPSO4WTvolc | SU | kg m-2 s-1 | xy | SO4 Prod from Aqueous SO2 Oxidation (wet dep) \[column\] (Volcanic) |
| SUPMSAvolc | SU | kg m-2 s-1 | xy | MSA Prod from DMS Oxidation \[column\] (Volcanic) |
| SO2SMASSvolc | SU | kg m-3 | xy | SO2 Surface Mass Concentration (Volcanic) |
| SO2CMASSvolc | SU | kg m-2 | xy | SO2 Column Mass Density (Volcanic) |
| SO4SMASSvolc | SU | kg m-3 | xy | SO4 Surface Mass Concentration (Volcanic) |
| SO4CMASSvolc | SU | kg m-2 | xy | SO4 Column Mass Density (Volcanic) |
| DMSSMASSvolc | SU | kg m-3 | xy | DMS Surface Mass Concentration (Volcanic) |
| DMSCMASSvolc | SU | kg m-2 | xy | DMS Column Mass Density (Volcanic) |
| MSASMASSvolc | SU | kg m-3 | xy | MSA Surface Mass Concentration (Volcanic) |
| MSACMASSvolc | SU | kg m-2 | xy | MSA Column Mass Density (Volcanic) |
| SUCONCvolc | SU | kg m-3 | xyz | SO4 Aerosol Mass Concentration (Volcanic) |
| SUEXTCOEFvolc | SU | m-1 | xyz | SO4 Extinction Coefficient \[550 nm\] (Volcanic) |
| SUSCACOEFvolc | SU | m-1 | xyz | SO4 Scattering Coefficient \[550 nm\] (Volcanic) |
| SUANGSTRvolc | SU | 1 | xy | SO4 Angstrom parameter \[470-870 nm\] (Volcanic) |
| SUFLUXUvolc | SU | kg m-1 s-1 | xy | SO4 column u-wind mass flux (Volcanic) |
| SUFLUXVvolc | SU | kg m-1 s-1 | xy | SO4 column v-wind mass flux (Volcanic) |
| SO4MASSvolc | SU | kg kg-1 | xyz | SO4 Aerosol Mass Mixing Ratio (Volcanic) |
| SUEXTTAUvolc | SU | 1 | xy | SO4 Extinction AOT \[550 nm\] (Volcanic) |
| SUSCATAUvolc | SU | 1 | xy | SO4 Scattering AOT \[550 nm\] (Volcanic) |
| SO4SAREAvolc | SU | m2 m-3 | xyz | SO4 Surface Area Density (Volcanic) |
| SO4SNUMvolc | SU | m-3 | xyz | SO4 Number Density (Volcanic) |
| SUEM001strat | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 001 (Stratospheric) |
| SUEM002strat | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 002 (Stratospheric) |
| SUEM003strat | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 003 (Stratospheric) |
| SUEM004strat | SU | kg m-2 s-1 | xy | Sulfate Emission Bin 004 (Stratospheric) |
| SUDP001strat | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 001 (Stratospheric) |
| SUDP002strat | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 002 (Stratospheric) |
| SUDP003strat | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 003 (Stratospheric) |
| SUDP004strat | SU | kg m-2 s-1 | xy | Sulfate Dry Deposition Bin 004 (Stratospheric) |
| SUSD001strat | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 001 (Stratospheric) |
| SUSD002strat | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 002 (Stratospheric) |
| SUSD003strat | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 003 (Stratospheric) |
| SUSD004strat | SU | kg m-2 s-1 | xy | Sulfate Settling Bin 004 (Stratospheric) |
| SUWT001strat | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 001 (Stratospheric) |
| SUWT002strat | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 002 (Stratospheric) |
| SUWT003strat | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 003 (Stratospheric) |
| SUWT004strat | SU | kg m-2 s-1 | xy | Sulfate Wet Deposition Bin 004 (Stratospheric) |
| SUSV001strat | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 001 (Stratospheric) |
| SUSV002strat | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 002 (Stratospheric) |
| SUSV003strat | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 003 (Stratospheric) |
| SUSV004strat | SU | kg m-2 s-1 | xy | Sulfate Convective Scavenging Bin 004 (Stratospheric) |
| SO4EMANstrat | SU | kg m-2 s-1 | xy | SO4 Anthropogenic Emissions (Stratospheric) |
| SO2EMANstrat | SU | kg m-2 s-1 | xy | SO2 Anthropogenic Emissions (Stratospheric) |
| SO2EMBBstrat | SU | kg m-2 s-1 | xy | SO2 Biomass Burning Emissions (Stratospheric) |
| SO2EMVNstrat | SU | kg m-2 s-1 | xy | SO2 Volcanic (non-explosive) Emissions (Stratospheric) |
| SO2EMVEstrat | SU | kg m-2 s-1 | xy | SO2 Volcanic (explosive) Emissions (Stratospheric) |
| PSO2strat | SU | kg m-2 s-1 | xyz | SO2 Prod from DMS oxidation (Stratospheric) |
| PMSAstrat | SU | kg m-2 s-1 | xyz | MSA Prod from DMS oxidation (Stratospheric) |
| PSO4strat | SU | kg m-2 s-1 | xyz | SO4 Prod from all SO2 oxidation (Stratospheric) |
| PSO4Gstrat | SU | kg m-2 s-1 | xyz | SO4 Prod from gaseous SO2 oxidation (Stratospheric) |
| PSO4WETstrat | SU | kg m-2 s-1 | xyz | SO4 Prod from wet SO2 oxidation (Stratospheric) |
| PSO4AQstrat | SU | kg m-2 s-1 | xyz | SO4 Prod from aqueous SO2 oxidation (Stratospheric) |
| SUPSO2strat | SU | kg m-2 s-1 | xy | SO2 Prod from DMS Oxidation \[column\] (Stratospheric) |
| SUPSO4strat | SU | kg m-2 s-1 | xy | SO4 Prod from All SO2 Oxidation \[column\] (Stratospheric) |
| SUPSO4Gstrat | SU | kg m-2 s-1 | xy | SO4 Prod from Gaseous SO2 Oxidation \[column\] (Stratospheric) |
| SUPSO4AQstrat | SU | kg m-2 s-1 | xy | SO4 Prod from Aqueous SO2 Oxidation \[column\] (Stratospheric) |
| SUPSO4WTstrat | SU | kg m-2 s-1 | xy | SO4 Prod from Aqueous SO2 Oxidation (wet dep) \[column\] (Stratospheric) |
| SUPMSAstrat | SU | kg m-2 s-1 | xy | MSA Prod from DMS Oxidation \[column\] (Stratospheric) |
| SO2SMASSstrat | SU | kg m-3 | xy | SO2 Surface Mass Concentration (Stratospheric) |
| SO2CMASSstrat | SU | kg m-2 | xy | SO2 Column Mass Density (Stratospheric) |
| SO4SMASSstrat | SU | kg m-3 | xy | SO4 Surface Mass Concentration (Stratospheric) |
| SO4CMASSstrat | SU | kg m-2 | xy | SO4 Column Mass Density (Stratospheric) |
| DMSSMASSstrat | SU | kg m-3 | xy | DMS Surface Mass Concentration (Stratospheric) |
| DMSCMASSstrat | SU | kg m-2 | xy | DMS Column Mass Density (Stratospheric) |
| MSASMASSstrat | SU | kg m-3 | xy | MSA Surface Mass Concentration (Stratospheric) |
| MSACMASSstrat | SU | kg m-2 | xy | MSA Column Mass Density (Stratospheric) |
| SUCONCstrat | SU | kg m-3 | xyz | SO4 Aerosol Mass Concentration (Stratospheric) |
| SUEXTCOEFstrat | SU | m-1 | xyz | SO4 Extinction Coefficient \[550 nm\] (Stratospheric) |
| SUSCACOEFstrat | SU | m-1 | xyz | SO4 Scattering Coefficient \[550 nm\] (Stratospheric) |
| SUANGSTRstrat | SU | 1 | xy | SO4 Angstrom parameter \[470-870 nm\] (Stratospheric) |
| SUFLUXUstrat | SU | kg m-1 s-1 | xy | SO4 column u-wind mass flux (Stratospheric) |
| SUFLUXVstrat | SU | kg m-1 s-1 | xy | SO4 column v-wind mass flux (Stratospheric) |
| SO4MASSstrat | SU | kg kg-1 | xyz | SO4 Aerosol Mass Mixing Ratio (Stratospheric) |
| SUEXTTAUstrat | SU | 1 | xy | SO4 Extinction AOT \[550 nm\] (Stratospheric) |
| SUSCATAUstrat | SU | 1 | xy | SO4 Scattering AOT \[550 nm\] (Stratospheric) |
| SO4SAREAstrat | SU | m2 m-3 | xyz | SO4 Surface Area Density (Stratospheric) |
| SO4SNUMstrat | SU | m-3 | xyz | SO4 Number Density (Stratospheric) |
| EMIS | Saltwater | 1 | tile | surface emissivity |
| ALBVR | Saltwater | 1 | tile | surface albedo for visible beam |
| ALBVF | Saltwater | 1 | tile | surface albedo for visible diffuse |
| ALBNR | Saltwater | 1 | tile | surface albedo for near infrared beam |
| ALBNF | Saltwater | 1 | tile | surface albedo for near infrared diffuse |
| EVAPOUT | Saltwater | kg m-2 s-1 | tile | evaporation |
| SHOUT | Saltwater | W m-2 | tile | upward sensible heat flux |
| HLWUP | Saltwater | W m-2 | tile | surface outgoing longwave flux |
| LWNDSRF | Saltwater | W m-2 | tile | surface net downward longwave flux |
| SWNDSRF | Saltwater | W m-2 | tile | surface net downward shortwave flux |
| HLATN | Saltwater | W m-2 | tile | total latent energy flux |
| TST | Saltwater | K | tile | surface skin temperature |
| QST | Saltwater | kg kg-1 | tile | surface specific humidity |
| TH | Saltwater | K | tile | turbulence surface temperature |
| QH | Saltwater | kg kg-1 | tile | turbulence surface specific humidity |
| UH | Saltwater | m s-1 | tile | turbulence surface zonal velocity |
| VH | Saltwater | m s-1 | tile | turbulence surface meridional velocity |
| DELTS | Saltwater | K | tile | change of surface skin temperature |
| DELQS | Saltwater | kg kg-1 | tile | change of surface specific humidity |
| CHT | Saltwater | kg m-2 s-1 | tile | surface heat exchange coefficient |
| CMT | Saltwater | kg m-2 s-1 | tile | surface momentum exchange coefficient |
| CQT | Saltwater | kg m-2 s-1 | tile | surface moisture exchange coefficient |
| CNT | Saltwater | 1 | tile | neutral drag coefficient |
| RIT | Saltwater | 1 | tile | surface bulk richardson number |
| RET | Saltwater | 1 | tile | surface reynolds number |
| FRACI | Saltwater | 1 | tile | ice covered fraction of tile |
| FRACW | Saltwater | 1 | tile | water covered fraction of tile |
| SWFLX | Saltwater | W m-2 | tile | surface net downward shortwave flux at ocean surface |
| GUST | Saltwater | m s-1 | tile | gustiness |
| VENT | Saltwater | m s-1 | tile | surface ventilation velocity |
| Z0 | Saltwater | m | tile | surface roughness |
| Z0H | Saltwater | m | tile | surface roughness for heat |
| MOT2M | Saltwater | K | tile | temperature 2m wind from MO sfc |
| MOQ2M | Saltwater | kg kg-1 | tile | humidity 2m wind from MO sfc |
| MOU2M | Saltwater | m s-1 | tile | zonal 2m wind from MO sfc |
| MOV2M | Saltwater | m s-1 | tile | meridional 2m wind from MO sfc |
| MOT10M | Saltwater | K | tile | temperature 10m wind from MO sfc |
| MOQ10M | Saltwater | kg kg-1 | tile | humidity 10m wind from MO sfc |
| MOU10M | Saltwater | m s-1 | tile | zonal 10m wind from MO sfc |
| MOV10M | Saltwater | m s-1 | tile | meridional 10m wind from MO sfc |
| MOU50M | Saltwater | m s-1 | tile | zonal 50m wind from MO sfc |
| MOV50M | Saltwater | m s-1 | tile | meridional 50m wind from MO sfc |
| TAUXO | Saltwater | N m-2 | tile | eastward stress on ocean |
| TAUYO | Saltwater | N m-2 | tile | northward stress on ocean |
| OUSTAR3 | Saltwater | m+3 s-3 | tile | ocean ustar cubed |
| UU | Saltwater | m s-1 | tile | surface wind speed |
| PS | Saltwater | Pa | tile | surface pressure |
| DISCHARGE | Saltwater | kg m-2 s-1 | tile | river discharge at ocean points |
| CO2SC | Saltwater | 1e-6 | tile | CO2 Surface Concentration Bin 001 |
| DUDP | Saltwater | kg m-2 s-1 | tile | Dust Dry Deposition |
| DUWT | Saltwater | kg m-2 s-1 | tile | Dust Wet Deposition |
| DUSD | Saltwater | kg m-2 s-1 | tile | Dust Sedimentation |
| BCDP | Saltwater | kg m-2 s-1 | tile | Black Carbon Dry Deposition |
| BCWT | Saltwater | kg m-2 s-1 | tile | Black Carbon Wet Deposition |
| OCDP | Saltwater | kg m-2 s-1 | tile | Organic Carbon Dry Deposition |
| OCWT | Saltwater | kg m-2 s-1 | tile | Organic Carbon Wet Deposition |
| FSWBAND | Saltwater | W m-2 | tile | net surface downward shortwave flux per band in air |
| FSWBANDNA | Saltwater | W m-2 | tile | net surface downward shortwave flux per band in air assuming no aerosol |
| HFLUX | Saltwater | W m-2 | tile | heat flux below saltwater ocean |
| WATERFLUX | Saltwater | kg m-2 s-1 | tile | water flux below saltwater ocean |
| SALTFLUX | Saltwater | kg m-2 s-1 | tile | salt flux below saltwater ocean |
| PENUVF | Saltwater | W m-2 | tile | downwelling uvr diffuse flux at skin base |
| PENUVR | Saltwater | W m-2 | tile | downwelling uvr direct flux at skin base |
| PENPAF | Saltwater | W m-2 | tile | downwelling par diffuse flux at skin base |
| PENPAR | Saltwater | W m-2 | tile | downwelling par direct flux at skin base |
| FSURF | Saltwater | W m-2 | tile | total surface heat flux over the whole tile |
| ISCCP_CU_UA | Satsim | 1 | xy | isccp fraction of thin lower cumulus |
| ISCCP_CU_UB | Satsim | 1 | xy | isccp fraction of thick lower cumulus |
| ISCCP_CU_OA | Satsim | 1 | xy | isccp fraction of thin higher cumulus |
| ISCCP_CU_OB | Satsim | 1 | xy | isccp fraction of thick higher cumulus |
| ISCCP_STCU_UA | Satsim | 1 | xy | isccp fraction of thin lower stratocumulus |
| ISCCP_STCU_UB | Satsim | 1 | xy | isccp fraction of thick lower stratocumulus |
| ISCCP_STCU_OA | Satsim | 1 | xy | isccp fraction of thin higher stratocumulus |
| ISCCP_STCU_OB | Satsim | 1 | xy | isccp fraction of thick higher stratocumulus |
| ISCCP_ST_UA | Satsim | 1 | xy | isccp fraction of thin lower stratus |
| ISCCP_ST_UB | Satsim | 1 | xy | isccp fraction of thick lower stratus |
| ISCCP_ST_OA | Satsim | 1 | xy | isccp fraction of thin higher stratus |
| ISCCP_ST_OB | Satsim | 1 | xy | isccp fraction of thick higher stratus |
| ISCCP_ACU_UA | Satsim | 1 | xy | isccp fraction of thin lower altocumulus |
| ISCCP_ACU_UB | Satsim | 1 | xy | isccp fraction of thick lower altocumulus |
| ISCCP_ACU_OA | Satsim | 1 | xy | isccp fraction of thin higher altocumulus |
| ISCCP_ACU_OB | Satsim | 1 | xy | isccp fraction of thick higher altocumulus |
| ISCCP_AST_UA | Satsim | 1 | xy | isccp fraction of thin lower altostratus |
| ISCCP_AST_UB | Satsim | 1 | xy | isccp fraction of thick lower altostratus |
| ISCCP_AST_OA | Satsim | 1 | xy | isccp fraction of thin higher altostratus |
| ISCCP_AST_OB | Satsim | 1 | xy | isccp fraction of thick higher altostratus |
| ISCCP_NST_UA | Satsim | 1 | xy | isccp fraction of thin lower nimbostratus |
| ISCCP_NST_UB | Satsim | 1 | xy | isccp fraction of thick lower nimbostratus |
| ISCCP_NST_OA | Satsim | 1 | xy | isccp fraction of thin higher nimbostratus |
| ISCCP_NST_OB | Satsim | 1 | xy | isccp fraction of thick higher nimbostratus |
| ISCCP_CI_UA | Satsim | 1 | xy | isccp fraction of thin lower cirrus |
| ISCCP_CI_UB | Satsim | 1 | xy | isccp fraction of thick lower cirrus |
| ISCCP_CI_MA | Satsim | 1 | xy | isccp fraction of thin middle cirrus |
| ISCCP_CI_MB | Satsim | 1 | xy | isccp fraction of thick middle cirrus |
| ISCCP_CI_OA | Satsim | 1 | xy | isccp fraction of thin higher cirrus |
| ISCCP_CI_OB | Satsim | 1 | xy | isccp fraction of thick higher cirrus |
| ISCCP_CIST_UA | Satsim | 1 | xy | isccp fraction of thin lower cirrostratus |
| ISCCP_CIST_UB | Satsim | 1 | xy | isccp fraction of thick lower cirrostratus |
| ISCCP_CIST_MA | Satsim | 1 | xy | isccp fraction of thin middle cirrostratus |
| ISCCP_CIST_MB | Satsim | 1 | xy | isccp fraction of thick middle cirrostratus |
| ISCCP_CIST_OA | Satsim | 1 | xy | isccp fraction of thin higher cirrostratus |
| ISCCP_CIST_OB | Satsim | 1 | xy | isccp fraction of thick higher cirrostratus |
| ISCCP_CB_UA | Satsim | 1 | xy | isccp fraction of thin lower cumulonimbus |
| ISCCP_CB_UB | Satsim | 1 | xy | isccp fraction of thick lower cumulonimbus |
| ISCCP_CB_MA | Satsim | 1 | xy | isccp fraction of thin middle cumulonimbus |
| ISCCP_CB_MB | Satsim | 1 | xy | isccp fraction of thick middle cumulonimbus |
| ISCCP_CB_OA | Satsim | 1 | xy | isccp fraction of thin higher cumulonimbus |
| ISCCP_CB_OB | Satsim | 1 | xy | isccp fraction of thick higher cumulonimbus |
| ISCCP_SUBV1 | Satsim | 1 | xy | isccp fraction of subvisible cloud 0 180 hPa |
| ISCCP_SUBV2 | Satsim | 1 | xy | isccp fraction of subvisible cloud 180 310 hPa |
| ISCCP_SUBV3 | Satsim | 1 | xy | isccp fraction of subvisible cloud 310 440 hPa |
| ISCCP_SUBV4 | Satsim | 1 | xy | isccp fraction of subvisible cloud 440 560 hPa |
| ISCCP_SUBV5 | Satsim | 1 | xy | isccp fraction of subvisible cloud 560 680 hPa |
| ISCCP_SUBV6 | Satsim | 1 | xy | isccp fraction of subvisible cloud 680 800 hPa |
| ISCCP_SUBV7 | Satsim | 1 | xy | isccp fraction of subvisible cloud 800 SFC hPa |
| CLISCCP1 | Satsim | 1 | xy | isccp cloud area fraction 0 180 hPa |
| CLISCCP2 | Satsim | 1 | xy | isccp cloud area fraction 180 310 hPa |
| CLISCCP3 | Satsim | 1 | xy | isccp cloud area fraction 310 440 hPa |
| CLISCCP4 | Satsim | 1 | xy | isccp cloud area fraction 440 560 hPa |
| CLISCCP5 | Satsim | 1 | xy | isccp cloud area fraction 560 680 hPa |
| CLISCCP6 | Satsim | 1 | xy | isccp cloud area fraction 680 800 hPa |
| CLISCCP7 | Satsim | 1 | xy | isccp cloud area fraction 800 SFC hPa |
| ISCCP1 | Satsim | 1 | xy | isccp cloud area fraction 0 180 hPa |
| ISCCP2 | Satsim | 1 | xy | isccp cloud area fraction 180 310 hPa |
| ISCCP3 | Satsim | 1 | xy | isccp cloud area fraction 310 440 hPa |
| ISCCP4 | Satsim | 1 | xy | isccp cloud area fraction 440 560 hPa |
| ISCCP5 | Satsim | 1 | xy | isccp cloud area fraction 560 680 hPa |
| ISCCP6 | Satsim | 1 | xy | isccp cloud area fraction 680 800 hPa |
| ISCCP7 | Satsim | 1 | xy | isccp cloud area fraction 800 SFC hPa |
| CLTISCCP | Satsim | 1 | xy | isccp cloud area fraction |
| TCLISCCP | Satsim | 1 | xy | isccp cloud area fraction |
| PCTISCCP | Satsim | Pa | xy | isccp air pressure at cloud top |
| CTPISCCP | Satsim | Pa | xy | isccp air pressure at cloud top |
| ALBISCCP | Satsim | 1 | xy | isccp cloud albedo |
| TBISCCP | Satsim | K | xy | isccp mean all sky 10.5 micron brightness temp |
| SGFCLD | Satsim | 1 | xyz | summed subgrid cloud fraction from scops |
| LIDARPMOL | Satsim | m-1 sr-1 | xyz | calipso molecular attenuated backscatter signal power |
| LIDARPTOT | Satsim | m-1 sr-1 | xyz | calipso total attenuated backscatter signal power |
| LIDARTAUTOT | Satsim | 1 | xyz | calipso optical thickess integrated from top to level z |
| RADARZETOT | Satsim | 1 | xyz | cloudsat total reflectivity |
| CLCALIPSO | Satsim | 1 | xyz | calipso total cloud fraction |
| CLLCALIPSO | Satsim | 1 | xy | calipso low level cloud fraction |
| CLMCALIPSO | Satsim | 1 | xy | calipso mid level cloud fraction |
| CLHCALIPSO | Satsim | 1 | xy | calipso high level cloud fraction |
| CLTCALIPSO | Satsim | 1 | xy | calipso total cloud fraction |
| PARASOLREFL0 | Satsim | 1 | xy | parasol reflectance |
| PARASOLREFL1 | Satsim | 1 | xy | parasol reflectance 1 |
| PARASOLREFL2 | Satsim | 1 | xy | parasol reflectance 2 |
| PARASOLREFL3 | Satsim | 1 | xy | parasol reflectance 3 |
| PARASOLREFL4 | Satsim | 1 | xy | parasol reflectance 4 |
| PARASOLREFL5 | Satsim | 1 | xy | parasol reflectance 5 |
| RADARLTCC | Satsim | 1 | xy | cloudsat calipso total cloud amount |
| CLCALIPSO2 | Satsim | 1 | xyz | calipso no cloudsat cloud fraction |
| CFADLIDARSR532_01 | Satsim | 1 | xyz | calipso scattering ratio cfad 01 |
| CFADLIDARSR532_02 | Satsim | 1 | xyz | calipso scattering ratio cfad 02 |
| CFADLIDARSR532_03 | Satsim | 1 | xyz | calipso scattering ratio cfad 03 |
| CFADLIDARSR532_04 | Satsim | 1 | xyz | calipso scattering ratio cfad 04 |
| CFADLIDARSR532_05 | Satsim | 1 | xyz | calipso scattering ratio cfad 05 |
| CFADLIDARSR532_06 | Satsim | 1 | xyz | calipso scattering ratio cfad 06 |
| CFADLIDARSR532_07 | Satsim | 1 | xyz | calipso scattering ratio cfad 07 |
| CFADLIDARSR532_08 | Satsim | 1 | xyz | calipso scattering ratio cfad 08 |
| CFADLIDARSR532_09 | Satsim | 1 | xyz | calipso scattering ratio cfad 09 |
| CFADLIDARSR532_10 | Satsim | 1 | xyz | calipso scattering ratio cfad 10 |
| CFADLIDARSR532_11 | Satsim | 1 | xyz | calipso scattering ratio cfad 11 |
| CFADLIDARSR532_12 | Satsim | 1 | xyz | calipso scattering ratio cfad 12 |
| CFADLIDARSR532_13 | Satsim | 1 | xyz | calipso scattering ratio cfad 13 |
| CFADLIDARSR532_14 | Satsim | 1 | xyz | calipso scattering ratio cfad 14 |
| CFADLIDARSR532_15 | Satsim | 1 | xyz | calipso scattering ratio cfad 15 |
| CLOUDSATCFAD01 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD02 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD03 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD04 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD05 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD06 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD07 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD08 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD09 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD10 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD11 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD12 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD13 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD14 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| CLOUDSATCFAD15 | Satsim | 1 | xyz | cloudsat radar reflectivity cfad |
| MDSCLDFRCTTL | Satsim | 1 | xy | modis cloud fraction total mean |
| MDSCLDFRCWTR | Satsim | 1 | xy | modis cloud fraction water mean |
| MDSCLDFRCH2O | Satsim | 1 | xy | modis cloud fraction water mean |
| MDSCLDFRCICE | Satsim | 1 | xy | modis cloud fraction ice mean |
| MDSCLDFRCHI | Satsim | 1 | xy | modis cloud fraction high mean |
| MDSCLDFRCMID | Satsim | 1 | xy | modis cloud fraction mid mean |
| MDSCLDFRCLO | Satsim | 1 | xy | modis cloud fraction low mean |
| MDSOPTHCKTTL | Satsim | 1 | xy | modis optical thickness total mean |
| MDSOPTHCKWTR | Satsim | 1 | xy | modis optical thickness water mean |
| MDSOPTHCKH2O | Satsim | 1 | xy | modis optical thickness water mean |
| MDSOPTHCKICE | Satsim | 1 | xy | modis optical thickness ice mean |
| MDSOPTHCKTTLLG | Satsim | 1 | xy | modis optical thickness total logmean |
| MDSOPTHCKWTRLG | Satsim | 1 | xy | modis optical thickness water logmean |
| MDSOPTHCKH2OLG | Satsim | 1 | xy | modis optical thickness water logmean |
| MDSOPTHCKICELG | Satsim | 1 | xy | modis optical thickness ice logmean |
| MDSCLDSZWTR | Satsim | 1 | xy | modis cloud particle size water mean |
| MDSCLDSZH20 | Satsim | 1 | xy | modis cloud particle size water mean |
| MDSCLDSZICE | Satsim | 1 | xy | modis cloud particle size ice mean |
| MDSCLDTOPPS | Satsim | 1 | xy | modis cloud top pressure total mean |
| MDSWTRPATH | Satsim | 1 | xy | modis liquid water path mean |
| MDSH2OPATH | Satsim | 1 | xy | modis liquid water path mean |
| MDSICEPATH | Satsim | 1 | xy | modis ice water path mean |
| MDSTAUPRSHIST11 | Satsim | 1 | xy | modis tau pressure histogram bin 1 1 |
| MDSTAUPRSHIST12 | Satsim | 1 | xy | modis tau pressure histogram bin 1 2 |
| MDSTAUPRSHIST13 | Satsim | 1 | xy | modis tau pressure histogram bin 1 3 |
| MDSTAUPRSHIST14 | Satsim | 1 | xy | modis tau pressure histogram bin 1 4 |
| MDSTAUPRSHIST15 | Satsim | 1 | xy | modis tau pressure histogram bin 1 5 |
| MDSTAUPRSHIST16 | Satsim | 1 | xy | modis tau pressure histogram bin 1 6 |
| MDSTAUPRSHIST17 | Satsim | 1 | xy | modis tau pressure histogram bin 1 7 |
| MDSTAUPRSHIST21 | Satsim | 1 | xy | modis tau pressure histogram bin 2 1 |
| MDSTAUPRSHIST22 | Satsim | 1 | xy | modis tau pressure histogram bin 2 2 |
| MDSTAUPRSHIST23 | Satsim | 1 | xy | modis tau pressure histogram bin 2 3 |
| MDSTAUPRSHIST24 | Satsim | 1 | xy | modis tau pressure histogram bin 2 4 |
| MDSTAUPRSHIST25 | Satsim | 1 | xy | modis tau pressure histogram bin 2 5 |
| MDSTAUPRSHIST26 | Satsim | 1 | xy | modis tau pressure histogram bin 2 6 |
| MDSTAUPRSHIST27 | Satsim | 1 | xy | modis tau pressure histogram bin 2 7 |
| MDSTAUPRSHIST31 | Satsim | 1 | xy | modis tau pressure histogram bin 3 1 |
| MDSTAUPRSHIST32 | Satsim | 1 | xy | modis tau pressure histogram bin 3 2 |
| MDSTAUPRSHIST33 | Satsim | 1 | xy | modis tau pressure histogram bin 3 3 |
| MDSTAUPRSHIST34 | Satsim | 1 | xy | modis tau pressure histogram bin 3 4 |
| MDSTAUPRSHIST35 | Satsim | 1 | xy | modis tau pressure histogram bin 3 5 |
| MDSTAUPRSHIST36 | Satsim | 1 | xy | modis tau pressure histogram bin 3 6 |
| MDSTAUPRSHIST37 | Satsim | 1 | xy | modis tau pressure histogram bin 3 7 |
| MDSTAUPRSHIST41 | Satsim | 1 | xy | modis tau pressure histogram bin 4 1 |
| MDSTAUPRSHIST42 | Satsim | 1 | xy | modis tau pressure histogram bin 4 2 |
| MDSTAUPRSHIST43 | Satsim | 1 | xy | modis tau pressure histogram bin 4 3 |
| MDSTAUPRSHIST44 | Satsim | 1 | xy | modis tau pressure histogram bin 4 4 |
| MDSTAUPRSHIST45 | Satsim | 1 | xy | modis tau pressure histogram bin 4 5 |
| MDSTAUPRSHIST46 | Satsim | 1 | xy | modis tau pressure histogram bin 4 6 |
| MDSTAUPRSHIST47 | Satsim | 1 | xy | modis tau pressure histogram bin 4 7 |
| MDSTAUPRSHIST51 | Satsim | 1 | xy | modis tau pressure histogram bin 5 1 |
| MDSTAUPRSHIST52 | Satsim | 1 | xy | modis tau pressure histogram bin 5 2 |
| MDSTAUPRSHIST53 | Satsim | 1 | xy | modis tau pressure histogram bin 5 3 |
| MDSTAUPRSHIST54 | Satsim | 1 | xy | modis tau pressure histogram bin 5 4 |
| MDSTAUPRSHIST55 | Satsim | 1 | xy | modis tau pressure histogram bin 5 5 |
| MDSTAUPRSHIST56 | Satsim | 1 | xy | modis tau pressure histogram bin 5 6 |
| MDSTAUPRSHIST57 | Satsim | 1 | xy | modis tau pressure histogram bin 5 7 |
| MDSTAUPRSHIST61 | Satsim | 1 | xy | modis tau pressure histogram bin 6 1 |
| MDSTAUPRSHIST62 | Satsim | 1 | xy | modis tau pressure histogram bin 6 2 |
| MDSTAUPRSHIST63 | Satsim | 1 | xy | modis tau pressure histogram bin 6 3 |
| MDSTAUPRSHIST64 | Satsim | 1 | xy | modis tau pressure histogram bin 6 4 |
| MDSTAUPRSHIST65 | Satsim | 1 | xy | modis tau pressure histogram bin 6 5 |
| MDSTAUPRSHIST66 | Satsim | 1 | xy | modis tau pressure histogram bin 6 6 |
| MDSTAUPRSHIST67 | Satsim | 1 | xy | modis tau pressure histogram bin 6 7 |
| MDSTAUPRSHIST71 | Satsim | 1 | xy | modis tau pressure histogram bin 7 1 |
| MDSTAUPRSHIST72 | Satsim | 1 | xy | modis tau pressure histogram bin 7 2 |
| MDSTAUPRSHIST73 | Satsim | 1 | xy | modis tau pressure histogram bin 7 3 |
| MDSTAUPRSHIST74 | Satsim | 1 | xy | modis tau pressure histogram bin 7 4 |
| MDSTAUPRSHIST75 | Satsim | 1 | xy | modis tau pressure histogram bin 7 5 |
| MDSTAUPRSHIST76 | Satsim | 1 | xy | modis tau pressure histogram bin 7 6 |
| MDSTAUPRSHIST77 | Satsim | 1 | xy | modis tau pressure histogram bin 7 7 |
| MISRMNCLDTP | Satsim | m | xy | MISR mead cloud top height |
| MISRCLDAREA | Satsim | 1 | xy | MISR cloud area |
| MISRLYRTP0 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP250 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP750 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP1250 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP1750 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP2250 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP2750 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP3500 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP4500 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP6000 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP8000 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP10000 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP12000 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP14000 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP16000 | Satsim | 1 | xy | MISR layer top |
| MISRLYRTP18000 | Satsim | 1 | xy | MISR layer top |
| MISRFQ0 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ250 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ750 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ1250 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ1750 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ2250 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ2750 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ3500 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ4500 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ6000 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ8000 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ10000 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ12000 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ14000 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ16000 | Satsim | 1 | xy | MISR cloud area |
| MISRFQ18000 | Satsim | 1 | xy | MISR cloud area |
| self%newvar_name(m) | Satsim | units | unk | long name |
| self%newvar_name(m) | Satsim | units | unk | long name |
| EMIS | SimpleSeaice | 1 | tile | surface emissivity |
| ALBVR | SimpleSeaice | 1 | tile | surface albedo for visible beam |
| ALBVF | SimpleSeaice | 1 | tile | surface albedo for visible diffuse |
| ALBNR | SimpleSeaice | 1 | tile | surface albedo for near infrared beam |
| ALBNF | SimpleSeaice | 1 | tile | surface albedo for near infrared diffuse |
| EVAPOUT | SimpleSeaice | kg m-2 s-1 | tile | evaporation |
| SUBLIM | SimpleSeaice | kg m-2 s-1 | tile | sublimation |
| SHOUT | SimpleSeaice | W m-2 | tile | upward sensible heat flux |
| SHICE | SimpleSeaice | W m-2 | tile | sea ice upward sensible heat flux |
| HLWUP | SimpleSeaice | W m-2 | tile | surface outgoing longwave flux |
| LWNDICE | SimpleSeaice | W m-2 | tile | sea ice net downward longwave flux |
| LWNDSRF | SimpleSeaice | W m-2 | tile | surface net downward longwave flux |
| SWNDICE | SimpleSeaice | W m-2 | tile | sea ice net downward shortwave flux |
| SWNDSRF | SimpleSeaice | W m-2 | tile | surface net downward shortwave flux |
| HLATN | SimpleSeaice | W m-2 | tile | total latent energy flux |
| HLATICE | SimpleSeaice | W m-2 | tile | sea ice latent energy flux |
| TST | SimpleSeaice | K | tile | surface skin temperature |
| QST | SimpleSeaice | kg kg-1 | tile | surface specific humidity |
| TH | SimpleSeaice | K | tile | turbulence surface temperature |
| QH | SimpleSeaice | kg kg-1 | tile | turbulence surface specific humidity |
| UH | SimpleSeaice | m s-1 | tile | turbulence surface zonal velocity |
| VH | SimpleSeaice | m s-1 | tile | turbulence surface meridional velocity |
| DELTS | SimpleSeaice | K | tile | change of surface skin temperature |
| DELQS | SimpleSeaice | kg kg-1 | tile | change of surface specific humidity |
| CHT | SimpleSeaice | kg m-2 s-1 | tile | surface heat exchange coefficient |
| CMT | SimpleSeaice | kg m-2 s-1 | tile | surface momentum exchange coefficient |
| CQT | SimpleSeaice | kg m-2 s-1 | tile | surface moisture exchange coefficient |
| CNT | SimpleSeaice | 1 | tile | neutral drag coefficient |
| RIT | SimpleSeaice | 1 | tile | surface bulk richardson number |
| RET | SimpleSeaice | 1 | tile | surface reynolds number |
| FRACI | SimpleSeaice | 1 | tile | ice covered fraction of tile |
| FRACINEW | SimpleSeaice | 1 | tile | ice covered fraction of tile after update |
| GUST | SimpleSeaice | m s-1 | tile | gustiness |
| VENT | SimpleSeaice | m s-1 | tile | surface ventilation velocity |
| Z0 | SimpleSeaice | m | tile | surface roughness |
| Z0H | SimpleSeaice | m | tile | surface roughness for heat |
| MOT2M | SimpleSeaice | K | tile | temperature 2m wind from MO sfc |
| MOQ2M | SimpleSeaice | kg kg-1 | tile | humidity 2m wind from MO sfc |
| MOU2M | SimpleSeaice | m s-1 | tile | zonal 2m wind from MO sfc |
| MOV2M | SimpleSeaice | m s-1 | tile | meridional 2m wind from MO sfc |
| MOT10M | SimpleSeaice | K | tile | temperature 10m wind from MO sfc |
| MOQ10M | SimpleSeaice | kg kg-1 | tile | humidity 10m wind from MO sfc |
| MOU10M | SimpleSeaice | m s-1 | tile | zonal 10m wind from MO sfc |
| MOV10M | SimpleSeaice | m s-1 | tile | meridional 10m wind from MO sfc |
| MOU50M | SimpleSeaice | m s-1 | tile | zonal 50m wind from MO sfc |
| MOV50M | SimpleSeaice | m s-1 | tile | meridional 50m wind from MO sfc |
| TAUXI | SimpleSeaice | N m-2 | tile | eastward stress over ice |
| TAUYI | SimpleSeaice | N m-2 | tile | northward stress over ice |
| PENUVR | SimpleSeaice | W m-2 | tile | penetrative uvr direct flux through sea ice |
| PENUVF | SimpleSeaice | W m-2 | tile | penetrative uvr diffuse flux through sea ice |
| PENPAR | SimpleSeaice | W m-2 | tile | penetrative par direct flux through sea ice |
| PENPAF | SimpleSeaice | W m-2 | tile | penetrative par diffuse flux through sea ice |
| TFREEZE | SimpleSeaice | K | tile | freezing temperature for interface layer |
| PICE | SimpleSeaice | Pa | tile | sea ice pressure loading |
| FSURF | SimpleSeaice | W m-2 | tile | total surface heat flux over the whole tile |
| FRESH | SimpleSeaice | kg m-2 s-1 | tile | fresh water flux to ocean |
| FSALT | SimpleSeaice | kg m-2 s-1 | tile | salt flux to ocean |
| FHOCN | SimpleSeaice | W m-2 | tile | actual ocean ice flux |
| GHTSKIN | SimpleSeaice | W m-2 | tile | Ground heating for skin temp |
| FSW | Solar | W m-2 | xyz | net downward shortwave flux in air |
| FSC | Solar | W m-2 | xyz | net downward shortwave flux in air assuming clear sky |
| FSWNA | Solar | W m-2 | xyz | net downward shortwave flux in air assuming no aerosol |
| FSCNA | Solar | W m-2 | xyz | net downward shortwave flux in air assuming clear sky and no aerosol |
| FSWD | Solar | W m-2 | xyz | downward shortwave flux in air |
| FSCD | Solar | W m-2 | xyz | downward shortwave flux in air assuming clear sky |
| FSWDNA | Solar | W m-2 | xyz | downward shortwave flux in air assuming no aerosol |
| FSCDNA | Solar | W m-2 | xyz | downward shortwave flux in air assuming clear sky and no aerosol |
| FSWU | Solar | W m-2 | xyz | upward shortwave flux in air |
| FSCU | Solar | W m-2 | xyz | upward shortwave flux in air assuming clear sky |
| FSWUNA | Solar | W m-2 | xyz | upward shortwave flux in air assuming no aerosol |
| FSCUNA | Solar | W m-2 | xyz | upward shortwave flux in air assuming clear sky and no aerosol |
| FSWBAND | Solar | W m-2 | xy | net surface downward shortwave flux per band in air |
| FSWBANDNA | Solar | W m-2 | xy | net surface downward shortwave flux per band in air assuming no aerosol |
| DRUVRN | Solar | 1 | xy | normalized surface downwelling ultraviolet beam flux |
| DFUVRN | Solar | 1 | xy | normalized surface downwelling ultraviolet diffuse flux |
| DRPARN | Solar | 1 | xy | normalized surface downwelling par beam flux |
| DFPARN | Solar | 1 | xy | normalized surface downwelling par diffuse flux |
| DRNIRN | Solar | 1 | xy | normalized surface downwelling nearinfrared beam flux |
| DFNIRN | Solar | 1 | xy | normalized surface downwelling nearinfrared diffuse flux |
| DRNUVR | Solar | W m-2 | xy | surface downwelling ultraviolet beam normal flux |
| DRNPAR | Solar | W m-2 | xy | surface downwelling par beam normal flux |
| DRNNIR | Solar | W m-2 | xy | surface downwelling nearinfrared beam normal flux |
| DRUVR | Solar | W m-2 | xy | surface downwelling ultraviolet beam flux |
| DFUVR | Solar | W m-2 | xy | surface downwelling ultraviolet diffuse flux |
| DRPAR | Solar | W m-2 | xy | surface downwelling par beam flux |
| DFPAR | Solar | W m-2 | xy | surface downwelling par diffuse flux |
| DRNIR | Solar | W m-2 | xy | surface downwelling nearinfrared beam flux |
| DFNIR | Solar | W m-2 | xy | surface downwelling nearinfrared diffuse flux |
| FCLD | Solar | 1 | xyz | cloud area fraction |
| CLDLO | Solar | 1 | xy | cloud area fraction for low clouds |
| CLDMD | Solar | 1 | xy | cloud area fraction for middle clouds |
| CLDHI | Solar | 1 | xy | cloud area fraction for high clouds |
| CLDTT | Solar | 1 | xy | total cloud area fraction |
| TAULO | Solar | 1 | xy | in cloud optical thickness of low clouds |
| TAUMD | Solar | 1 | xy | in cloud optical thickness of middle clouds |
| TAUHI | Solar | 1 | xy | in cloud optical thickness of high clouds(EXPORT) |
| TAUTT | Solar | 1 | xy | in cloud optical thickness of all clouds |
| TAUCLI | Solar | 1 | xyz | in cloud optical thickness for ice clouds |
| TAUCLW | Solar | 1 | xyz | in cloud optical thickness for liquid clouds |
| TAUCLR | Solar | 1 | xyz | in cloud optical thickness for falling rain |
| TAUCLS | Solar | 1 | xyz | in cloud optical thickness for falling snow |
| RSCS | Solar | W m-2 | xy | surface net downward shortwave flux assuming clear sky |
| RSRS | Solar | W m-2 | xy | surface net downward shortwave flux |
| RSCSNA | Solar | W m-2 | xy | surface net downward shortwave flux assuming clear sky and no aerosol |
| RSRSNA | Solar | W m-2 | xy | surface net downward shortwave flux assuming no aerosol |
| SLRSF | Solar | W m-2 | xy | surface incoming shortwave flux |
| SLRSFC | Solar | W m-2 | xy | surface incoming shortwave flux assuming clear sky |
| SLRSFNA | Solar | W m-2 | xy | surface incoming shortwave flux assuming clean sky |
| SLRSFCNA | Solar | W m-2 | xy | surface incoming shortwave flux assuming clear clean sky |
| SLRSUF | Solar | W m-2 | xy | surface outgoing shortwave flux |
| SLRSUFC | Solar | W m-2 | xy | surface outgoing shortwave flux assuming clear sky |
| SLRSUFNA | Solar | W m-2 | xy | surface outgoing shortwave flux assuming clean sky |
| SLRSUFCNA | Solar | W m-2 | xy | surface outgoing shortwave flux assuming clear clean sky |
| OSR | Solar | W m-2 | xy | toa outgoing shortwave flux |
| OSRCLR | Solar | W m-2 | xy | toa outgoing shortwave flux assuming clear sky |
| OSRNA | Solar | W m-2 | xy | toa outgoing shortwave flux no aerosol |
| OSRCNA | Solar | W m-2 | xy | toa outgoing shortwave flux no aerosol clear sky |
| RSR | Solar | W m-2 | xy | toa net downward shortwave flux |
| RSC | Solar | W m-2 | xy | toa net downward shortwave flux assuming clear sky |
| RSRNA | Solar | W m-2 | xy | toa net downward shortwave flux assuming no aerosol |
| RSCNA | Solar | W m-2 | xy | toa net downward shortwave flux assuming clear sky and no aerosol |
| SLRTP | Solar | W m-2 | xy | toa incoming shortwave flux |
| ALBEDO | Solar | 1 | xy | surface albedo |
| ALBVR | Solar | 1 | xy | surface albedo for visible beam |
| ALBVF | Solar | 1 | xy | surface albedo for visible diffuse |
| ALBNR | Solar | 1 | xy | surface albedo for near infrared beam |
| ALBNF | Solar | 1 | xy | surface albedo for near infrared diffuse |
| COSZ | Solar | 1 | xy | cosine of the solar zenith angle |
| MCOSZ | Solar | 1 | xy | mean cosine of the solar zenith angle |
| CLDTMP | Solar | K | xy | cloud top temperature |
| CLDPRS | Solar | Pa | xy | cloud top pressure |
| AERO | StratChem | kg kg-1 | xyz | aerosol mass mixing ratios |
| AERO_DP | StratChem | kg m-2 s-1 | xy | aerosol deposition |
| SZARAD | StratChem | rad | xy | solar zenith angle |
| SCBASEK | StratChem | 1 | xy | stratosphere base layer |
| N2OFLX | StratChem | kg s-1 | xy | derived N2O surface flux |
| CH4FLX | StratChem | kg s-1 | xy | derived CH4 surface flux |
| F11FLX | StratChem | kg s-1 | xy | derived CFC-11 surface flux |
| F113FLX | StratChem | kg s-1 | xy | derived CFC-113 surface flux |
| F12FLX | StratChem | kg s-1 | xy | derived CFC-12 surface flux |
| HCFC22FLX | StratChem | kg s-1 | xy | derived HCFC22 surface flux |
| HCFC141BFLX | StratChem | kg s-1 | xy | derived HCFC141b surface flux |
| HCFC142BFLX | StratChem | kg s-1 | xy | derived HCFC142b surface flux |
| CCL4FLX | StratChem | kg s-1 | xy | derived CCl4 surface flux |
| MCFFLX | StratChem | kg s-1 | xy | derived CH3CCl3 surface flux |
| CH3CLFLX | StratChem | kg s-1 | xy | derived CH3Cl surface flux |
| CH3BRFLX | StratChem | kg s-1 | xy | derived CH3Br surface flux |
| H1211FLX | StratChem | kg s-1 | xy | derived H1211 surface flux |
| H1301FLX | StratChem | kg s-1 | xy | derived H1301 surface flux |
| H1202FLX | StratChem | kg s-1 | xy | derived H1202 surface flux |
| H2402FLX | StratChem | kg s-1 | xy | derived H2402 surface flux |
| SCTO3 | StratChem | dobsons | xy | total ozone from StratChem |
| SCTTO3 | StratChem | dobsons | xy | tropospheric total ozone from StratChem |
| SCTROPP | StratChem | Pa | xy | tropopause pressure used in StratChem |
| AGCMTROPP | StratChem | Pa | xy | tropopause pressure imported into StratChem |
| NATSAD | StratChem | m-1 | xyz | surface area density nitric acid trihydrate PSC |
| ICESAD | StratChem | m-1 | xyz | surface area density water ice PSC |
| O3 | StratChem | kg kg-1 | xyz | ozone mass mixing ratio |
| O3PPMV | StratChem | ppmv | xyz | ozone volume mixing ratio |
| OX_TEND | StratChem | mol mol-1 s-1 | xyz | tendency of odd oxygen mixing ratio due to chemistry |
| H2O_TEND | StratChem | kg kg-1 s-1 | xyz | tendency of water vapor mixing ratio due to chemistry |
| OX_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change OX |
| NOX_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change NOX |
| HNO3_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HNO3 |
| N2O5_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change N2O5 |
| HO2NO2_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HO2NO2 |
| CLONO2_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CLONO2 |
| CLX_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CLX |
| HCL_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HCL |
| HOCL_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HOCL |
| H2O2_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change H2O2 |
| BRX_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change BRX |
| N2O_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change N2O |
| CL2_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CL2 |
| OCLO_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change OCLO |
| BRCL_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change BRCL |
| HBR_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HBR |
| BRONO2_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change BRONO2 |
| CH4_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CH4 |
| HOBR_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HOBR |
| CH3OOH_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CH3OOH |
| CO_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CO |
| HNO3COND_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HNO3COND |
| CFC11_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CFC11 |
| CFC12_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CFC12 |
| CFC113_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CFC113 |
| CFC114_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CFC114 |
| CFC115_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CFC115 |
| HCFC22_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HCFC22 |
| HCFC141B_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HCFC141B |
| HCFC142B_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HCFC142B |
| CCL4_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CCL4 |
| CH3CCL3_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CH3CCL3 |
| CH3CL_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CH3CL |
| CH3BR_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CH3BR |
| H1301_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change H1301 |
| H1211_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change H1211 |
| H1202_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change H1202 |
| H2402_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change H2402 |
| CHBR3_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change bromoform |
| CH2BR2_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change Dibromomethane |
| CH2BRCL_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CH2BRCL |
| CHBRCL2_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CHBRCL2 |
| CHBR2CL_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CHBR2CL |
| HFC23_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HFC23 |
| HFC32_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HFC32 |
| HFC125_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HFC125 |
| HFC134A_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HFC134A |
| HFC143A_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HFC143A |
| HFC152A_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HFC152A |
| CO2B_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change lat-depedent CO2 |
| SF6B_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change SF6 |
| AOADAYS_SCTEND | StratChem | days s-1 | xyz | chemical rate of change AOADAYS |
| QQJ001 | StratChem | mol mol-1 s-1 | xyz | J-CFC11 |
| QQJ002 | StratChem | mol mol-1 s-1 | xyz | J-CFC12 |
| QQJ003 | StratChem | mol mol-1 s-1 | xyz | J-CFC113 |
| QQJ004 | StratChem | mol mol-1 s-1 | xyz | J-CCL4 |
| QQJ005 | StratChem | mol mol-1 s-1 | xyz | J-N2O |
| QQJ006 | StratChem | mol mol-1 s-1 | xyz | J-CH3CCL3 |
| QQJ007 | StratChem | mol mol-1 s-1 | xyz | J-H1301 |
| QQJ008 | StratChem | mol mol-1 s-1 | xyz | J-H1211 |
| QQJ009 | StratChem | mol mol-1 s-1 | xyz | J-H1202 |
| QQJ010 | StratChem | mol mol-1 s-1 | xyz | J-H2402 |
| QQJ011 | StratChem | mol mol-1 s-1 | xyz | J-HCFC141B |
| QQJ012 | StratChem | mol mol-1 s-1 | xyz | J-HCFC142B |
| QQJ013 | StratChem | mol mol-1 s-1 | xyz | J-CHBR3 |
| QQJ014 | StratChem | mol mol-1 s-1 | xyz | J-CH2BR2 |
| QQJ015 | StratChem | mol mol-1 s-1 | xyz | J-CH2BRCL |
| QQJ016 | StratChem | mol mol-1 s-1 | xyz | J-CHBRCL2 |
| QQJ017 | StratChem | mol mol-1 s-1 | xyz | J-CHBR2CL |
| QQJ018 | StratChem | mol mol-1 s-1 | xyz | QQJ018 |
| QQJ019 | StratChem | mol mol-1 s-1 | xyz | QQJ019 |
| QQJ020 | StratChem | mol mol-1 s-1 | xyz | QQJ020 |
| QQK001 | StratChem | mol mol-1 s-1 | xyz | K-OH-CH4 |
| QQK002 | StratChem | mol mol-1 s-1 | xyz | K-OH-CH3CCL3 |
| QQK003 | StratChem | mol mol-1 s-1 | xyz | K-OH-HCFC22 |
| QQK004 | StratChem | mol mol-1 s-1 | xyz | K-OH-HCFC141B |
| QQK005 | StratChem | mol mol-1 s-1 | xyz | K-OH-HCFC142B |
| QQK006 | StratChem | mol mol-1 s-1 | xyz | K-OH-CH3CL |
| QQK007 | StratChem | mol mol-1 s-1 | xyz | K-OH-CH3BR |
| QQK008 | StratChem | mol mol-1 s-1 | xyz | K-OH-CHBR3 |
| QQK009 | StratChem | mol mol-1 s-1 | xyz | K-OH-CH2BR2 |
| QQK010 | StratChem | mol mol-1 s-1 | xyz | K-OH-CH2BRCL |
| QQK011 | StratChem | mol mol-1 s-1 | xyz | K-OH-CHBRCL2 |
| QQK012 | StratChem | mol mol-1 s-1 | xyz | K-OH-CHBR2CL |
| QQK013 | StratChem | mol mol-1 s-1 | xyz | K-OH-HFC23 |
| QQK014 | StratChem | mol mol-1 s-1 | xyz | K-OH-HFC32 |
| QQK015 | StratChem | mol mol-1 s-1 | xyz | K-OH-HFC125 |
| QQK016 | StratChem | mol mol-1 s-1 | xyz | K-OH-HFC134A |
| QQK017 | StratChem | mol mol-1 s-1 | xyz | K-OH-HFC143A |
| QQK018 | StratChem | mol mol-1 s-1 | xyz | K-OH-HFC152A |
| QQK019 | StratChem | mol mol-1 s-1 | xyz | K-O1D-CFC11 |
| QQK020 | StratChem | mol mol-1 s-1 | xyz | K-O1D-CFC12 |
| QQK021 | StratChem | mol mol-1 s-1 | xyz | K-O1D-CFC113 |
| QQK022 | StratChem | mol mol-1 s-1 | xyz | K-O1D-HCFC22 |
| QQK023 | StratChem | mol mol-1 s-1 | xyz | K-O1D-HCFC141B |
| QQK024 | StratChem | mol mol-1 s-1 | xyz | K-O1D-HCFC142B |
| QQK025 | StratChem | mol mol-1 s-1 | xyz | K-O1D-CH4 |
| QQK026 | StratChem | mol mol-1 s-1 | xyz | K-O1D-N2O |
| QQK027 | StratChem | mol mol-1 s-1 | xyz | K-O1D-HFC23 |
| QQK028 | StratChem | mol mol-1 s-1 | xyz | K-O1D-HFC32 |
| QQK029 | StratChem | mol mol-1 s-1 | xyz | K-O1D-HFC125 |
| QQK030 | StratChem | mol mol-1 s-1 | xyz | K-O1D-HFC134A |
| QQK031 | StratChem | mol mol-1 s-1 | xyz | K-O1D-HFC143A |
| QQK032 | StratChem | mol mol-1 s-1 | xyz | K-O1D-HFC152A |
| QQK033 | StratChem | mol mol-1 s-1 | xyz | QQK033 |
| QQK034 | StratChem | mol mol-1 s-1 | xyz | QQK034 |
| QQK035 | StratChem | mol mol-1 s-1 | xyz | QQK035 |
| OCS_JRATE | StratChem | s-1 | xyz | J-OCS |
| rDryAir | StratChem | mol mol-1 | xyz | ratio of dry air over moist air |
| MCFOCNLOSS | StratChem | kg s-1 | xy | surface ocean loss rates of ch3ccl3 |
| CTCOCNLOSS | StratChem | kg s-1 | xy | surface ocean loss rates of ccl4 |
| CTCLNDLOSS | StratChem | kg s-1 | xy | surface land loss rates of ccl4 |
| U | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| V | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| W | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| T | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| S | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| TH | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PLE | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PL | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| ZLE | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PREF | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| AK | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| BK | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PLK | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PKE | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PS | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DELP | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| TA | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| QA | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| SPEED | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DZ | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| TROPP_BLENDED | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PV | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| TV | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| OMEGA | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| EPV | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PEANA | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DTHVDTANAINT | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PEPHY | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DTHVDTPHYINT | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DQVDTANAINT | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DQLDTANAINT | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DQIDTANAINT | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DOXDTANAINT | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| AREA | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| U_DGRID | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| V_DGRID | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PT | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PE | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| QV_DYN_IN | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| T_DYN_IN | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| U_DYN_IN | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| V_DYN_IN | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| PLE_DYN_IN | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DTDTDYN | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DQVDTDYN | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DXC | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| ALBVR | Surface | 1 | xy | surface albedo for visible beam |
| ALBVF | Surface | 1 | xy | surface albedo for visible diffuse |
| ALBNR | Surface | 1 | xy | surface albedo for nearinfrared beam |
| ALBNF | Surface | 1 | xy | surface albedo for nearinfraed diffuse |
| EMIS | Surface | 1 | xy | surface emissivity |
| Z0 | Surface | m | xy | surface roughness |
| Z0H | Surface | m | xy | surface roughness for heat |
| RI | Surface | 1 | xy | surface bulk richardson number |
| RE | Surface | 1 | xy | surface reynolds number |
| FRACI | Surface | 1 | xy | ice covered fraction of tile |
| QDWL | Surface | kg kg-1 | xy | surface liquid condensate |
| QFRL | Surface | kg kg-1 | xy | surface ice condensate |
| SHAT | Surface | m+2 s-2 | xy | effective surface dry static energy |
| DELUS | Surface | m s-1 | xy | change of surface eastward velocity |
| DELVS | Surface | m s-1 | xy | change of surface northward velocity |
| DELSS | Surface | m+2 s-2 | xy | change of surface dry static energy |
| DELTS | Surface | K | xy | change of surface skin temperature |
| DELQS | Surface | kg kg-1 | xy | change of surface specific humidity |
| DLQLL | Surface | kg kg-1 | xy | change of surface liquid condensate |
| DLQIL | Surface | kg kg-1 | xy | change of surface frozen condensate |
| FRLAND | Surface | 1 | xy | fraction of land |
| FRLANDICE | Surface | 1 | xy | fraction of land ice |
| FRLAKE | Surface | 1 | xy | fraction of lake |
| FROCEAN | Surface | 1 | xy | fraction of ocean |
| USTAR | Surface | m s-1 | xy | surface velocity scale |
| TSTAR | Surface | K | xy | surface temperature scale |
| QSTAR | Surface | kg kg-1 | xy | surface moisture scale |
| BSTAR | Surface | m s-2 | xy | surface buoyancy scale |
| TSOIL1 | Surface | K | xy | soil temperatures layer 1 |
| TSOIL2 | Surface | K | xy | soil temperatures layer 2 |
| TSOIL3 | Surface | K | xy | soil temperatures layer 3 |
| TSOIL4 | Surface | K | xy | soil temperatures layer 4 |
| TSOIL5 | Surface | K | xy | soil temperatures layer 5 |
| TSOIL6 | Surface | K | xy | soil temperatures layer 6 |
| ASNOW | Surface | 1 | xy | fractional area of land snowcover |
| SHSNOW | Surface | W m-2 | xy | downward heat flux into snow |
| AVETSNOW | Surface | K | xy | averaged snow temperature |
| TPSNOW | Surface | K | xy | surface temperature of snow |
| TPSAT | Surface | K | xy | surface temperature of saturated zone |
| TPUNST | Surface | K | xy | surface temperature of unsaturated zone |
| TPWLT | Surface | K | xy | surface temperature of wilted zone |
| TPSURF | Surface | K | xy | surface temperature of land incl snow |
| FRSAT | Surface | 1 | xy | fractional area of saturated zone |
| FRUST | Surface | 1 | xy | fractional area of unsaturated zone |
| FRWLT | Surface | 1 | xy | fractional area of wilting zone |
| SNOMAS | Surface | kg m-2 | xy | snow mass |
| WET1 | Surface | 1 | xy | surface soil wetness |
| WET2 | Surface | 1 | xy | root zone soil wetness |
| WET3 | Surface | 1 | xy | ave prof soil moisture |
| WCSF | Surface | m3 m-3 | xy | water surface layer |
| WCRZ | Surface | m3 m-3 | xy | water root zone |
| WCPR | Surface | m3 m-3 | xy | water profile |
| LAI | Surface | 1 | xy | leaf area index |
| GRN | Surface | 1 | xy | greenness fraction |
| Z2CH | Surface | m | xy | canopy height |
| ROOTL | Surface | m m-3 | xy | root length |
| SH | Surface | W m-2 | xy | sensible heat flux from turbulence |
| TAUX | Surface | N m-2 | xy | eastward surface stress |
| TAUY | Surface | N m-2 | xy | northward surface stress |
| EVAP | Surface | kg m-2 s-1 | xy | evaporation from turbulence |
| U10M | Surface | m s-1 | xy | 10-meter eastward wind |
| V10M | Surface | m s-1 | xy | 10-meter northward wind |
| U10N | Surface | m s-1 | xy | equivalent neutral 10-meter eastward wind |
| V10N | Surface | m s-1 | xy | equivalent neutral 10-meter northward wind |
| U50M | Surface | m s-1 | xy | 50-meter eastward wind |
| V50M | Surface | m s-1 | xy | 50-meter northward wind |
| T10M | Surface | K | xy | 10-meter air temperature |
| Q10M | Surface | kg kg-1 | xy | 10-meter specific humidity |
| U2M | Surface | m s-1 | xy | 2-meter eastward wind |
| V2M | Surface | m s-1 | xy | 2-meter northward wind |
| T2M | Surface | K | xy | 2-meter air temperature |
| Q2M | Surface | kg kg-1 | xy | 2-meter specific humidity |
| TA | Surface | K | xy | surface air temperature |
| QA | Surface | kg kg-1 | xy | surface air specific humidity |
| UA | Surface | m s-1 | xy | surface eastward wind |
| VA | Surface | m s-1 | xy | surface northward wind |
| GUST | Surface | m s-1 | xy | gustiness |
| VENT | Surface | m s-1 | xy | surface ventilation velocity |
| LWI | Surface | 1 | xy | land(1) water(0) ice(2) flag |
| SNOWDP | Surface | m | xy | snow depth |
| TAUXW | Surface | N m-2 | xy | eastward stress over water |
| TAUYW | Surface | N m-2 | xy | northward stress over water |
| TAUXI | Surface | N m-2 | xy | eastward stress over ice |
| TAUYI | Surface | N m-2 | xy | northward stress over ice |
| SHWTR | Surface | W m-2 | xy | open water upward sensible heat flux |
| SHICE | Surface | W m-2 | xy | sea ice upward sensible heat flux |
| HLATWTR | Surface | W m-2 | xy | open water latent energy flux |
| HLATICE | Surface | W m-2 | xy | sea ice latent energy flux |
| LWNDWTR | Surface | W m-2 | xy | open water net downward longwave flux |
| LWNDICE | Surface | W m-2 | xy | sea ice net downward longwave flux |
| SWNDWTR | Surface | W m-2 | xy | open water net downward shortwave flux |
| SWNDICE | Surface | W m-2 | xy | sea ice net downward shortwave flux |
| SNOWOCN | Surface | kg m-2 s-1 | xy | ocean snowfall |
| RAINOCN | Surface | kg m-2 s-1 | xy | ocean rainfall |
| EVAPOUT | Surface | kg m-2 s-1 | xy | evaporation |
| SUBLIM | Surface | kg m-2 s-1 | xy | sublimation |
| SHOUT | Surface | W m-2 | xy | upward sensible heat flux |
| LST | Surface | K | xy | land surface skin temperature |
| CDCR2 | Surface | kg m-2 | xy | max water content |
| DISCHARGE | Surface | kg m-2 s-1 | xy | river discharge at ocean points |
| RUNOFF | Surface | kg m-2 s-1 | xy | runoff flux |
| DRAINAGE | Surface | kg m-2 s-1 | xy | river drainage at ocean points |
| EVPINT | Surface | W m-2 | xy | interception loss energy flux |
| EVPSOI | Surface | W m-2 | xy | baresoil evap energy flux |
| EVPVEG | Surface | W m-2 | xy | transpiration energy flux |
| EVPICE | Surface | W m-2 | xy | snow ice evaporation energy flux |
| EVPSNO | Surface | W m-2 | xy | snowpack evaporation energy flux |
| WAT10CM | Surface | kg m-2 | xy | soil moisture in Upper 10cm |
| WATSOI | Surface | kg m-2 | xy | total soil moisture |
| ICESOI | Surface | kg m-2 | xy | soil frozen water content |
| BASEFLOW | Surface | kg m-2 s-1 | xy | baseflow flux |
| RUNSURF | Surface | kg m-2 s-1 | xy | overland runoff including throughflow |
| EVLAND | Surface | kg m-2 s-1 | xy | Evaporation land |
| PRLAND | Surface | kg m-2 s-1 | xy | Total precipitation land |
| SNOLAND | Surface | kg m-2 s-1 | xy | snowfall land |
| DRPARLAND | Surface | W m-2 | xy | surface downwelling par beam flux |
| DFPARLAND | Surface | W m-2 | xy | surface downwelling par diffuse flux |
| LHSNOW | Surface | W m-2 | xy | Latent heat flux snow |
| TCSORIG | Surface | K | xy | Input tc for snow |
| TPSN1IN | Surface | K | xy | Input temp of top snow lev |
| TPSN1OUT | Surface | K | xy | Output temp of top snow lev |
| SWNETSNOW | Surface | W m-2 | xy | Net shortwave snow |
| LWUPSNOW | Surface | W m-2 | xy | Net longwave snow |
| LWDNSNOW | Surface | W m-2 | xy | Net longwave snow |
| GHSNOW | Surface | W m-2 | xy | Ground heating snow |
| LHLAND | Surface | W m-2 | xy | Latent heat flux land |
| SHLAND | Surface | W m-2 | xy | Sensible heat flux land |
| SWLAND | Surface | W m-2 | xy | Net shortwave land |
| SWDOWNLAND | Surface | W m-2 | xy | Incident shortwave land |
| LWLAND | Surface | W m-2 | xy | Net longwave land |
| GHLAND | Surface | W m-2 | xy | Ground heating land |
| GHTSKIN | Surface | W m-2 | xy | Ground heating for skin temp |
| SMLAND | Surface | kg m-2 s-1 | xy | Snowmelt flux land |
| QINFIL | Surface | kg m-2 s-1 | xy | Soil water infiltration rate |
| TWLAND | Surface | kg m-2 | xy | Avail water storage land |
| TELAND | Surface | J m-2 | xy | Total energy storage land |
| TSLAND | Surface | kg m-2 | xy | Total snow storage land |
| DWLAND | Surface | kg m-2 s-1 | xy | rate of change of total land water |
| DHLAND | Surface | W m-2 | xy | rate of change of total land energy |
| SPLAND | Surface | W m-2 | xy | rate of spurious land energy source |
| SPWATR | Surface | kg m-2 s-1 | xy | rate of spurious land water source |
| SPSNOW | Surface | W m-2 | xy | rate of spurious snow energy |
| SMELT | Surface | kg m-2 s-1 | xy | snowmelt flux |
| HLWUP | Surface | W m-2 | xy | surface outgoing longwave flux |
| LWNDSRF | Surface | W m-2 | xy | surface net downward longwave flux |
| SWNDSRF | Surface | W m-2 | xy | surface net downward shortwave flux |
| LHFX | Surface | W m-2 | xy | total latent energy flux |
| ACCUM | Surface | kg m-2 s-1 | xy | net ice accumulation rate |
| ITY | Surface | 1 | xy | vegetation type |
| NITY | Surface | 1 | xy | NCEP vegetation type |
| PCU | Surface | kg m-2 s-1 | xy | liquid water convective precipitation |
| PLS | Surface | kg m-2 s-1 | xy | liquid water large scale precipitation |
| PRECTOT | Surface | kg m-2 s-1 | xy | total precipitation |
| SNO | Surface | kg m-2 s-1 | xy | snowfall |
| ICE | Surface | kg m-2 s-1 | xy | icefall |
| FRZR | Surface | kg m-2 s-1 | xy | freezing rain fall |
| TSKINW | Surface | K | xy | open water skin temperature |
| TSKINI | Surface | K | xy | sea ice skin temperature |
| HICE | Surface | m | xy | grid cell mean ice thickness |
| HSNO | Surface | m | xy | grid cell mean snow thickness |
| FRZMLT | Surface | W m-2 | xy | freezing melting potential |
| TSKINWCICE | Surface | K | xy | CICE water skin temperature |
| ISTSFC | Surface | C | xy | snow or ice surface temperature |
| SSKINW | Surface | psu | xy | sea skin layer salinity |
| MELTT | Surface | m s-1 | xy | top ice melt |
| MELTB | Surface | m s-1 | xy | basal ice melt |
| MELTL | Surface | m s-1 | xy | lateral ice melt |
| MELTS | Surface | m s-1 | xy | snow melt |
| FRAZIL | Surface | m s-1 | xy | frazil ice growth |
| CONGEL | Surface | m s-1 | xy | congelation ice growth |
| SNOICE | Surface | m s-1 | xy | snow-ice formation |
| DAIDTT | Surface | \\ day-1 | xy | ice area tendency dueto thermodynamics |
| DVIDTT | Surface | cm day-1 | xy | ice volume tendency dueto thermodynamics |
| DAIDTD | Surface | \\ day-1 | xy | ice area tendency dueto dynamics |
| DVIDTD | Surface | cm day-1 | xy | ice volume tendency dueto dynamics |
| FBOT | Surface | W m-2 | xy | net downward heat flux from ice to ocean |
| HFLUX | Surface | W m-2 | xy | heat flux bw saltwater ocean |
| WATERFLUX | Surface | kg m-2 s-1 | xy | FRESHWATER flux bw saltwater ocean |
| SALTFLUX | Surface | kg m-2 s-1 | xy | salt flux bw saltwater ocean |
| FSWTHRU | Surface | W m-2 | xy | SW flux thru ice to ocean |
| FSWABS | Surface | W m-2 | xy | SW flux absorbed by skin layer |
| USTARI | Surface | m s-1 | xy | ice ocean friction velocity |
| FHOCN | Surface | W m-2 | xy | actual ocean ice flux |
| WESNN1 | Surface | kg m-2 | xy | snow mass layer 1 |
| WESNN2 | Surface | kg m-2 | xy | snow mass layer 2 |
| WESNN3 | Surface | kg m-2 | xy | snow mass layer 3 |
| CAPAC | Surface | kg m-2 | xy | interception reservoir capac |
| T2MDEW | Surface | K | xy | dew point temperature at 2 m |
| T2MWET | Surface | K | xy | wet bulb temperature at 2 m |
| RH2M | Surface | % | xy | near-surface relative humidity |
| UU10M | Surface | m s-1 | xy | near-surface wind speed |
| DCOOL | Surface | m | xy | depth of cool layer |
| DWARM | Surface | m | xy | depth at base of warm layer |
| TDROP | Surface | K | xy | temperature drop across cool layer |
| QCOOL | Surface | W m-2 | xy | net cooling in cool layer |
| SWCOOL | Surface | W m-2 | xy | solar heating in cool layer |
| USTARW | Surface | m s-1 | xy | ustar over water layer |
| TBAR | Surface | K | xy | mean temperature of interface layer |
| LCOOL | Surface | 1 | xy | Saunders parameter |
| BCOOL | Surface | m+2 s-3 | xy | buoyancy generation in cool layer |
| TDEL | Surface | K | xy | temperature at base of cool layer |
| TS_FOUND | Surface | K | xy | foundation temperature for interface layer |
| QWARM | Surface | W m-2 | xy | net heating in warm layer |
| SWWARM | Surface | W m-2 | xy | solar heating in warm layer |
| LANGM | Surface | 1 | xy | Langmuir number |
| PHIW | Surface | 1 | xy | Similarity function in warm layer |
| TAUTW | Surface | s | xy | relaxation time of TW to TS FOUND |
| ZETA_W | Surface | 1 | xy | Stability parameter in Warm Layer |
| TWMTF | Surface | K | xy | departure of mean interface temperature from foundation temperature |
| RDU001 | Surface | kg m-2 | xy | dust mass in snow bin 1 |
| RDU002 | Surface | kg m-2 | xy | dust mass in snow bin 2 |
| RDU003 | Surface | kg m-2 | xy | dust mass in snow bin 3 |
| RDU004 | Surface | kg m-2 | xy | dust mass in snow bin 4 |
| RDU005 | Surface | kg m-2 | xy | dust mass in snow bin 5 |
| RBC001 | Surface | kg m-2 | xy | hydrophobic black carbon mass in snow bin 1 |
| RBC002 | Surface | kg m-2 | xy | hydrophilic black carbon mass in snow bin 2 |
| ROC001 | Surface | kg m-2 | xy | hydrophobic organic carbon mass in snow bin 1 |
| ROC002 | Surface | kg m-2 | xy | hydrophilic organic carbon mass in snow bin 2 |
| RMELTDU001 | Surface | kg m-2 s-1 | xy | flushed out dust mass flux from the bottom layer bin 1 |
| RMELTDU002 | Surface | kg m-2 s-1 | xy | flushed out dust mass flux from the bottom layer bin 2 |
| RMELTDU003 | Surface | kg m-2 s-1 | xy | flushed out dust mass flux from the bottom layer bin 3 |
| RMELTDU004 | Surface | kg m-2 s-1 | xy | flushed out dust mass flux from the bottom layer bin 4 |
| RMELTDU005 | Surface | kg m-2 s-1 | xy | flushed out dust mass flux from the bottom layer bin 5 |
| RMELTBC001 | Surface | kg m-2 s-1 | xy | flushed out black carbon mass flux from the bottom layer bin 1 |
| RMELTBC002 | Surface | kg m-2 s-1 | xy | flushed out black carbon mass flux from the bottom layer bin 2 |
| RMELTOC001 | Surface | kg m-2 s-1 | xy | flushed out organic carbon mass flux from the bottom layer bin 1 |
| RMELTOC002 | Surface | kg m-2 s-1 | xy | flushed out organic carbon mass flux from the bottom layer bin 2 |
| CNLAI | Surface | 1 | xy | CN exposed leaf-area index |
| CNTLAI | Surface | 1 | xy | CN total leaf-area index |
| CNSAI | Surface | 1 | xy | CN exposed stem-area index |
| CNTOTC | Surface | kg m-2 | xy | CN total carbon |
| CNVEGC | Surface | kg m-2 | xy | CN total vegetation carbon |
| CNROOT | Surface | kg m-2 | xy | CN total root carbon |
| CNNPP | Surface | kg m-2 s-1 | xy | CN net primary production |
| CNGPP | Surface | kg m-2 s-1 | xy | CN gross primary production |
| CNSR | Surface | kg m-2 s-1 | xy | CN total soil respiration |
| CNNEE | Surface | kg m-2 s-1 | xy | CN net ecosystem exchange |
| CNXSMR | Surface | kg m-2 | xy | abstract C pool to meet excess MR demand |
| CNADD | Surface | kg m-2 s-1 | xy | CN added to maintain positive C |
| CNLOSS | Surface | kg m-2 s-1 | xy | CN carbon loss to fire |
| CNBURN | Surface | s-1 | xy | CN fractional area burn rate |
| PARABS | Surface | W m-2 | xy | absorbed PAR |
| PARINC | Surface | W m-2 | xy | incident PAR |
| SCSAT | Surface | m s-1 | xy | saturated stomatal conductance |
| SCUNS | Surface | m s-1 | xy | unstressed stomatal conductance |
| BTRANT | Surface | 1 | xy | transpiration coefficient |
| SIF | Surface | umol m-2 sm s-1 | xy | solar induced fluorescence |
| CNFSEL | Surface | days | xy | fire season length |
| UNKNOWN | TR | kg m-2 s-1 | xy | UNKNOWN |
| UNKNOWN | TR | kg m-2 s-1 | xyz | UNKNOWN |
| UNKNOWN | TR | kg m-2 s-1 | xyz | UNKNOWN |
| UNKNOWN | TR | kg m-2 s-1 | xyz | UNKNOWN |
| UNKNOWN | TR | kg m-2 s-1 | xy | UNKNOWN |
| UNKNOWN | TR | kg m-2 s-1 | xy | UNKNOWN |
| UNKNOWN | TR | kg m-2 s-1 | xyz | UNKNOWN |
| UNKNOWN | TR | kg m-2 s-1 | xy | UNKNOWN |
| UNKNOWN | TR | kg m-2 s-1 | xyz | UNKNOWN |
| UNKNOWN | TR | kg m-2 s-1 | xyz | UNKNOWN |
| TR_DELZ | TR | m | xyz | grid box thickness |
| UNKNOWN | TR | UNKNOWN | xyz | UNKNOWN |
| UNKNOWN | TR | UNKNOWN | xyz | UNKNOWN |
| TRI | Turbulence | X kg m-2 s-1 | xyz | diffusion tendencies |
| FSTAR | Turbulence | X kg m-2 s-1 | xy | surface fluxes |
| DFSTAR | Turbulence | kg m-2 s-1 | xy | change of surface fluxes for unit change of surface value |
| T | Turbulence | K | xyz | air temperature |
| U | Turbulence | m s-1 | xyz | eastward wind |
| V | Turbulence | m s-1 | xyz | northward wind |
| QV | Turbulence | kg kg-1 | xyz | specific humidity |
| KM | Turbulence | m+2 s-1 | xyz | total momentum diffusivity |
| KH | Turbulence | m+2 s-1 | xyz | total scalar diffusivity |
| RI | Turbulence | 1 | xyz | Richardson number from Louis |
| DU | Turbulence | s-1 | xyz | bulk shear from Louis |
| KHLS | Turbulence | m+2 s-1 | xyz | scalar diffusivity from Louis |
| KMLS | Turbulence | m+2 s-1 | xyz | momentum diffusivity from Louis |
| KHSFC | Turbulence | m+2 s-1 | xyz | surface driven scalar diffusivity from Lock scheme |
| KHRAD | Turbulence | m+2 s-1 | xyz | radiation driven scalar diffusivity from Lock scheme |
| LWCRT | Turbulence | K s-1 | xyz | cloudy LW radiation tendency used by Lock scheme |
| EKH | Turbulence | m+2 s-1 | xyz | entrainment heat diffusivity from Lock |
| EKM | Turbulence | m+2 s-1 | xyz | entrainment momentum diffusivity from Lock |
| ALH | Turbulence | m | xyz | Blackadar length scale for scalars |
| INTDIS | Turbulence | K s-1 Pa | xyz | p-weighted frictional heating rate from diffusion |
| TOPDIS | Turbulence | K s-1 Pa | xyz | p-weighted frictional heating rate from orographic drag |
| DPDTTRB | Turbulence | Pa s-1 | xyz | layer pressure thickness tendency from turbulence |
| SRFDIS | Turbulence | K s-1 Pa | xy | p-weighted frictional heating rate from surface drag |
| HGTLM5 | Turbulence | m | xy | height at LM5 |
| LM50M | Turbulence | 1 | xy | LM at 50 meters |
| KETRB | Turbulence | W m-2 | xy | vertically integrated kinetic energy tendency across turbulence |
| KESRF | Turbulence | W m-2 | xy | vertically integrated kinetic energy dissipation due to surface friction |
| KEINT | Turbulence | W m-2 | xy | vertically integrated kinetic energy dissipation due to diffusion |
| KETOP | Turbulence | W m-2 | xy | vertically integrated kinetic energy dissipation due to topographic friction |
| WESFC | Turbulence | m s-1 | xy | entrainment velocity from surface plume |
| WERAD | Turbulence | m s-1 | xy | entrainment velocity from radiation |
| WEBRV | Turbulence | m s-1 | xy | entrainment velocity from buoy rev |
| DBUOY | Turbulence | m s-2 | xy | Buoyancy jump across inversion |
| VSCSFC | Turbulence | m s-1 | xy | turbulent velocity scale for sfc |
| VSCRAD | Turbulence | m s-1 | xy | turbulent velocity scale for cooling |
| VSCBRV | Turbulence | m s-1 | xy | turbulent velocity scale for buoy rev |
| KERAD | Turbulence | m+2 s-1 | xy | turbulent entrainment diff from cooling |
| CLDRF | Turbulence | W m-2 | xy | cloud top radiative forcing |
| PPBL | Turbulence | Pa | xy | pbltop pressure |
| ZSML | Turbulence | m | xy | pbltop height for sfc plume LOCK |
| ZRADML | Turbulence | m | xy | depth for radbrv plume LOCK |
| ZRADBS | Turbulence | m | xy | hght of base for radbrv plume LOCK |
| ZCLD | Turbulence | m | xy | pbltop cloud depth LOCK |
| ZCLDTOP | Turbulence | m | xy | pbltop cloud top height LOCK |
| CHIS | Turbulence | 1 | xy | optimal mixture fraction for BRV |
| SMIXT | Turbulence | J kg-1 | xy | s of optimal mixture for BRV |
| DELSINV | Turbulence | K | xy | Scaled Del s at Cloud top |
| DSIEMS | Turbulence | 1 | xy | Siems buoy rev parameter |
| RADRCODE | Turbulence | 1 | xy | Return codes for Lock top driven plume |
| AKSODT | Turbulence | 1 | xyz | matrix diagonal ak for scalars over dt |
| CKSODT | Turbulence | 1 | xyz | matrix diagonal ck for scalars over dt |
| AKQODT | Turbulence | 1 | xyz | matrix diagonal ak for moisture over dt |
| CKQODT | Turbulence | 1 | xyz | matrix diagonal ck for moisture over dt |
| AKVODT | Turbulence | 1 | xyz | matrix diagonal ak for winds over dt |
| CKVODT | Turbulence | 1 | xyz | matrix diagonal ck for winds over dt |
| TCZPBL | Turbulence | m | xy | transcom planetary boundary layer height |
| ZPBL2 | Turbulence | m | xy | planetary boundary layer height threshold 2 |
| ZPBL10p | Turbulence | m | xy | planetary boundary layer height threshold 10p |
| ZPBLHTKE | Turbulence | m | xy | planetary boundary layer height horiz tke |
| TKE | Turbulence | m+2 s-2 | xyz | turbulent kinetic energy |
| ZPBLRI | Turbulence | m | xy | planetary boundary layer height rich 0 |
| ZPBLRI2 | Turbulence | m | xy | planetary boundary layer height rich 02 |
| ZPBLTHV | Turbulence | m | xy | planetary boundary layer height thetav |
| KPBL | Turbulence | 1 | xy | pbltop level |
| KPBL_SC | Turbulence | 1 | xy | pbltop level for shallow |
| SAFDIFFUSE | Turbulence | K | xyz | dry static energy after diffuse |
| SAFUPDATE | Turbulence | K | xyz | dry static energy after update |
| LAI | Vegdyn | 1 | tile | leaf area index |
| GRN | Vegdyn | 1 | tile | greeness fraction |
| ROOTL | Vegdyn | m+2 | tile | root length density |
| NDVI | Vegdyn | 1 | tile | normalized difference vegetation index |
| AIRDENS | ctmEnv | kg m-3 | xyz | air density |
| MASS | ctmEnv | kg | xyz | total mass |
| CXr8 | ctmEnv |  | xyz | eastward accumulated courant number |
| CYr8 | ctmEnv |  | xyz | northward accumulated courant number |
| MFXr8 | ctmEnv | Pa m+2 s-1 | xyz | pressure weighted accumulated eastward mass flux |
| MFYr8 | ctmEnv | Pa m+2 s-1 | xyz | pressure weighted accumulated northward mass flux |
| CX | ctmEnv |  | xyz | eastward accumulated courant number |
| CY | ctmEnv |  | xyz | northward accumulated courant number |
| MFX | ctmEnv | Pa m+2 s-1 | xyz | pressure weighted accumulated eastward mass flux |
| MFY | ctmEnv | Pa m+2 s-1 | xyz | pressure weighted accumulated northward mass flux |
| PLE1r8 | ctmEnv | Pa | xyz | pressure at layer edges after advection |
| PLE0r8 | ctmEnv | Pa | xyz | pressure at layer edges before advection |
| PLE | ctmEnv | Pa | xyz | pressure at layer edges |
| AERO | gigc_providerservices_mod | kg kg-1 | xyz | aerosol mass mixing ratios |
| AERO_DP | gigc_providerservices_mod | kg m-2 s-1 | xy | aerosol deposition |
| DUDP_DST1 | gigc_providerservices_mod | kg m-2 s-1 | xy | dust1 dry depostion |
| DUDP_DST2 | gigc_providerservices_mod | kg m-2 s-1 | xy | dust2 dry depostion |
| DUDP_DST3 | gigc_providerservices_mod | kg m-2 s-1 | xy | dust3 dry depostion |
| DUDP_DST4 | gigc_providerservices_mod | kg m-2 s-1 | xy | dust4 dry depostion |
| DUWT_DST1 | gigc_providerservices_mod | kg m-2 s-1 | xy | dust1 wet depostion |
| DUWT_DST2 | gigc_providerservices_mod | kg m-2 s-1 | xy | dust2 wet depostion |
| DUWT_DST3 | gigc_providerservices_mod | kg m-2 s-1 | xy | dust3 wet depostion |
| DUWT_DST4 | gigc_providerservices_mod | kg m-2 s-1 | xy | dust4 wet depostion |
| BCDP_BCPI | gigc_providerservices_mod | kg m-2 s-1 | xy | BCPI dry depostion |
| BCDP_BCPO | gigc_providerservices_mod | kg m-2 s-1 | xy | BCPO dry depostion |
| BCWT_BCPI | gigc_providerservices_mod | kg m-2 s-1 | xy | BCPI wet depostion |
| BCWT_BCPO | gigc_providerservices_mod | kg m-2 s-1 | xy | BCPO wet depostion |
| OCDP_OCPI | gigc_providerservices_mod | kg m-2 s-1 | xy | OCPI dry depostion |
| OCDP_OCPO | gigc_providerservices_mod | kg m-2 s-1 | xy | OCPO dry depostion |
| OCWT_OCPI | gigc_providerservices_mod | kg m-2 s-1 | xy | OCPI wet depostion |
| OCWT_OCPO | gigc_providerservices_mod | kg m-2 s-1 | xy | OCPO wet depostion |
| AERO_OCphobic | gigc_providerservices_mod | kg kg-1 | xyz | AERO OCphobic |
| AERO_OCphilic | gigc_providerservices_mod | kg kg-1 | xyz | AERO OCphilic |
| AERO_BCphobic | gigc_providerservices_mod | kg kg-1 | xyz | AERO BCphobic |
| AERO_BCphilic | gigc_providerservices_mod | kg kg-1 | xyz | AERO BCphilic |
| AERO_SO4 | gigc_providerservices_mod | kg kg-1 | xyz | AERO SO4 |
| AERO_du001 | gigc_providerservices_mod | kg kg-1 | xyz | AERO du001 |
| AERO_du002 | gigc_providerservices_mod | kg kg-1 | xyz | AERO du002 |
| AERO_du003 | gigc_providerservices_mod | kg kg-1 | xyz | AERO du003 |
| AERO_du004 | gigc_providerservices_mod | kg kg-1 | xyz | AERO du004 |
| AERO_du005 | gigc_providerservices_mod | kg kg-1 | xyz | AERO du005 |
| AERO_ss001 | gigc_providerservices_mod | kg kg-1 | xyz | AERO ss001 |
| AERO_ss002 | gigc_providerservices_mod | kg kg-1 | xyz | AERO ss002 |
| AERO_ss003 | gigc_providerservices_mod | kg kg-1 | xyz | AERO ss003 |
| AERO_ss004 | gigc_providerservices_mod | kg kg-1 | xyz | AERO ss004 |
| AERO_ss005 | gigc_providerservices_mod | kg kg-1 | xyz | AERO ss005 |
| N2O | gigc_providerservices_mod | mol mol-1 | xyz | nitrous oxide volume mixing ratio |
| CFC11 | gigc_providerservices_mod | mol mol-1 | xyz | CFC11 (CCl3F) volume mixing ratio |
| CFC12 | gigc_providerservices_mod | mol mol-1 | xyz | CFC12 (CCl2F2) volume mixing ratio |
| HCFC22 | gigc_providerservices_mod | mol mol-1 | xyz | HCFC22 (CHClF2) volume mixing ratio |
| CH4 | gigc_providerservices_mod | mol mol-1 | xyz | methane volume mixing ratio |
| DUDT | mkiau | m s-1 | xyz | eastward wind analysis increment |
| DVDT | mkiau | m s-1 | xyz | northward wind analysis increment |
| DTDT | mkiau | K | xyz | temperature analysis increment |
| DPEDT | mkiau | Pa | xyz | edge pressure analysis increment |
| DQVDT | mkiau | kg kg-1 | xyz | specific humidity analysis increment |
| DO3DT | mkiau | ppmv | xyz | ozone analysis increment |
| DTSDT | mkiau | K | xy | skin temparature increment |
| DUWINDFIX | mkiau | m s-1 | xyz | eastward windfix increment |
| DVWINDFIX | mkiau | m s-1 | xyz | northward windfix increment |
| PSBKG | mkiau | Pa | xy | surface air pressure of background |
| DELPBKG | mkiau | Pa | xyz | air pressure thickness of background |
| TVBKG | mkiau | K | xyz | virtual air temperature of background |
| UBKG | mkiau | m s-1 | xyz | eastward wind of background |
| VBKG | mkiau | m s-1 | xyz | northward wind of background |
| QVBKG | mkiau | kgkg | xyz | water vapor specific humdity of background |
| O3PPMVBKG | mkiau | ppmv | xyz | ozone volume mixing ratio of background |
| TSBKG | mkiau | K | xy | skin temperature of background |
| VINTDIV_ANA | mkiau | Pa s-1 | xy | vertically integrated mass divergence increment from analysis |
| VINTDIV_BKG | mkiau | Pa s-1 | xy | vertically integrated mass divergence increment from background |
| VINTDIV_COR | mkiau | Pa s-1 | xy | vertically integrated mass divergence increment from analysis corrected |

List of GEOS-5 \[EX\] State variables

\_\_FORCETOC\_\_

### Internal States (804)

| Name | Component | Units | Dim | Long name |
|----|----|----|----|----|
| UNKNOWN | AChem | mol mol-1 | xyz | Dimethyl sulfide (DMS) |
| UNKNOWN | AChem | mol mol-1 | xyz | Methanesulfonic acid (MSA) |
| UNKNOWN | AChem | mol mol-1 | xyz | Sulfur dioxide (SO2) |
| UNKNOWN | AChem | mol mol-1 | xyz | Sulfuric acid (H2SO4 gas) |
| UNKNOWN | AChem | mol mol-1 | xyz | Ammonia (NH3) |
| UNKNOWN | AChem | mol mol-1 | xyz | Secondary Organic Aerosols (SOA gas) |
| UNKNOWN | AChem | mol mol-1 | xyz | Carbonyl Sulfide (OCS gas) |
| UNKNOWN | AChem | mol mol-1 | xyz | Volatile Organic Compound (VOC) --anthropogenic sources |
| UNKNOWN | AChem | mol mol-1 | xyz | Volatile Organic Compound (VOC) -- biomass burning sources |
| AK | ARIESg3 | Pa | z | hybrid sigma pressure a |
| BK | ARIESg3 | 1 | z | hybrid sigma pressure b |
| U | ARIESg3 | m s-1 | xyz | eastward wind |
| V | ARIESg3 | m s-1 | xyz | northward wind |
| PT | ARIESg3 | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | ARIESg3 | Pa | xyz | air pressure |
| PKZ | ARIESg3 | Pa\$^\kappa\$ | xyz | pressure to kappa |
| DUDT | Agcm | m s-2 | xyz | eastward wind bias tendency |
| DVDT | Agcm | m s-2 | xyz | northward wind bias tendency |
| DTDT | Agcm | K s-1 | xyz | temperature bias tendency |
| DPEDT | Agcm | Pa s-1 | xyz | edge pressure bias tendency |
| DQVDT | Agcm | kg kg-1 s-1 | xyz | specific humidity bias tendency |
| DO3DT | Agcm | mol mol-1 s-1 | xyz | ozone bias tendency |
| DTSDT | Agcm | K s-1 | xy | skin temperature tendency |
| UNKNOWN | CARMAchem | kgkg | xyz | UNKNOWN |
| UNKNOWN | CARMAchem | kgkg | xyz | UNKNOWN |
| UNKNOWN | CARMAchem | K | xyz | UNKNOWN |
| UNKNOWN | CARMAchem | kgkg | xyz | UNKNOWN |
| UNKNOWN | CARMAchem | 1 | xyz | UNKNOWN |
| UNKNOWN | CARMAchem | 1 | xyz | UNKNOWN |
| HSKINI | CICE4ColumnPhys | kg m-2 | tile | ice skin layer mass |
| TSKINI | CICE4ColumnPhys | K | tile | ice skin temperature |
| SSKINI | CICE4ColumnPhys | psu | tile | ice skin salinity |
| QS | CICE4ColumnPhys | kg kg-1 | tile2 | surface specific humidity |
| CH | CICE4ColumnPhys | kg m-2 s-1 | tile2 | surface heat exchange coefficient |
| CM | CICE4ColumnPhys | kg m-2 s-1 | tile2 | surface momentum exchange coefficient |
| CQ | CICE4ColumnPhys | kg m-2 s-1 | tile2 | surface moisture exchange coefficient |
| Z0 | CICE4ColumnPhys | m | tile2 | aerodynamic roughness |
| WW | CICE4ColumnPhys | m+2 s-2 | tile2 | vertical velocity scale squared |
| FR | CICE4ColumnPhys | 1 | tile | subtile fractions of grid cell |
| VOLICE | CICE4ColumnPhys | m | tile | ice category volume per unit area of grid cell |
| VOLSNO | CICE4ColumnPhys | m | tile | snow category volume per unit area of grid cell |
| VOLPOND | CICE4ColumnPhys | m | tile | pond category volume per unit area of grid cell |
| APONDN | CICE4ColumnPhys | 1 | tile | pond concentration |
| HPONDN | CICE4ColumnPhys | m | tile | pond depth |
| ERGICE | CICE4ColumnPhys | J m-2 | tile | ice category layer internal energy |
| ERGSNO | CICE4ColumnPhys | J m-2 | tile | snow category layer internal energy |
| TAUAGE | CICE4ColumnPhys | s | tile | volume weighted mean ice age |
| SLMASK | CICE4ColumnPhys | 1 | tile | salt water lake mask |
| UVEL | CICEDyna | m s-1 | xy | x component of velocity |
| VVEL | CICEDyna | m s-1 | xy | y component of velocity |
| DIVU | CICEDyna | s-1 | xy | strain rate I component velocity divergence |
| SHEAR | CICEDyna | s-1 | xy | strain rate II component |
| STRENGTH | CICEDyna | N m-1 | xy | ice strength |
| ICEUMASK | CICEDyna | 1 | xy | ice extent mask at U cell |
| STRESSCOMP | CICEDyna | s-1 | xyz | ice stress tensor component |
| BF1 | Catch | kg m-4 | tile | topo baseflow param 1 |
| BF2 | Catch | m | tile | topo baseflow param 2 |
| BF3 | Catch | log(m) | tile | topo baseflow param 3 |
| VGWMAX | Catch | kg m-2 | tile | max rootzone water content |
| CDCR1 | Catch | kg m-2 | tile | moisture threshold |
| CDCR2 | Catch | kg m-2 | tile | max water content |
| PSIS | Catch | m | tile | saturated matric potential |
| BEE | Catch | 1 | tile | clapp hornberger b |
| POROS | Catch | 1 | tile | soil porosity |
| WPWET | Catch | 1 | tile | wetness at wilting point |
| COND | Catch | m s-1 | tile | sfc sat hydraulic conduct |
| GNU | Catch | m-1 | tile | vertical transmissivity |
| ARS1 | Catch | m+2 kg-1 | tile | wetness param 1 |
| ARS2 | Catch | m+2 kg-1 | tile | wetness param 2 |
| ARS3 | Catch | m+4 kg-2 | tile | wetness param 3 |
| ARA1 | Catch | m+2 kg-1 | tile | shape param 1 |
| ARA2 | Catch | 1 | tile | shape param 2 |
| ARA3 | Catch | m+2 kg-1 | tile | shape param 3 |
| ARA4 | Catch | 1 | tile | shape param 4 |
| ARW1 | Catch | m+2 kg-1 | tile | min theta param 1 |
| ARW2 | Catch | m+2 kg-1 | tile | min theta param 2 |
| ARW3 | Catch | m+4 kg-2 | tile | min theta param 3 |
| ARW4 | Catch | 1 | tile | min theta param 4 |
| TSA1 | Catch | 1 | tile | water transfer param 1 |
| TSA2 | Catch | 1 | tile | water transfer param 2 |
| TSB1 | Catch | 1 | tile | water transfer param 3 |
| TSB2 | Catch | 1 | tile | water transfer param 4 |
| ATAU | Catch | 1 | tile | water transfer param 5 |
| BTAU | Catch | 1 | tile | water transfer param 6 |
| OLD_ITY | Catch | 1 | tile | Placeholder. Used to be vegetation type. |
| TC | Catch | K | tile2 | canopy temperature |
| QC | Catch | kg kg-1 | tile2 | canopy specific humidity |
| CAPAC | Catch | kg m-2 | tile | interception reservoir capac |
| CATDEF | Catch | kg m-2 | tile | catchment deficit |
| RZEXC | Catch | kg m-2 | tile | root zone excess |
| SRFEXC | Catch | kg m-2 | tile | surface excess |
| GHTCNT1 | Catch | J m-2 | tile | soil heat content layer 1 |
| GHTCNT2 | Catch | J_m-2 | tile | soil heat content layer 2 |
| GHTCNT3 | Catch | J m-2 | tile | soil heat content layer 3 |
| GHTCNT4 | Catch | J m-2 | tile | soil heat content layer 4 |
| GHTCNT5 | Catch | J m-2 | tile | soil heat content layer 5 |
| GHTCNT6 | Catch | J m-2 | tile | soil heat content layer 6 |
| TSURF | Catch | K | tile | mean catchment temp incl snw |
| WESNN1 | Catch | kg m-2 | tile | snow mass layer 1 |
| WESNN2 | Catch | kg m-2 | tile | snow mass layer 2 |
| WESNN3 | Catch | kg m-2 | tile | snow mass layer 3 |
| HTSNNN1 | Catch | J m-2 | tile | heat content snow layer 1 |
| HTSNNN2 | Catch | J m-2 | tile | heat content snow layer 2 |
| HTSNNN3 | Catch | J m-2 | tile | heat content snow layer 3 |
| SNDZN1 | Catch | m | tile | snow depth layer 1 |
| SNDZN2 | Catch | m | tile | snow depth layer 2 |
| SNDZN3 | Catch | m | tile | snow depth layer 3 |
| CH | Catch | kg m-2 s-1 | tile2 | surface heat exchange coefficient |
| CM | Catch | kg m-2 s-1 | tile2 | surface momentum exchange coefficient |
| CQ | Catch | kg m-2 s-1 | tile2 | surface moisture exchange coffiecient |
| FR | Catch | 1 | tile2 | subtile fractions |
| WW | Catch | m+2 s-2 | tile2 | vertical velocity scale squared |
| DCH | Catch | 1 | tile2 | ch difference optional in louissurface |
| DCQ | Catch | 1 | tile2 | cq difference optional in louissurface |
| RDU001 | Catch | kg m-2 | tile | dust mass in snow bin 1 |
| RDU002 | Catch | kg m-2 | tile | dust mass in snow bin 2 |
| RDU003 | Catch | kg m-2 | tile | dust mass in snow bin 3 |
| RDU004 | Catch | kg m-2 | tile | dust mass in snow bin 4 |
| RDU005 | Catch | kg m-2 | tile | dust mass in snow bin 5 |
| RBC001 | Catch | kg m-2 | tile | hydrophobic black carbon mass in snow bin 1 |
| RBC002 | Catch | kg m-2 | tile | hydrophilic black carbon mass in snow bin 2 |
| ROC001 | Catch | kg m-2 | tile | hydrophobic organic carbon mass in snow bin 1 |
| ROC002 | Catch | kg m-2 | tile | hydrophilic organic carbon mass in snow bin 2 |
| ASNOW | Catch | 1 | tile | fractional area of land snowcover |
| EMIS | Catch | 1 | tile | surface emissivity |
| BF1 | CatchCN | kg m-4 | tile | topo baseflow param 1 |
| BF2 | CatchCN | m | tile | topo baseflow param 2 |
| BF3 | CatchCN | log(m) | tile | topo baseflow param 3 |
| VGWMAX | CatchCN | kg m-2 | tile | max rootzone water content |
| CDCR1 | CatchCN | kg m-2 | tile | moisture threshold |
| CDCR2 | CatchCN | kg m-2 | tile | max water content |
| PSIS | CatchCN | m | tile | saturated matric potential |
| BEE | CatchCN | 1 | tile | clapp hornberger b |
| POROS | CatchCN | 1 | tile | soil porosity |
| WPWET | CatchCN | 1 | tile | wetness at wilting point |
| COND | CatchCN | m s-1 | tile | sfc sat hydraulic conduct |
| GNU | CatchCN | m-1 | tile | vertical transmissivity |
| ARS1 | CatchCN | m+2 kg-1 | tile | wetness param 1 |
| ARS2 | CatchCN | m+2 kg-1 | tile | wetness param 2 |
| ARS3 | CatchCN | m+4 kg-2 | tile | wetness param 3 |
| ARA1 | CatchCN | m+2 kg-1 | tile | shape param 1 |
| ARA2 | CatchCN | 1 | tile | shape param 2 |
| ARA3 | CatchCN | m+2 kg-1 | tile | shape param 3 |
| ARA4 | CatchCN | 1 | tile | shape param 4 |
| ARW1 | CatchCN | m+2 kg-1 | tile | min theta param 1 |
| ARW2 | CatchCN | m+2 kg-1 | tile | min theta param 2 |
| ARW3 | CatchCN | m+4 kg-2 | tile | min theta param 3 |
| ARW4 | CatchCN | 1 | tile | min theta param 4 |
| TSA1 | CatchCN | 1 | tile | water transfer param 1 |
| TSA2 | CatchCN | 1 | tile | water transfer param 2 |
| TSB1 | CatchCN | 1 | tile | water transfer param 3 |
| TSB2 | CatchCN | 1 | tile | water transfer param 4 |
| ATAU | CatchCN | 1 | tile | water transfer param 5 |
| BTAU | CatchCN | 1 | tile | water transfer param 6 |
| ITY | CatchCN | 1 | tile | vegetation type |
| FVG | CatchCN | 1 | tile | vegetation fraction |
| TC | CatchCN | K | tile2 | canopy temperature |
| QC | CatchCN | kg kg-1 | tile2 | canopy specific humidity |
| TG | CatchCN | 1 | tile2 | ground temperature |
| CAPAC | CatchCN | kg m-2 | tile | interception reservoir capac |
| CATDEF | CatchCN | kg m-2 | tile | catchment deficit |
| RZEXC | CatchCN | kg m-2 | tile | root zone excess |
| SRFEXC | CatchCN | kg m-2 | tile | surface excess |
| GHTCNT1 | CatchCN | J m-2 | tile | soil heat content layer 1 |
| GHTCNT2 | CatchCN | J_m-2 | tile | soil heat content layer 2 |
| GHTCNT3 | CatchCN | J m-2 | tile | soil heat content layer 3 |
| GHTCNT4 | CatchCN | J m-2 | tile | soil heat content layer 4 |
| GHTCNT5 | CatchCN | J m-2 | tile | soil heat content layer 5 |
| GHTCNT6 | CatchCN | J m-2 | tile | soil heat content layer 6 |
| TSURF | CatchCN | K | tile | mean catchment temp incl snw |
| WESNN1 | CatchCN | kg m-2 | tile | snow mass layer 1 |
| WESNN2 | CatchCN | kg m-2 | tile | snow mass layer 2 |
| WESNN3 | CatchCN | kg m-2 | tile | snow mass layer 3 |
| HTSNNN1 | CatchCN | J m-2 | tile | heat content snow layer 1 |
| HTSNNN2 | CatchCN | J m-2 | tile | heat content snow layer 2 |
| HTSNNN3 | CatchCN | J m-2 | tile | heat content snow layer 3 |
| SNDZN1 | CatchCN | m | tile | snow depth layer 1 |
| SNDZN2 | CatchCN | m | tile | snow depth layer 2 |
| SNDZN3 | CatchCN | m | tile | snow depth layer 3 |
| CH | CatchCN | kg m-2 s-1 | tile2 | surface heat exchange coefficient |
| CM | CatchCN | kg m-2 s-1 | tile2 | surface momentum exchange coefficient |
| CQ | CatchCN | kg m-2 s-1 | tile2 | surface moisture exchange coffiecient |
| FR | CatchCN | 1 | tile2 | subtile fractions |
| WW | CatchCN | m+2 s-2 | tile2 | vertical velocity scale squared |
| DCH | CatchCN | 1 | tile2 | ch difference optional in louissurface |
| DCQ | CatchCN | 1 | tile2 | cq difference optional in louissurface |
| TILE_ID | CatchCN | 1 | tile | catchment tile id |
| NDEP | CatchCN | g m-2 s-1 | tile | CLM nitrogen deposition |
| CLI_T2M | CatchCN | K | tile | cli 2m T (MERRA2) |
| BGALBVR | CatchCN | 1 | tile | MODIS soil albedo vis dir |
| BGALBVF | CatchCN | 1 | tile | MODIS soil albedo vis dif |
| BGALBNR | CatchCN | 1 | tile | MODIS soil albedo nir dir |
| BGALBNF | CatchCN | 1 | tile | MODIS soil albedo nir dif |
| CNCOL | CatchCN | 1 | tile | column rst vars |
| CNPFT | CatchCN | 1 | tile | PFT rst vars |
| TGWM | CatchCN | K | tile | CN sum for ground temp |
| RZMM | CatchCN | 1 | tile | CN sum for soil moisture |
| SFMCM | CatchCN | 1 | tile | CN sum for sfc soil moist |
| BFLOWM | CatchCN | kg m-2 s-1 | tile | CN sum for baseflow |
| TOTWATM | CatchCN | kg m-2 | tile | CN sum for total water |
| TAIRM | CatchCN | K | tile | CN sum for air temperature |
| TPM | CatchCN | K | tile | CN sum for soil temp |
| CNSUM | CatchCN | 1 | tile | CN summing counter |
| PSNSUNM | CatchCN | umol m-2 s-1 | tile | CN sum for sunlit photosyn |
| PSNSHAM | CatchCN | umol m-2 s-1 | tile | CN sum for shaded photosyn |
| SNDZM | CatchCN | m | tile | CN sum for snow depth |
| ASNOWM | CatchCN | 1 | tile | CN sum for area snow cover |
| RDU001 | CatchCN | kg m-2 | tile | dust mass in snow bin 1 |
| RDU002 | CatchCN | kg m-2 | tile | dust mass in snow bin 2 |
| RDU003 | CatchCN | kg m-2 | tile | dust mass in snow bin 3 |
| RDU004 | CatchCN | kg m-2 | tile | dust mass in snow bin 4 |
| RDU005 | CatchCN | kg m-2 | tile | dust mass in snow bin 5 |
| RBC001 | CatchCN | kg m-2 | tile | hydrophobic black carbon mass in snow bin 1 |
| RBC002 | CatchCN | kg m-2 | tile | hydrophilic black carbon mass in snow bin 2 |
| ROC001 | CatchCN | kg m-2 | tile | hydrophobic organic carbon mass in snow bin 1 |
| ROC002 | CatchCN | kg m-2 | tile | hydrophilic organic carbon mass in snow bin 2 |
| ASNOW | CatchCN | 1 | tile | fractional area of land snowcover |
| EMIS | CatchCN | 1 | tile | surface emissivity |
| CHEM_TRACERS | Chem | X |  | chemistry friendly tracers |
| U_DGRID | DFI | m s-1 | xyz | eastward wind |
| V_DGRID | DFI | m s-1 | xyz | northward wind |
| PT | DFI | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | DFI | Pa | xyz | air pressure |
| Q | DFI | kg kg^\${-1}\$ | xyz | specific humidity |
| OX | DFI | ppmv | xyz | molecular oxigen |
| UNKNOWN | DNA |  | xyz | UNKNOWN |
| UNKNOWN | DNA |  | xyz | UNKNOWN |
| UNKNOWN | DNA |  | xyz | UNKNOWN |
| HSKINI | DataAtm | kg m-2 | tile | ice skin layer mass |
| TSKINI | DataAtm | K | tile | ice skin temperature |
| TSKINI | DataAtm | K | tile | ice skin temperature |
| SSKINI | DataAtm | psu | tile | ice skin salinity |
| HSKINW | DataAtm | kg m-2 | tile | water skin layer mass |
| SSKINW | DataAtm | psu | tile | water skin salinity |
| TSKINW | DataAtm | K | tile | water skin temperature |
| FR | DataAtm | 1 | tile | subtile fractions of grid cell |
| VOLICE | DataAtm | m | tile | ice category volume per unit area of grid cell |
| VOLSNO | DataAtm | m | tile | snow category volume per unit area of grid cell |
| VOLPOND | DataAtm | m | tile | pond category volume per unit area of grid cell |
| APONDN | DataAtm | 1 | tile | pond concentration |
| HPONDN | DataAtm | m | tile | pond depth |
| ERGICE | DataAtm | J m-2 | tile | ice category layer internal energy |
| ERGSNO | DataAtm | J m-2 | tile | snow category layer internal energy |
| TAUAGE | DataAtm | s | tile | volume weighted mean ice age |
| QS | DataAtm | 1 | tile | surface specific humidity |
| CH | DataAtm | kg m-2 s-1 | tile | surface heat exchange coefficient |
| CM | DataAtm | kg m-2 s-1 | tile | surface momentum exchange coefficient |
| CQ | DataAtm | kg m-2 s-1 | tile | surface moisture exchange coefficient |
| Z0 | DataAtm | m | tile | aerodynamic roughness |
| WW | DataAtm | m+2 s-2 | tile | vertical velocity scale squared |
| TWMTS | DataAtm | K | tile | departure of skin temperature from mean interface temperature |
| SLMASK | DataAtm | 1 | tile | salt water lake mask |
| PREF | DatmoDyn | Pa | z | reference air pressure |
| PLE | DatmoDyn | Pascals | xyz | Pressure at the edges |
| T | DatmoDyn | K | xyz | air temperature |
| U | DatmoDyn | ms | xyz | Zonal wind |
| V | DatmoDyn | ms | xyz | meridional wind |
| OM | DatmoDyn | Pas | xyz | pressure velocity |
| AK | DynVec | Pa | z | hybrid sigma pressure a |
| BK | DynVec | 1 | z | hybrid sigma pressure b |
| U | DynVec | m s-1 | xyz | eastward wind |
| V | DynVec | m s-1 | xyz | northward wind |
| PT | DynVec | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | DynVec | Pa | xyz | air pressure |
| PKZ | DynVec | Pa\$^\kappa\$ | xyz | pressure to kappa |
| DZ | DynVec | m | xyz | height thickness |
| W | DynVec | m s-1 | xyz | vertical velocity |
| AK | FVdycore | Pa | z | hybrid sigma pressure a |
| BK | FVdycore | 1 | z | hybrid sigma pressure b |
| U | FVdycore | m s-1 | xyz | eastward wind |
| V | FVdycore | m s-1 | xyz | northward wind |
| PT | FVdycore | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | FVdycore | Pa | xyz | air pressure |
| PKZ | FVdycore | Pa\$^\kappa\$ | xyz | pressure to kappa |
| AK | FVdycoreCubed\_ | Pa | z | hybrid sigma pressure a |
| BK | FVdycoreCubed\_ | 1 | z | hybrid sigma pressure b |
| U | FVdycoreCubed\_ | m s-1 | xyz | eastward wind |
| V | FVdycoreCubed\_ | m s-1 | xyz | northward wind |
| PT | FVdycoreCubed\_ | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | FVdycoreCubed\_ | Pa | xyz | air pressure |
| PKZ | FVdycoreCubed\_ | Pa\$^\kappa\$ | xyz | pressure to kappa |
| DZ | FVdycoreCubed\_ | m | xyz | height thickness |
| W | FVdycoreCubed\_ | m s-1 | xyz | vertical velocity |
| UNKNOWN | GCHP_Utils | kg kg-1 | xyz | UNKNOWN |
| GCCTROPP | GEOSCHEMCHEM | Pa | xy | tropopause pressure used in GEOS-Chem |
| STATE_PSC | GEOSCHEMCHEM | 1 | xyz | polar stratospheric clouds |
| DryDepNitrogen | GEOSCHEMCHEM | cm-2s-1 | xy | dry deposited nitrogen |
| WetDepNitrogen | GEOSCHEMCHEM | cm-2s-1 | xy | wet deposited nitrogen |
| PFACTOR | GEOSCHEMCHEM | 1 | xy | soilnox pfactor restart |
| DRYPERIOD | GEOSCHEMCHEM | 1 | xy | soilnox dryperiod restart |
| GWET_PREV | GEOSCHEMCHEM | 1 | xy | soilnox gwet prev restart |
| DEP_RESERVOIR | GEOSCHEMCHEM | kg m-3 | xy | soilnox dep reservoir restart |
| T_DAVG | GEOSCHEMCHEM | K | xy | megan t davg restart |
| T_PREVDAY | GEOSCHEMCHEM | K | xy | megan t prevday restart |
| LAI_PREVDAY | GEOSCHEMCHEM | 1 | xy | megan lai prevday restart |
| PARDR_DAVG | GEOSCHEMCHEM | Wm2 | xy | megan pardr davg restart |
| PARDF_DAVG | GEOSCHEMCHEM | Wm2 | xy | megan pardf davg restart |
| H2O2AfterChem | GEOSCHEMCHEM | vv-1 | xyz | soluble fraction H2O2 |
| SO2AfterChem | GEOSCHEMCHEM | vv-1 | xyz | soluble fraction SO2 |
| KPPHvalue | GEOSCHEMCHEM | 1 | xyz | HSAVE for KPP |
| SESQ_CARBDENS | GEOSCHEMCHEM | kgCm-3 | xyz | sesquiterpene conc restart |
| Iso_Hplus | GEOSCHEMCHEM | molL-1 | xyz | Isorropia H+ concentration |
| Iso_sulfate | GEOSCHEMCHEM | molL-1 | xyz | Isorropia sulfate concentration |
| Iso_nitrate | GEOSCHEMCHEM | molL-1 | xyz | Isorropia Na+ concentration |
| Iso_bisulfate | GEOSCHEMCHEM | molL-1 | xyz | Isorropia bisulfate concentration |
| UNKNOWN | GEOSCHEMchem | kg kg-1 | xyz | UNKNOWN |
| UNKNOWN | GEOSCHEMchem | kg kg-1 | xyz | UNKNOWN |
| TRC_Bry | GEOSCHEMchem | kg kg-1 | xyz | Bromine group for use in transport |
| TRC_Cly | GEOSCHEMchem | kg kg-1 | xyz | Chlorine group for use in transport |
| AOADAYS | GMICHEM | days | xyz | Age-of-air |
| CH2O | GMICHEM | mol mol-1 | xyz | Formaldehyde |
| CH4 | GMICHEM | mol mol-1 | xyz | Methane |
| CO | GMICHEM | mol mol-1 | xyz | Carbon monoxyde |
| H2 | GMICHEM | mol mol-1 | xyz | Molecular hydrogen |
| HCOOH | GMICHEM | mol mol-1 | xyz | Formic acid (CH3O2) |
| HNO2 | GMICHEM | mol mol-1 | xyz | Nitrous acid |
| HNO3 | GMICHEM | mol mol-1 | xyz | Nitric acid |
| HNO4 | GMICHEM | mol mol-1 | xyz | Pernitric acid |
| HO2 | GMICHEM | mol mol-1 | xyz | Perhydroxyl radical |
| H2O2 | GMICHEM | mol mol-1 | xyz | Hydrogen peroxide |
| MOH | GMICHEM | mol mol-1 | xyz | Methanol |
| MP | GMICHEM | mol mol-1 | xyz | Methyl hydroperoxide |
| N2O | GMICHEM | mol mol-1 | xyz | Nitrous oxide |
| NO | GMICHEM | mol mol-1 | xyz | Nitric oxide |
| NO2 | GMICHEM | mol mol-1 | xyz | Nitrogen dioxide |
| NO3 | GMICHEM | mol mol-1 | xyz | Nitrogen trixide |
| N2O5 | GMICHEM | mol mol-1 | xyz | Dinitrogen pentoxide |
| OX | GMICHEM | mol mol-1 | xyz | Ozone |
| OH | GMICHEM | mol mol-1 | xyz | Hydroxyl radical |
| Br | GMICHEM | mol mol-1 | xyz | Ground state atomic bromine (2P32) |
| BrCl | GMICHEM | mol mol-1 | xyz | Bromine chloride |
| BrO | GMICHEM | mol mol-1 | xyz | Bromine monoxide radical |
| BrONO2 | GMICHEM | mol mol-1 | xyz | Bromine nitrate |
| HBr | GMICHEM | mol mol-1 | xyz | Hydrogen bromide |
| HOBr | GMICHEM | mol mol-1 | xyz | Hypobromous acid |
| Cl | GMICHEM | mol mol-1 | xyz | Ground state atomic chlorine (2P32) |
| Cl2 | GMICHEM | mol mol-1 | xyz | Molecular chlorine |
| ClO | GMICHEM | mol mol-1 | xyz | Chlorine monoxide radical |
| Cl2O2 | GMICHEM | mol mol-1 | xyz | Chlorine peroxide |
| ClONO2 | GMICHEM | mol mol-1 | xyz | Chlorine nitrate |
| HCl | GMICHEM | mol mol-1 | xyz | Hydrochloric acid |
| HOCl | GMICHEM | mol mol-1 | xyz | Hypochlorous acid |
| OClO | GMICHEM | mol mol-1 | xyz | Symmetrical chlorine dioxide |
| CH3Br | GMICHEM | mol mol-1 | xyz | Methyl bromide |
| CH3Cl | GMICHEM | mol mol-1 | xyz | Methyl chloride |
| CH3CCl3 | GMICHEM | mol mol-1 | xyz | Methyl chloroform |
| CCl4 | GMICHEM | mol mol-1 | xyz | Carbon tetrachloride |
| CFC11 | GMICHEM | mol mol-1 | xyz | CFC11 (CFCl3) |
| CFC12 | GMICHEM | mol mol-1 | xyz | CFC12 (CF2Cl2) |
| CFC113 | GMICHEM | mol mol-1 | xyz | CFC113 (C2Cl3F3) |
| CFC114 | GMICHEM | mol mol-1 | xyz | CFC114 (C2Cl2F4) |
| CFC115 | GMICHEM | mol mol-1 | xyz | CFC115 (C2ClF5) |
| HCFC22 | GMICHEM | mol mol-1 | xyz | HCFC22 (CClF2H) |
| HCFC141b | GMICHEM | mol mol-1 | xyz | HCFC141b (C2Cl2FH3) |
| HCFC142b | GMICHEM | mol mol-1 | xyz | HCFC142b (C2ClF2H3) |
| CF2Br2 | GMICHEM | mol mol-1 | xyz | Halon 1202 |
| CF2ClBr | GMICHEM | mol mol-1 | xyz | Halon 1211 |
| CF3Br | GMICHEM | mol mol-1 | xyz | Halon 1301 |
| H2402 | GMICHEM | mol mol-1 | xyz | Halon 24O2 (C2Br2F4) |
| ACTA | GMICHEM | mol mol-1 | xyz | Acetic acid (C2H4O2) |
| ALD2 | GMICHEM | mol mol-1 | xyz | Acetaldehyde (C2H4O) |
| ALK4 | GMICHEM | mol mol-1 | xyz | C45 alkanes (C4H10) |
| C2H6 | GMICHEM | mol mol-1 | xyz | Ethane |
| C3H8 | GMICHEM | mol mol-1 | xyz | Propane |
| ETP | GMICHEM | mol mol-1 | xyz | Ethylhydroperoxide |
| HAC | GMICHEM | mol mol-1 | xyz | Hydroxyacetone (C3H6O2) |
| IALD | GMICHEM | mol mol-1 | xyz | Hydroxy carbonyl alkenes (C5H8O2) from isoprene |
| IAP | GMICHEM | mol mol-1 | xyz | Peroxide (C5H10O5) from IAO2 |
| ISOP | GMICHEM | mol mol-1 | xyz | Isoprene |
| MACR | GMICHEM | mol mol-1 | xyz | Methacrolein (C4H6O) |
| MEK | GMICHEM | mol mol-1 | xyz | Methyl ethyl ketone (C4H8O) |
| MVK | GMICHEM | mol mol-1 | xyz | Methyl vinyl ketone (C4H6O) |
| PAN | GMICHEM | mol mol-1 | xyz | Peroxyacetyl nitrate (C2H3NO5) |
| PMN | GMICHEM | mol mol-1 | xyz | Peroxymethacryloyl nitrate (C4H5O5N) |
| PPN | GMICHEM | mol mol-1 | xyz | Prexypropionyl nitrate (C3H5O5N) |
| PRPE | GMICHEM | mol mol-1 | xyz | Propene (C3H6) |
| R4N2 | GMICHEM | mol mol-1 | xyz | C4-C5 alkylnitrates (C4H9O3N) |
| RCHO | GMICHEM | mol mol-1 | xyz | C2 aldehydes (C3H6O) |
| RCOOH | GMICHEM | mol mol-1 | xyz | C2 organic acids |
| N2 | GMICHEM | cm^-3 | xyz | Molecular nitrogen |
| HNO3COND | GMICHEM | mol mol-1 | xyz | Condensed nitric acid |
| H | GMICHEM | mol mol-1 | xyz | Ground state atomic hydrogen (2S) |
| MO2 | GMICHEM | mol mol-1 | xyz | Methylperoxy radical (CH3O2) |
| N | GMICHEM | mol mol-1 | xyz | Ground state atomic nitrogen |
| O | GMICHEM | mol mol-1 | xyz | Ground state atomic oxygen (3P) |
| O1D | GMICHEM | mol mol-1 | xyz | First excited state of atomic oxygen (1D) |
| A3O2 | GMICHEM | mol mol-1 | xyz | Primary RO2 (C3H7O2) from propane |
| ATO2 | GMICHEM | mol mol-1 | xyz | RO2 from acetone (C3H6O3) |
| B3O2 | GMICHEM | mol mol-1 | xyz | Secondary RO2 (C3H7O2) from propane |
| EOH | GMICHEM | mol mol-1 | xyz | Ethanol |
| ETO2 | GMICHEM | mol mol-1 | xyz | Ethylperoxy radical (C2H5O2) |
| GLYC | GMICHEM | mol mol-1 | xyz | Glycoaldehyde (Hydroxyacetaldehyde C2H4O2) |
| GLYX | GMICHEM | mol mol-1 | xyz | Glyoxal (2CHO) |
| IAO2 | GMICHEM | mol mol-1 | xyz | RO2 (C5H9O8) from isoprene oxidation products |
| INO2 | GMICHEM | mol mol-1 | xyz | RO2 (C5H8O3N) from ISOP+NO3 |
| INPN | GMICHEM | mol mol-1 | xyz | Peroxide (C5H8O6N2) from INO2 |
| ISN1 | GMICHEM | mol mol-1 | xyz | RO2 (C4H7O4N) from ISN2 |
| ISNP | GMICHEM | mol mol-1 | xyz | Peroxide (C4H7O4N) from ISN1 |
| KO2 | GMICHEM | mol mol-1 | xyz | RO2 (C4H7O3) from C3 ketones |
| MAN2 | GMICHEM | mol mol-1 | xyz | RO2 (C4H6O6N) from MACR+NO3 |
| MAO3 | GMICHEM | mol mol-1 | xyz | Peroxyacyl (C4H5O3) from MVK+MACR |
| MAOP | GMICHEM | mol mol-1 | xyz | Peroxide (C4H6O3) from MAO3 |
| MAP | GMICHEM | mol mol-1 | xyz | Peroxyacetic acid (C2H4O3) |
| MCO3 | GMICHEM | mol mol-1 | xyz | Peroxyacetyl radical (C2H3O3) |
| MGLY | GMICHEM | mol mol-1 | xyz | Methylglyoxal (C3H4O2) |
| MRO2 | GMICHEM | mol mol-1 | xyz | RO2 (C4H7O4) from MACR+OH |
| MRP | GMICHEM | mol mol-1 | xyz | Peroxide (C4H8O4) from MRO2 |
| PO2 | GMICHEM | mol mol-1 | xyz | RO2 (C3H7O3) from propene |
| PP | GMICHEM | mol mol-1 | xyz | Peroxide (C3H8O3) from PO2 |
| PRN1 | GMICHEM | mol mol-1 | xyz | RO2 (C3H5O5N) from propene+NO3 |
| PRPN | GMICHEM | mol mol-1 | xyz | Peroxide (C3H6O3N) from PRN1 |
| R4N1 | GMICHEM | mol mol-1 | xyz | RO2 (C4H9O3N) from R4N2 |
| R4O2 | GMICHEM | mol mol-1 | xyz | RO2 (C4H9O2) from ALK4 |
| R4P | GMICHEM | mol mol-1 | xyz | Peroxide (C4H10O2) from R4O2 |
| RA3P | GMICHEM | mol mol-1 | xyz | Peroxypropyl alcohol (C3H8O2) from A3O2 |
| RB3P | GMICHEM | mol mol-1 | xyz | Peroxide from B3O2 |
| RCO3 | GMICHEM | mol mol-1 | xyz | Peroxypropionyl radical (C3H5O3) |
| RIO1 | GMICHEM | mol mol-1 | xyz | RO2 (C5H9O3) from isoprene oxidation products |
| RIO2 | GMICHEM | mol mol-1 | xyz | RO2 (C5H9O3) from isoprene |
| RIP | GMICHEM | mol mol-1 | xyz | Peroxide (C5H10O3) from RIO2 |
| ROH | GMICHEM | mol mol-1 | xyz | C2 alcohols |
| RP | GMICHEM | mol mol-1 | xyz | Methacrolein peroxy acid (C4H6O3) |
| VRO2 | GMICHEM | mol mol-1 | xyz | RO2 (C4H7O4) from MVK+OH |
| VRP | GMICHEM | mol mol-1 | xyz | Peroxide (C4H8O4) from VRO2 |
| OCSg | GMICHEM | mol mol-1 | xyz | Carbonyl sulfide |
| ACET | GMICHEM | mol mol-1 | xyz | Acetone |
| O2 | GMICHEM | cm^-3 | xyz | Molecular oxygen |
| NUMDENS | GMICHEM | cm^-3 | xyz | Total number density |
| T2M15d | GMICHEM | K | xyz | Daily averages of T2M |
| UNKNOWN | GMIchem | UNKNOWN | xyz | UNKNOWN |
| UNKNOWN | GMIchem | UNKNOWN | xyz | UNKNOWN |
| Bry | GMIchem | mol mol-1 | xyz | Bry for family transport |
| Cly | GMIchem | mol mol-1 | xyz | Cly for family transport |
| UNKNOWN | GOCART | r%vunits(n) | xyz | r%vtitle(n) |
| TS_FOUND | GuestOcean | K | xy | foundation temperature for interface layer |
| STDDEV | Gwd | m | xy | orographic standard deviation |
| CONVEXITY | Gwd | 1 | xy | orographic convexity |
| OA4 | Gwd | 1 | xy | orographic assymetry |
| CLX4 | Gwd | 1 | xy | fractional area |
| THETA | Gwd | 1 | xy | angle of mnt with east (x) |
| SIGMA | Gwd | 1 | xy | orographic slope |
| GAMMA | Gwd | 1 | xy | orographic anisotropy |
| ELVMAX | Gwd | 1 | xy | orographic maximum |
| PFACTOR | HEMCO | 1 | xy | soilnox pfactor restart |
| DRYPERIOD | HEMCO | 1 | xy | soilnox dryperiod restart |
| GWET_PREV | HEMCO | 1 | xy | soilnox gwet prev restart |
| DEP_RESERVOIR | HEMCO | kg m-3 | xy | soilnox dep reservoir restart |
| T_DAVG | HEMCO | 1 | xy | megan t davg restart |
| T_PREVDAY | HEMCO | 1 | xy | megan t prevday restart |
| LAI_PREVDAY | HEMCO | 1 | xy | megan lai prevday restart |
| PARDR_DAVG | HEMCO | Wm2 | xy | megan pardr davg restart |
| PARDF_DAVG | HEMCO | Wm2 | xy | megan pardf davg restart |
| DUDT | IAU | m s-1 | xyz | eastward wind analysis increment |
| DVDT | IAU | m s-1 | xyz | northward wind analysis increment |
| DTDT | IAU | K | xyz | temperature analysis increment |
| DPEDT | IAU | Pa | xyz | edge pressure analysis increment |
| DQVDT | IAU | kg kg-1 | xyz | specific humidity analysis increment |
| DO3DT | IAU | ppmv | xyz | ozone analysis increment |
| DTSDT | IAU | K | xy | skin temparature increment |
| FLX | Irrad | W m-2 | xyz | net downward longwave flux in air |
| FLC | Irrad | W m-2 | xyz | net downward longwave flux in air for clear sky(INTERNAL) |
| FLA | Irrad | W m-2 | xyz | net downward longwave flux in air for clear sky and no aerosol |
| FLXD | Irrad | W m-2 | xyz | downward longwave flux in air |
| FLXU | Irrad | W m-2 | xyz | upward longwave flux in air |
| FLCD | Irrad | W m-2 | xyz | downward longwave flux in air for clear sky |
| FLCU | Irrad | W m-2 | xyz | upward longwave flux in air for clear sky |
| FLAD | Irrad | W m-2 | xyz | downward longwave flux in air for clear sky and no aerosol |
| FLAU | Irrad | W m-2 | xyz | upward longwave flux in air for clear sky and no aerosol |
| DFDTS | Irrad | W m-2 K-1 | xyz | sensitivity of net downward longwave flux in air to surface temperature |
| DFDTSC | Irrad | W m-2 K-1 | xyz | sensitivity of net downward longwave flux in air to surface temperature for clear sky |
| DFDTSNA | Irrad | W m-2 K-1 | xyz | sensitivity of net downward longwave flux in air to surface temperature no aerosol |
| DFDTSCNA | Irrad | W m-2 K-1 | xyz | sensitivity of net downward longwave flux in air to surface temperature for clear sky no aerosol |
| SFCEM | Irrad | W m-2 | xy | longwave flux emitted from surface |
| TS | Irrad | K | xy | surface temperature |
| FLXA | Irrad | W m-2 | xyz | net downward longwave flux in air and no aerosol |
| FLXAD | Irrad | W m-2 | xyz | downward longwave flux in air and no aerosol |
| FLXAU | Irrad | W m-2 | xyz | upward longwave flux in air and no aerosol |
| OLRB09RG | Irrad | W m-2 | xy | upwelling longwave flux at toa in RRTMG band09 |
| DOLRB09RGDT | Irrad | W m-2 K-1 | xy | derivative of upwelling longwave flux at toa in RRTMG band09 wrt surface temp |
| OLRB10RG | Irrad | W m-2 | xy | upwelling longwave flux at toa in RRTMG band10 |
| DOLRB10RGDT | Irrad | W m-2 K-1 | xy | derivative of upwelling longwave flux at toa in RRTMG band10 wrt surface temp |
| OLRB11RG | Irrad | W m-2 | xy | upwelling longwave flux at toa in RRTMG band11 |
| DOLRB11RGDT | Irrad | W m-2 K-1 | xy | derivative of upwelling longwave flux at toa in RRTMG band11 wrt surface temp |
| TS | Lake | K | tile2 | surface skin temperature |
| QS | Lake | kg kg-1 | tile2 | surface specific humidity |
| FR | Lake | 1 | tile2 | ice fraction |
| CH | Lake | kg m-2 s-1 | tile2 | surface heat exchange coefficient |
| CM | Lake | kg m-2 s-1 | tile2 | surface momentum exchange coefficient |
| CQ | Lake | kg m-2 s-1 | tile2 | surface moisture exchange coefficient |
| TS | Landice | K | tile | surface skin temperature |
| QS | Landice | kg kg-1 | tile | surface specific humidity |
| FR | Landice | 1 | tile | ice fraction |
| CH | Landice | kg m-2 s-1 | tile | surface heat exchange coefficient |
| CM | Landice | kg m-2 s-1 | tile | surface momentum exchange coefficient |
| CQ | Landice | kg m-2 s-1 | tile | surface moisture exchange coefficient |
| WESN | Landice | kg m-2 | tile | snow layer mass |
| HTSN | Landice | J m-2 | tile | snow layer heat content |
| SNDZ | Landice | m | tile | snow layer depth |
| TICE | Landice | k | tile | ice layer temperature |
| IRDU001 | Landice | kg m-2 | tile | dust mass in snow bin 1 in GL |
| IRDU002 | Landice | kg m-2 | tile | dust mass in snow bin 2 in GL |
| IRDU003 | Landice | kg m-2 | tile | dust mass in snow bin 3 in GL |
| IRDU004 | Landice | kg m-2 | tile | dust mass in snow bin 4 in GL |
| IRDU005 | Landice | kg m-2 | tile | dust mass in snow bin 5 in GL |
| IRBC001 | Landice | kg m-2 | tile | hydrophobic black carbon mass in snow bin 1 in GL |
| IRBC002 | Landice | kg m-2 | tile | hydrophilic black carbon mass in snow bin 2 in GL |
| IROC001 | Landice | kg m-2 | tile | hydrophobic organic carbon mass in snow in GL |
| IROC002 | Landice | kg m-2 | tile | hydrophilic organic carbon mass in snow in GL |
|  | MAMchem | \#kg | xyz | UNKNOWN |
|  | MAMchem | kg kg-1 | xyz | UNKNOWN |
|  | MAMchem | kg kg-1 | xyz | UNKNOWN |
|  | MAMchem | m | xyz | UNKNOWN |
|  | MAMchem | m | xyz | UNKNOWN |
|  | MAMchem | \#kg | xyz | UNKNOWN |
|  | MAMchem | kg kg-1 | xyz | UNKNOWN |
|  | MAMchem | m | xyz | UNKNOWN |
|  | MAMchem | m | xyz | UNKNOWN |
| N_AKK | MATRIXchem |  | xyz |  |
| M_AKK_SU | MATRIXchem |  | xyz |  |
| N_ACC | MATRIXchem |  | xyz |  |
| M_ACC_SU | MATRIXchem |  | xyz |  |
| N_DD1 | MATRIXchem |  | xyz |  |
| M_DD1_DU | MATRIXchem |  | xyz |  |
| M_DD1_SU | MATRIXchem |  | xyz |  |
| N_DS1 | MATRIXchem |  | xyz |  |
| M_DS1_DU | MATRIXchem |  | xyz |  |
| M_DS1_SU | MATRIXchem |  | xyz |  |
| N_DD2 | MATRIXchem |  | xyz |  |
| M_DD2_DU | MATRIXchem |  | xyz |  |
| M_DD2_SU | MATRIXchem |  | xyz |  |
| N_DS2 | MATRIXchem |  | xyz |  |
| M_DS2_DU | MATRIXchem |  | xyz |  |
| M_DS2_SU | MATRIXchem |  | xyz |  |
| M_SSA_SS | MATRIXchem |  | xyz |  |
| M_SSA_SU | MATRIXchem |  | xyz |  |
| N_SSA | MATRIXchem |  | xyz |  |
| M_SSC_SS | MATRIXchem |  | xyz |  |
| M_SSC_SU | MATRIXchem |  | xyz |  |
| N_SSC | MATRIXchem |  | xyz |  |
| N_OCC | MATRIXchem |  | xyz |  |
| M_OCC_OC | MATRIXchem |  | xyz |  |
| M_OCC_SU | MATRIXchem |  | xyz |  |
| N_BC1 | MATRIXchem |  | xyz |  |
| M_BC1_BC | MATRIXchem |  | xyz |  |
| M_BC1_SU | MATRIXchem |  | xyz |  |
| N_BC2 | MATRIXchem |  | xyz |  |
| M_BC2_BC | MATRIXchem |  | xyz |  |
| M_BC2_SU | MATRIXchem |  | xyz |  |
| N_BC3 | MATRIXchem |  | xyz |  |
| M_BC3_BC | MATRIXchem |  | xyz |  |
| M_BC3_SU | MATRIXchem |  | xyz |  |
| N_DBC | MATRIXchem |  | xyz |  |
| M_DBC_DU | MATRIXchem |  | xyz |  |
| M_DBC_BC | MATRIXchem |  | xyz |  |
| M_DBC_SU | MATRIXchem |  | xyz |  |
| N_BOC | MATRIXchem |  | xyz |  |
| M_BOC_BC | MATRIXchem |  | xyz |  |
| M_BOC_OC | MATRIXchem |  | xyz |  |
| M_BOC_SU | MATRIXchem |  | xyz |  |
| N_BCS | MATRIXchem |  | xyz |  |
| M_BCS_BC | MATRIXchem |  | xyz |  |
| M_BCS_SU | MATRIXchem |  | xyz |  |
| N_MXX | MATRIXchem |  | xyz |  |
| M_MXX_BC | MATRIXchem |  | xyz |  |
| M_MXX_OC | MATRIXchem |  | xyz |  |
| M_MXX_DU | MATRIXchem |  | xyz |  |
| M_MXX_SS | MATRIXchem |  | xyz |  |
| M_MXX_SU | MATRIXchem |  | xyz |  |
| M_NH4 | MATRIXchem |  | xyz |  |
| M_NO3 | MATRIXchem |  | xyz |  |
| M_H2O | MATRIXchem |  | xyz |  |
| DGN_AKK | MATRIXchem | m | xyz | diameter of AKK |
| DGN_ACC | MATRIXchem | m | xyz | diameter of ACC |
| DGN_DD1 | MATRIXchem | m | xyz | diameter of DD1 |
| DGN_DS1 | MATRIXchem | m | xyz | diameter of DS1 |
| DGN_DD2 | MATRIXchem | m | xyz | diameter of |
| DGN_DS2 | MATRIXchem | m | xyz | diameter of AKK |
| DGN_SSA | MATRIXchem | m | xyz | diameter of AKK |
| DGN_SSC | MATRIXchem | m | xyz | diameter of AKK |
| DGN_OCC | MATRIXchem | m | xyz | diameter of AKK |
| DGN_BC1 | MATRIXchem | m | xyz | diameter of AKK |
| DGN_BC2 | MATRIXchem | m | xyz | diameter of AKK |
| DGN_BC3 | MATRIXchem | m | xyz | diameter of AKK |
| DGN_DBC | MATRIXchem | m | xyz | diameter of AKK |
| DGN_BOC | MATRIXchem | m | xyz | diameter of AKK |
| DGN_BCS | MATRIXchem | m | xyz | diameter of AKK |
| DGN_MXX | MATRIXchem | m | xyz | diameter of AKK |
| Q | Moist | kg kg-1 | xyz | specific humidity |
| QLLS | Moist | kg kg-1 | xyz | mass fraction of large scale cloud liquid water |
| QLCN | Moist | kg kg-1 | xyz | mass fraction of convective cloud liquid water |
| CLLS | Moist | 1 | xyz | large scale cloud area fraction |
| CLCN | Moist | 1 | xyz | convective cloud area fraction |
| QILS | Moist | kg kg-1 | xyz | mass fraction of large scale cloud ice water |
| QICN | Moist | kg kg-1 | xyz | mass fraction of convective cloud ice water |
| NCPL | Moist | kg-1 | xyz | particle number for liquid cloud |
| NCPI | Moist | kg-1 | xyz | particle number for ice cloud |
| QRAIN | Moist | kg kg-1 | xyz | mass fraction of rain |
| QSNOW | Moist | kg kg-1 | xyz | mass fraction of snow |
| QGRAUPEL | Moist | kg kg-1 | xyz | mass fraction of graupel |
| QW | Moist | kg kg-1 | xyz | mass fraction of wet air |
| CUSH | Moist | m | xy | Cumulus scale height from UW shlw convection |
| CHLOROPHYLL | Oceanbio | mg m-3 | xyz | chlorophyll concentration |
| CHLOROPHYLL | Oceanbiogeochem | mg m-3 | xyz | chlorophyll concentration |
| NITRATE | Oceanbiogeochem | uM | xyz | nitrate concentration |
| AMMON | Oceanbiogeochem | uM | xyz | ammonium concentration |
| SILICA | Oceanbiogeochem | uM | xyz | silica concentration |
| IRON | Oceanbiogeochem | nM | xyz | dissolved iron concentration |
| DIATOM | Oceanbiogeochem | mg m-3 | xyz | diatom concentration |
| CHLORO | Oceanbiogeochem | mg m-3 | xyz | chlorophyte concentration |
| CYANO | Oceanbiogeochem | mg m-3 | xyz | cyanobacteria concentration |
| COCCO | Oceanbiogeochem | mg m-3 | xyz | coccolithophore concentration |
| DINO | Oceanbiogeochem | mg m-3 | xyz | dinoflagellate concentration |
| PHAEO | Oceanbiogeochem | mg m-3 | xyz | phaeocystis concentration |
| HERB | Oceanbiogeochem | mg m-3 | xyz | herbivore concentration |
| CDET | Oceanbiogeochem | ugC l-1 | xyz | carbonnitrogen detritus concentration |
| SDET | Oceanbiogeochem | uM | xyz | silica detritus concentration |
| FDET | Oceanbiogeochem | nM | xyz | iron detritus concentration |
| DOC | Oceanbiogeochem | uM | xyz | dissolved organic carbon concentration |
| DIC | Oceanbiogeochem | uM | xyz | dissolved inorganic carbon concentration |
| ALK | Oceanbiogeochem | uEq l-1 | xyz | Alkalinity |
| PIC | Oceanbiogeochem | ug l-1 | xyz | Particulate inorganic carbon |
| CDC | Oceanbiogeochem | uM | xyz | Colored dissolved organic carbon |
| COCCOGRO | Oceanbiogeochem | s-1 | xyz | maximum growth rate of coccos |
| COCCOSIN | Oceanbiogeochem | m s-1 | xyz | maximum sinking rate of coccos |
| AVGQ | Oceanbiogeochem | umol m-2 s-1 | xyz | average quantum irradiance |
| CCHLRATIO | Oceanbiogeochem | g to g-1 | xyz | carbon-to-chlorophyll ratio |
| RIKDIA | Oceanbiogeochem | umol m-2 s-1 | xyz | daily light saturation parameter diatoms |
| RIKCHL | Oceanbiogeochem | umol m-2 s-1 | xyz | daily light saturation parameter chloro |
| RIKCYA | Oceanbiogeochem | umol m-2 s-1 | xyz | daily light saturation parameter cyano |
| RIKCOC | Oceanbiogeochem | umol m-2 s-1 | xyz | daily light saturation parameter cocco |
| RIKDIN | Oceanbiogeochem | umol m-2 s-1 | xyz | daily light saturation parameter dino |
| RIKPHA | Oceanbiogeochem | umol m-2 s-1 | xyz | daily light saturation parameter phaeo |
| QS | Openwater | kg kg-1 | tile2 | surface specific humidity |
| CH | Openwater | kg m-2 s-1 | tile2 | surface heat exchange coefficient |
| CM | Openwater | kg m-2 s-1 | tile2 | surface momentum exchange coefficient |
| CQ | Openwater | kg m-2 s-1 | tile2 | surface moisture exchange coefficient |
| Z0 | Openwater | m | tile2 | aerodynamic roughness |
| WW | Openwater | m+2 s-2 | tile2 | vertical velocity scale squared |
| TWMTF | Openwater | K | tile | departure of mean interface temperature from foundation temperature |
| DELTC | Openwater | K | tile | temperature drop across cool layer |
| KPAR_PREV | Orad | m-1 | xy | KPAR previous |
| KPAR_NEXT | Orad | m-1 | xy | KPAR next |
| OX | PChem | mol mol-1 | xyz | odd oxygen volume mixing ratio |
| N2O | PChem | mol mol-1 | xyz | nitrous oxide volume mixing ratio |
| CFC11 | PChem | mol mol-1 | xyz | CFC11 (CCl3F) volume mixing ratio |
| CFC12 | PChem | mol mol-1 | xyz | CFC12 (CCl2F2) volume mixing ratio |
| HCFC22 | PChem | mol mol-1 | xyz | HCFC22 (CHClF2) volume mixing ratio |
| CH4 | PChem | mol mol-1 | xyz | methane volume mixing ratio |
| AOA | PChem | days | xyz | age of air |
| AREACAT | Route | km+2 | unk | area of catchment |
| LENGSC | Route | km+2 | unk | length of channel segment |
| DNSTR | Route | 1 | unk | index of downtream catchment |
| WSTREAM | Route | m+3 | unk | volume of water in local stream |
| WRIVER | Route | m+3 | unk | volume of water in river |
| LRIVERMOUTH | Route | 1 | unk | TileID of the lake tile at the river mouth |
| ORIVERMOUTH | Route | 1 | unk | TileID of the ocean tile at the river mouth |
| HSKINI | SimpleSeaice | kg m-2 | tile | ice skin layer mass |
| TSKINI | SimpleSeaice | K | tile | ice skin temperature |
| SSKINI | SimpleSeaice | psu | tile | ice skin salinity |
| QS | SimpleSeaice | kg kg-1 | tile2 | surface specific humidity |
| CH | SimpleSeaice | kg m-2 s-1 | tile2 | surface heat exchange coefficient |
| CM | SimpleSeaice | kg m-2 s-1 | tile2 | surface momentum exchange coefficient |
| CQ | SimpleSeaice | kg m-2 s-1 | tile2 | surface moisture exchange coefficient |
| Z0 | SimpleSeaice | m | tile2 | aerodynamic roughness |
| WW | SimpleSeaice | m+2 s-2 | tile2 | vertical velocity scale squared |
| FSWN | Solar | 1 | xyz | normalized net downward shortwave flux in air |
| FSCN | Solar | 1 | xyz | normalized net downward shortwave flux in air assuming clear sky |
| FSWUN | Solar | 1 | xyz | normalized upward shortwave flux in air |
| FSCUN | Solar | 1 | xyz | normalized upward shortwave flux in air assuming clear sky |
| FSWBANDN | Solar | 1 | xy | normalized net surface downward shortwave flux per band in air |
| DRUVRN | Solar | 1 | xy | normalized surface downwelling ultraviolet beam flux |
| DFUVRN | Solar | 1 | xy | normalized surface downwelling ultraviolet diffuse flux |
| DRPARN | Solar | 1 | xy | normalized surface downwelling par beam flux |
| DFPARN | Solar | 1 | xy | normalized surface downwelling par diffuse flux |
| DRNIRN | Solar | 1 | xy | normalized surface downwelling nearinfrared beam flux |
| DFNIRN | Solar | 1 | xy | normalized surface downwelling nearinfrared diffuse flux |
| FSWNAN | Solar | 1 | xyz | normalized net downward shortwave flux in air assuming no aerosol |
| FSCNAN | Solar | 1 | xyz | normalized net downward shortwave flux in air assuming clear sky and no aerosol |
| FSWUNAN | Solar | 1 | xyz | normalized upward shortwave flux in air assuming no aerosol |
| FSCUNAN | Solar | 1 | xyz | normalized upward shortwave flux in air assuming clear sky and no aerosol |
| FSWBANDNAN | Solar | 1 | xy | normalized net surface downward shortwave flux per band in air assuming no aerosol |
| UNKNOWN | StratChem | UNKNOWN | xyz | UNKNOWN |
| UNKNOWN | StratChem | UNKNOWN | xyz | UNKNOWN |
| OX | StratChem | mol mol-1 | xyz | odd oxygen |
| NOX | StratChem | mol mol-1 | xyz | odd nitrogen |
| HNO3 | StratChem | mol mol-1 | xyz | nitric acid |
| N2O5 | StratChem | mol mol-1 | xyz | dinitrogen pentoxide |
| HO2NO2 | StratChem | mol mol-1 | xyz | peroxynitric acid |
| CLONO2 | StratChem | mol mol-1 | xyz | chlorine nitrate |
| CLX | StratChem | mol mol-1 | xyz | odd chlorine |
| HCL | StratChem | mol mol-1 | xyz | hydrochloric acid |
| HOCL | StratChem | mol mol-1 | xyz | hypochlorous acid |
| H2O2 | StratChem | mol mol-1 | xyz | hydrogen peroxide |
| BRX | StratChem | mol mol-1 | xyz | odd bromine |
| N2O | StratChem | mol mol-1 | xyz | nitrous oxide |
| CL2 | StratChem | mol mol-1 | xyz | molecular chlorine |
| OCLO | StratChem | mol mol-1 | xyz | chlorine dioxide |
| BRCL | StratChem | mol mol-1 | xyz | bromine chloride |
| HBR | StratChem | mol mol-1 | xyz | hydrogen bromide |
| BRONO2 | StratChem | mol mol-1 | xyz | bromine nitrate |
| CH4 | StratChem | mol mol-1 | xyz | methane |
| HOBR | StratChem | mol mol-1 | xyz | hypobromous acid |
| CH3OOH | StratChem | mol mol-1 | xyz | methyl hydroperoxide |
| CO | StratChem | mol mol-1 | xyz | carbon monoxyde |
| HNO3COND | StratChem | mol mol-1 | xyz | condensed nitric acid |
| CFC11 | StratChem | mol mol-1 | xyz | CFC-11 (CFCl3) |
| CFC12 | StratChem | mol mol-1 | xyz | CFC-12 (CF2Cl2) |
| CFC113 | StratChem | mol mol-1 | xyz | CFC-113 (C2Cl3F3) |
| CFC114 | StratChem | mol mol-1 | xyz | CFC-114 (C2Cl2F4) |
| CFC115 | StratChem | mol mol-1 | xyz | CFC-115 (C2ClF5) |
| HCFC22 | StratChem | mol mol-1 | xyz | HCFC-22 (CHClF2) |
| HCFC141B | StratChem | mol mol-1 | xyz | HCFC-141b (CH3CCl2F) |
| HCFC142B | StratChem | mol mol-1 | xyz | HCFC-142b (CH3CClF2) |
| CCL4 | StratChem | mol mol-1 | xyz | carbon tetrachloride |
| CH3CCL3 | StratChem | mol mol-1 | xyz | methyl chloroform |
| CH3CL | StratChem | mol mol-1 | xyz | methyl chloride |
| CH3BR | StratChem | mol mol-1 | xyz | methyl bromide |
| H1301 | StratChem | mol mol-1 | xyz | halon 1301 (CBrF3) |
| H1211 | StratChem | mol mol-1 | xyz | halon 1211 (CBrClF2) |
| H1202 | StratChem | mol mol-1 | xyz | halon 1202 (CBr2F2) |
| H2402 | StratChem | mol mol-1 | xyz | halon 2402 (C2Br2F4) |
| CHBR3 | StratChem | mol mol-1 | xyz | bromoform |
| CH2BR2 | StratChem | mol mol-1 | xyz | Dibromomethane |
| CH2BRCL | StratChem | mol mol-1 | xyz | CH2BrCl |
| CHBRCL2 | StratChem | mol mol-1 | xyz | CHBrCl2 |
| CHBR2CL | StratChem | mol mol-1 | xyz | CHBr2Cl |
| HFC23 | StratChem | mol mol-1 | xyz | CHF3 |
| HFC32 | StratChem | mol mol-1 | xyz | CH2F2 |
| HFC125 | StratChem | mol mol-1 | xyz | CHF2CF3 |
| HFC134A | StratChem | mol mol-1 | xyz | CH2FCF3 |
| HFC143A | StratChem | mol mol-1 | xyz | CF3CH3 |
| HFC152A | StratChem | mol mol-1 | xyz | CH2CHF2 |
| CO2B | StratChem | mol mol-1 | xyz | lat-depedent CO2 |
| SF6B | StratChem | mol mol-1 | xyz | sulfur hexafluoride |
| AOADAYS | StratChem | days | xyz | age-of-air |
| O3CHEM | StratChem | mol mol-1 | xyz | ozone from chemistry |
| O3P | StratChem | mol mol-1 | xyz | atomic oxygen in the ground state |
| O1D | StratChem | mol mol-1 | xyz | atomic oxygen in the first excited state |
| N | StratChem | mol mol-1 | xyz | ground state atomic nitrogen |
| NO | StratChem | mol mol-1 | xyz | nitric oxide |
| NO2 | StratChem | mol mol-1 | xyz | nitrogen dioxide |
| NO3 | StratChem | mol mol-1 | xyz | nitrogen trioxide |
| HATOMIC | StratChem | mol mol-1 | xyz | atomic hydrogen |
| OH | StratChem | mol mol-1 | xyz | hydroxyl radical |
| HO2 | StratChem | mol mol-1 | xyz | hydroperoxyl radical |
| CL | StratChem | mol mol-1 | xyz | atomic chlorine |
| CLO | StratChem | mol mol-1 | xyz | chlorine monoxide |
| BRO | StratChem | mol mol-1 | xyz | bromine monoxide |
| BR | StratChem | mol mol-1 | xyz | atomic bromine |
| CL2O2 | StratChem | mol mol-1 | xyz | dichlorine peroxide |
| CH2O | StratChem | mol mol-1 | xyz | formaldehyde |
| CH3O2 | StratChem | mol mol-1 | xyz | methyl peroxide |
| RO3OX | StratChem | mol mol-1 | xyz | ozone odd oxygen ratio |
| QS | Surface | kg kg-1 | xy | surface specific humidity |
| TS | Surface | K | xy | surface skin temperature |
| CT | Surface | kg m-2 s-1 | xy | surface exchange coefficient for heat |
| CQ | Surface | kg m-2 s-1 | xy | surface exchange coefficient for moisture |
| CM | Surface | kg m-2 s-1 | xy | surface exchange coefficient for momentum |
| CN | Surface | 1 | xy | surface neutral drag coefficient |
| THAT | Surface | K | xy | effective surface skin temperature |
| QHAT | Surface | kg kg-1 | xy | effective surface specific humidity |
| UHAT | Surface | m s-1 | xy | effective surface eastward velocity |
| VHAT | Surface | m s-1 | xy | effective surface northward velocity |
| RHOS | Surface | kg m-3 | xy | air density at surface |
| D0 | Surface | m | xy | zero plane displacement height |
| DISCHARGE_ADJUST | Surface | 1 | tile | discharge adjustment factor |
| UNKNOWN | TR | UNKNOWN | xyz | UNKNOWN |
| AKS | Turbulence | 1 | xyz | matrix diagonal ahat for scalars |
| BKS | Turbulence | 1 | xyz | matrix diagonal bhat for scalars |
| CKS | Turbulence | 1 | xyz | matrix diagonal c for scalars |
| DKS | Turbulence | s-1 | xyz | sensitivity of tendency to surface value for scalars |
| AKQ | Turbulence | 1 | xyz | matrix diagonal ahat for moisture |
| BKQ | Turbulence | 1 | xyz | matrix diagonal bhat for moisture |
| CKQ | Turbulence | 1 | xyz | matrix diagonal c for moisture |
| DKQ | Turbulence | s-1 | xyz | sensitivity of tendency to surface value for moisture |
| AKV | Turbulence | 1 | xyz | matrix diagonal ahat for winds |
| BKV | Turbulence | 1 | xyz | matrix diagonal bhat for winds |
| CKV | Turbulence | 1 | xyz | matrix diagonal c for winds |
| DKV | Turbulence | s-1 | xyz | sensitivity of tendency to surface value for winds |
| EKV | Turbulence | Pa s-1 | xyz | momentum mixing factor |
| FKV | Turbulence | Pa s-1 | xyz | topographic roughness factor |
| ZLE | Turbulence | m | xyz | geopotential height above surface |
| SINC | Turbulence | m+2 s-3 | xyz | turbulence tendency for dry static energy |
| ZPBL | Turbulence | m | xy | planetary boundary layer height |
| TKESHOC | Turbulence | m+2 s-2 | xyz | turbulent kinetic energy from SHOC |
| TKEDISS | Turbulence | m+2 s-3 | xyz | tke dissipation from SHOC |
| TKEBUOY | Turbulence | m+2 s-3 | xyz | tke buoyancy production from SHOC |
| TKESHEAR | Turbulence | m+2 s-3 | xyz | tke shear production from SHOC |
| TKETRANS | Turbulence | m+2 s-3 | xyz | tke transport from SHOC |
| TKH | Turbulence | m+2 s-1 | xyz | turbulent heat diffusivity from SHOC |
| LSHOC | Turbulence | m | xyz | eddy dissipation length from SHOC |
| BRUNTSHOC | Turbulence | s-1 | xyz | Brunt Vaisala frequency from SHOC |
| SHEARSHOC | Turbulence | s-1 | xyz | Shear from SHOC |
| CLD | Turbulence | 1 | xyz | cloud fraction diagnosed by SHOC |
| WTHV2 | Turbulence | 1 | xyz | Buoyancy flux diagnosed by SHOC |
| DTDT_SHC | Turbulence | K s-1 | xyz | Temperature tendency diagnosed by SHOC |
| DQDT_SHC | Turbulence | kg kg-1 s-1 | xyz | Water vapor tendency diagnosed by SHOC |
| DQLDT_SHC | Turbulence | kg kg-1 s-1 | xyz | Liquid water tendency diagnosed by SHOC |
| DQIDT_SHC | Turbulence | kg kg-1 s-1 | xyz | Ice water tendency diagnosed by SHOC |
| ITY | Vegdyn | 1 | tile | vegetation type |
| Z2CH | Vegdyn | m | tile | vegetation height |
| ASCATZ0 | Vegdyn | m | tile | ASCAT roughness length |
| PLE0 | ctmEnv | Pa | xyz | pressure at layer edges before advection |
| PLE1 | ctmEnv | Pa | xyz | pressure at layer edges after advection |

List of GEOS-5 \[IN\] State variables
