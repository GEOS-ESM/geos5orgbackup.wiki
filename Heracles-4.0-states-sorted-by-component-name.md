---
title: Heracles 4.0 states sorted by component name
last_updated: 2015-08-19T17:36:16+00:00
---
\_\_FORCETOC\_\_

### Import States (907)

| Name | Component | Units | Dim | Long name |
|----|----|----|----|----|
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
| OH | AChem | mol mol-1 | xyz | Hydroxyl radical |
| NO3 | AChem | mol mol-1 | xyz | Nitrogen trixide |
| H2O2 | AChem | mol mol-1 | xyz | Hydrogen peroxide |
| O3 | AChem | kg kg-1 | xyz | Ozone (mass mixing ratio) |
| DMS_CONC_OCEAN | AChem | nmol L-1-1 | xy | Surface seawater concentration of DMS |
| SO2_EMIS_FIRES | AChem | kg m-2 s-1 | xy | SO2 emissions from biomass burning |
| SO2_EMIS_NONENERGY | AChem | kg m-2 s-1 | xy | SO2 emissions from non-energy sectors |
| SO2_EMIS_ENERGY | AChem | kg m-2 s-1 | xy | SO2 emissions from energy sector |
| SO2_EMIS_SHIPPING | AChem | kg m-2 s-1 | xy | SO2 emissions from shipping sector |
| SO2_EMIS_AVIATION_LTO | AChem | kg m-2 s-1 | xy | SO2 emissions from aviation (LTO layer) |
| SO2_EMIS_AVIATION_CDS | AChem | kg m-2 s-1 | xy | SO2 emissions from aviation (CDS layer) |
| SO2_EMIS_AVIATION_CRS | AChem | kg m-2 s-1 | xy | SO2 emissions from aviation (CRS layer) |
| NH3_EMIS | AChem | kg m-2 s-1 | xy | NH3 emissions - all sectors excluding biomass burning |
| NH3_EMIS_FIRE | AChem | kg m-2 s-1 | xy | NH3 emissions - biomass burning |
| SOAG_EMIS | AChem | m-2 s-1 | xy | SOA(gas) surface emissions |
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
| TRADV | AdvCore | X | xyz | advected quantities |
| DUDT | Agcm | m s-1 | xyz | eastward wind analysis increment |
| DVDT | Agcm | m s-1 | xyz | northward wind analysis increment |
| DTDT | Agcm | K | xyz | temperature analysis increment |
| DPEDT | Agcm | Pa | xyz | edge pressure analysis increment |
| DQVDT | Agcm | kg kg-1 | xyz | specific humidity analysis increment |
| DO3DT | Agcm | mol mol-1 | xyz | ozone analysis increment |
| DTSDT | Agcm | K | xy | skin temperature increment |
| BC_BIOMASS | BC | kg s-1 m-2 | xy | BC Biomass Emissions |
| BC_BIOFUEL | BC | 1 | xy | biofuel source |
| BC_EBCANT1 | BC | 1 | xy | source species |
| BC_EBCANT2 | BC | 1 | xy | source species |
| BC_SHIP | BC | 1 | xy | source species |
| ZLE | CARMA | m | xyz | Layer interface geopot height |
| PLE | CARMA | Pa | xyz | Layer interface pressure |
| Q | CARMA | kg kg-1 | xyz | Specific Humidity |
| DQDT | CARMA | kg kg-1 s-1 | xyz | Q tendency - moist physics |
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
| FRACI | CARMA | 1 | xy | Ice fraction |
| WET1 | CARMA | 1 | xy | Surface Soil Wetness |
| AREA | CARMA | m2 | xy | agrid cell area |
| CNV_MFD | CARMA | kg m-2 s-1 | xyz | detraining mass flux |
| CNV_MFC | CARMA | kg m-2 s-1 | xyz | cumulative mass flux |
| CNV_QC | CARMA | kg kg-1 | xyz | grid mean convective condensate |
| U | CARMA | m s-1 | xyz | Eastward (EW) wind |
| V | CARMA | m s-1 | xyz | Northward (NS) wind |
| CFC12 | CFC | kg s-1 m-2 | xy | CFC 12 Emissions |
| CH4_regionMask | CH4 | 1 | xy | source species |
| CH4_sfcFluxiname | CH4 | 1 | xy | source species |
| CH4_ohiname | CH4 | 1 | xyz | source species |
| CO_regionMask | CO | 1 | xy | source species |
| CO_OHiname | CO | 1 | xyz | source species |
| CO_CH4iname | CO | 1 | xyz | source species |
| CO_BFiname | CO | 1 | xy | source species |
| CO_FSiname | CO | 1 | xy | source species |
| CO_ISOPiname | CO | 1 | xy | source species |
| CO_NVOCiname | CO | 1 | xy | source species |
| CO_TERPiname | CO | 1 | xy | source species |
| CO_BIOMASSiname& | CO | 1 | xy | source species |
| CO2_regionMask | CO2 | 1 | xy | source species |
| CO2_BIOMASS | CO2 | 1 | xy | source species |
| CO2_FF | CO2 | 1 | xy | source species |
| CO2_NEP | CO2 | 1 | xy | source species |
| CO2_OCN | CO2 | 1 | xy | source species |
| CO2_CMS_BIOMASS | CO2 | 1 | xy | source species |
| CO2_CMS_FF | CO2 | 1 | xy | source species |
| CO2_CMS_NEP | CO2 | 1 | xy | source species |
| CO2_CMS_T | CO2 | 1 | xy | source species |
| CO2_CMS_S | CO2 | 1 | xy | source species |
| CO2_CMS_PICE | CO2 | 1 | xy | source species |
| CO2_CMS_PCO2 | CO2 | 1 | xy | source species |
| CO2_CMS_OCN | CO2 | 1 | xy | source species |
| PS | Catch | Pa | tile | surface pressure |
| TA | Catch | K | tile | surface air temperature |
| QA | Catch | kg kg-1 | tile | surface air specific humidity |
| UU | Catch | m s-1 | tile | surface wind speed |
| UWINDLMTILE | Catch | m s-1 | tile | levellm uwind |
| VWINDLMTILE | Catch | m s-1 | tile | levellm vwind |
| PCU | Catch | kg m-2 s-1 | tile | liquid water convective precipitation |
| PLS | Catch | kg m-2 s-1 | tile | liquid water large scale precipitation |
| SNO | Catch | kg m-2 s-1 | tile | snowfall |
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
| du_src | DU | 1 | xy | erod |
| HW | DataSea | m | xy | water skin layer depth |
| TW | DataSea | K | xy | water skin temperature |
| SW | DataSea | psu | xy | water skin salinity |
| SWHEAT | DataSea | W m-2 | xyz | solar heating rate |
| TAUX | DataSea | N m-2 | xy | Agrid eastward stress on skin |
| TAUY | DataSea | N m-2 | xy | Agrid northward stress on skin |
| HI | DataSeaIce | m | xy | seaice skin layer depth |
| TI | DataSeaIce | K | xy | seaice skin temperature |
| SI | DataSeaIce | psu | xy | seaice skin salinity |
| HW | DataSeaIce | kg m-2 | xy | water skin layer mass |
| TW | DataSeaIce | K | xy | water skin temperature |
| SW | DataSeaIce | psu | xy | water skin salinity |
| DTDT | DatmoDyn | K s-1 | xyz | T tendency |
| DUDT | DatmoDyn | m s-1 s-1 | xyz | later |
| DVDT | DatmoDyn | m s-1 s-1 | xyz | later |
| DPEDT | DatmoDyn | Pa | xyz | air pressure |
| DQVANA | DatmoDyn | kg kg-1 | xyz | specific humidity vapor increment from analysis |
| DQLANA | DatmoDyn | kg kg-1 | xyz | specific humidity liquid increment from analysis |
| DQIANA | DatmoDyn | kg kg-1 | xyz | specific humidity ice increment from analysis |
| DOXANA | DatmoDyn | kg kg-1 | xyz | ozone increment from analysis |
| PHIS | DatmoDyn | m+2 sec-2 | xy | surface geopotential height |
| TRADV | DatmoDyn | unknown | xy | advected quantities |
| DUDT | DynCore | m s-2 | xyz | eastward wind tendency |
| DVDT | DynCore | m s-2 | xyz | northward wind tendency |
| DTDT | DynCore | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| DQVANA | DynCore | kg kg-1 | xyz | specific humidity increment from analysis |
| DQLANA | DynCore | kg kg-1 | xyz | specific humidity liquid increment from analysis |
| DQIANA | DynCore | kg kg-1 | xyz | specific humidity ice increment from analysis |
| DOXANA | DynCore | kg kg-1 | xyz | ozone increment from analysis |
| DPEDT | DynCore | Pa s-1 | xyz | edge pressure tendency |
| PHIS | DynCore | m+2 s-2 | xy | surface geopotential height |
| TRADV | DynCore | unknown | xy | advected quantities |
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
| SO4 | GAAS | kgkg | xyz | SO4 Mixing Ratio |
| OCphobic | GAAS | kgkg | xyz | Hydrophobic Organic Carbon Mixing Ratio |
| OCphilic | GAAS | kgkg | xyz | Hydrophilic Organic Carbon Mixing Ratio |
| BCphobic | GAAS | kgkg | xyz | Hydrophobic Black Carbon Mixing Ratio |
| BCphilic | GAAS | kgkg | xyz | Hydrophilic Black Carbon Mixing Ratio |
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
| SAD | GMICHEM | m-3 | xyz | sulfate surface area density |
| VEGREG | GMICHEM | 1 | xy | number of land types in gridBox |
| VEGLAI001 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI002 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI003 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI004 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI005 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI006 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI007 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI008 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI009 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI010 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI011 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI012 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI013 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI014 | GMICHEM | 1 | xy | leaf area index |
| VEGLAI015 | GMICHEM | 1 | xy | leaf area index |
| VEGUSE001 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 01 |
| VEGUSE002 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 02 |
| VEGUSE003 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 03 |
| VEGUSE004 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 04 |
| VEGUSE005 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 05 |
| VEGUSE006 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 06 |
| VEGUSE007 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 07 |
| VEGUSE008 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 08 |
| VEGUSE009 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 09 |
| VEGUSE010 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 10 |
| VEGUSE011 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 11 |
| VEGUSE012 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 12 |
| VEGUSE013 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 13 |
| VEGUSE014 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 14 |
| VEGUSE015 | GMICHEM | 1 | xy | fraction of gridBox occupied by land type 15 |
| VEGLAND001 | GMICHEM | 1 | xy | land type 01 in gridBox |
| VEGLAND002 | GMICHEM | 1 | xy | land type 02 in gridBox |
| VEGLAND003 | GMICHEM | 1 | xy | land type 03 in gridBox |
| VEGLAND004 | GMICHEM | 1 | xy | land type 04 in gridBox |
| VEGLAND005 | GMICHEM | 1 | xy | land type 05 in gridBox |
| VEGLAND006 | GMICHEM | 1 | xy | land type 06 in gridBox |
| VEGLAND007 | GMICHEM | 1 | xy | land type 07 in gridBox |
| VEGLAND008 | GMICHEM | 1 | xy | land type 08 in gridBox |
| VEGLAND009 | GMICHEM | 1 | xy | land type 09 in gridBox |
| VEGLAND010 | GMICHEM | 1 | xy | land type 10 in gridBox |
| VEGLAND011 | GMICHEM | 1 | xy | land type 11 in gridBox |
| VEGLAND012 | GMICHEM | 1 | xy | land type 12 in gridBox |
| VEGLAND013 | GMICHEM | 1 | xy | land type 13 in gridBox |
| VEGLAND014 | GMICHEM | 1 | xy | land type 14 in gridBox |
| VEGLAND015 | GMICHEM | 1 | xy | land type 15 in gridBox |
| SOILFERT | GMICHEM | ng N m-2 s-1 | xy | fertilizers |
| SOILPRECIP | GMICHEM | mm d-1 | xy | precipitation |
| ALD2 | GMICHEM | kg s-1 m-2 | xy | ALD2 Biomass Emissions |
| ALK4 | GMICHEM | kg s-1 m-2 | xy | ALK4 Biomass Emissions |
| C2H6 | GMICHEM | kg s-1 m-2 | xy | C2H6 Biomass Emissions |
| PRPE | GMICHEM | kg s-1 m-2 | xy | C3H6 Biomass Emissions |
| C3H8 | GMICHEM | kg s-1 m-2 | xy | C3H8 Biomass Emissions |
| CH2O | GMICHEM | kg s-1 m-2 | xy | CH2O Biomass Emissions |
| CH4 | GMICHEM | kg s-1 m-2 | xy | CH4 Biomass Emissions |
| CO | GMICHEM | kg s-1 m-2 | xy | CO Biomass Emissions |
| MEK | GMICHEM | kg s-1 m-2 | xy | MEK Biomass Emissions |
| NO | GMICHEM | kg s-1 m-2 | xy | NO Biomass Emissions |
| CO_ff | GMICHEM | kg CO m-2 s-1 | xy | CO fossil fuel emissions |
| CO_bf | GMICHEM | kg CO m-2 s-1 | xy | CO biofuel emissions |
| NO_ff | GMICHEM | kg NO m-2 s-1 | xy | NO fossil fuel emissions (non-PP) |
| NO_bf | GMICHEM | kg NO m-2 s-1 | xy | NO biofuel emissions |
| NO_pp | GMICHEM | kg NO m-2 s-1 | xy | NO power plant emissions |
| NO_ship | GMICHEM | kg NO m-2 s-1 | xy | NO shipping emissions |
| CH4_TOT | GMICHEM | kg CH4 m-2 s-1 | xy | CH4 Emissions (wo BB) |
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
| MDUST1 | GMICHEM | kg m-3 | xyz | dust |
| MDUST2 | GMICHEM | kg m-3 | xyz | dust |
| MDUST3 | GMICHEM | kg m-3 | xyz | dust |
| MDUST4 | GMICHEM | kg m-3 | xyz | dust |
| MDUST5 | GMICHEM | kg m-3 | xyz | dust |
| MDUST6 | GMICHEM | kg m-3 | xyz | dust |
| MDUST7 | GMICHEM | kg m-3 | xyz | dust |
| UNKNOWN | GMIchem | state%chemReg%vunits(n) | xyz | state%chemReg%vtitle(n) |
| UNKNOWN | GMIchem | state%chemReg%vunits(n) | xyz | state%chemReg%vtitle(n) |
| AERO | GMIchem | kg kg-1 | xyz | aerosol mass mixing ratios |
| PLE | GOCART | Pa | xyz | air pressure |
| DELP | GOCART | Pa | xyz | pressure thickness |
| RH2 | GOCART | 1 | xyz | Rel Hum after moist |
| UNKNOWN | GOCART | r%vunits(n) | xyz | r%vtitle(n) |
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
| AIRDENS_DRY | GOCART | kgm^3 | xyz | dry air density |
| FCLD | GOCART | 1 | xyz | Cloud fraction for radiation |
| DQDT | GOCART | kgkgs | xyz | Q tendency - moist physics |
| DQRL | GOCART | kgkgs | xyz | Large Scale Rainwater Source - moist physics |
| T | GOCART | K | xyz | air temperature |
| U | GOCART | m s-1 | xyz | eastward wind |
| V | GOCART | m s-1 | xyz | northward wind |
| Q | GOCART | kg kg-1 | xyz | specific humidity |
| O3 | GOCART | kgkg | xyz | ozone mass mixing ratio |
| RH2 | GOCART | 1 | xyz | Rel Hum after moist |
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
| CNV_QC | GOCART | kg kg-1 | xyz | grid mean convective condensate |
| SWNDSRF | GOCART | W m^-2 | xy | surface net downward shortwave flux |
| CLDTT | GOCART | 1 | xy | total cloud area fraction |
| PLE | Gwd | Pa | xyz | air pressure |
| T | Gwd | K | xyz | air temperature |
| Q | Gwd | kg kg-1 | xyz | specific humidity |
| U | Gwd | m s-1 | xyz | eastward wind |
| V | Gwd | m s-1 | xyz | northward wind |
| SGH | Gwd | m | xy | standard deviation of topography |
| PREF | Gwd | Pa | z | reference air pressure |
| QI | Gwd | kg kg-1 | xyz | specific humidity of suspended ice |
| LS_PRCP | Gwd | kg m-2 s-1 | xy | Total LS Surface precipitation flux |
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
| SH | MAMchem | Wm2 | xy | Sensible heat flux |
| Z0H | MAMchem | m | xy | Surface roughness for heat |
| LAI | MAMchem | 1 | xy | Leaf area index |
| LWI | MAMchem | 1 | xy | Land-water-ice flags |
| ZPBL | MAMchem | m | xy | PBL depth |
| FRLAND | MAMchem | 1 | xy | Land fraction |
| FRLAKE | MAMchem | 1 | xy | Lake fraction |
| FRACI | MAMchem | 1 | xy | Ice fraction |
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
| DQDT | MAMchem | kg kg-1 s-1 | xyz | Q tendency - moist physics |
| CNV_QC | MAMchem | kg kg-1 | xyz | Grid mean convective condensate |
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
| PLE | Moist | Pa | xyz | air pressure |
| PREF | Moist | Pa | z | reference air pressure |
| KH | Moist | m+2 s-1 | xyz | scalar diffusivity |
| TH | Moist | K | xyz | potential temperature |
| U | Moist | m s-1 | xyz | eastward wind |
| V | Moist | m s-1 | xyz | northward wind |
| TS | Moist | K | xy | surface temperature |
| FRLAND | Moist | 1 | xy | areal land fraction |
| FROCEAN | Moist | 1 | xy | areal ocean fraction |
| MTR | Moist | X | xyz | tracers for moist |
| KPBL | Moist | 1 | xy | planetary boundary layer level |
| AERO | Moist | 1 | xyz | aerosols |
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
| O3_ireg | O3 | kg s-1 m-2 | xy | O3 emissions |
| UNKNOWN | O3 | kg s-1 m-2 | xy | O3 emissions |
| UNKNOWN | O3 | kg s-1 m-2 | xy | O3 emissions |
| UNKNOWN | O3 | kg s-1 m-2 | xy | O3 emissions |
| OC_regionMask | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | source species |
| UNKNOWN | OC | 1 | xy | source species |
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
| HW | Ogcm | kg | tile | water skin layer mass |
| TW | Ogcm | K | tile | water skin temperature |
| SW | Ogcm | psu | tile | water skin salinity |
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
| DAIDTD | Ogcm | % day-1 | tile | ice area tendency dueto dynamics |
| DVIDTD | Ogcm | cm day-1 | tile | ice volume tendency dueto dynamics |
| TI | Ogcm | K | tile | seaice skin temperature |
| COSZ | Orad | 1 | xy | cosine of the solar zenith angle |
| PENUVR | Orad | W m-2 | xy | net downward penetrating direct UV flux |
| PENPAR | Orad | W m-2 | xy | net downward penetrating direct PAR flux |
| PENUVF | Orad | W m-2 | xy | net downward penetrating diffuse UV flux |
| PENPAF | Orad | W m-2 | xy | net downward penetrating diffuse PAR flux |
| FROCEAN | Orad | 1 | xy | ocean fraction of grid cell |
| H | Orad | dyn-m | xyz | Layer mass |
| PLE | PChem | Pa | xyz | air pressure |
| Q | PChem | kg kg-1 | xyz | specific humidity |
| TROPP | PChem | Pa | xy | tropopause pressure |
| U | Physics | m s-1 | xyz | eastward wind |
| V | Physics | m s-1 | xyz | northward wind |
| DZ | Physics | m | xy | surface layer height |
| TH | Physics | K | xyz | potential temperature |
| T | Physics | K | xyz | air temperature |
| S | Physics | m+2 s-2 | xyz | dry static energy |
| ZLE | Physics | m | xyz | geopotential height |
| PLE | Physics | Pa | xyz | air pressure |
| PLEINST | Radiation | Pa | xyz | air pressure |
| Rn_regionMask | Rn | 1 | xy | source species |
| Rn_EMISSIONiname | Rn | 1 | xy | source species |
| SU_regionMask | SU | 1 | xy | source species |
| SU_H2O2iname | SU | 1 | xyz | source species |
| SU_OHiname | SU | 1 | xyz | source species |
| SU_NO3iname | SU | 1 | xyz | source species |
| SU_BIOMASSiname | SU | 1 | xy | source species |
| SU_ANTHROL1iname | SU | 1 | xy | source species |
| SU_ANTHROL2iname | SU | 1 | xy | source species |
| SU_SHIPSO2iname | SU | 1 | xy | source species |
| SU_SHIPSO4iname | SU | 1 | xy | source species |
| SU_DMSOiname | SU | 1 | xy | source species |
| SU_AIRCRAFTiname | SU | 1 | xyz | source species |
| ALW | Saltwater | W m-2 | tile | linearization of surface upwelling longwave flux |
| BLW | Saltwater | W m-2 K-1 | tile | linearization of surface upwelling longwave flux |
| LWDNSRF | Saltwater | W m-2 | tile | surface downwelling longwave flux |
| DRPAR | Saltwater | W m-2 | tile | surface downwelling par beam flux |
| DFPAR | Saltwater | W m-2 | tile | surface downwelling par diffuse flux |
| DRNIR | Saltwater | W m-2 | tile | surface downwelling nir beam flux |
| DFNIR | Saltwater | W m-2 | tile | surface downwelling nir diffuse flux |
| DRUVR | Saltwater | W m-2 | tile | surface downwelling uvr beam flux |
| DFUVR | Saltwater | W m-2 | tile | surface downwelling uvr diffuse flux |
| EVAP | Saltwater | kg m-2 s-1 | tile | evaporation |
| SH | Saltwater | W m-2 | tile | upward sensible heat flux |
| TAUX | Saltwater | N m-2 | tile | eastward surface stress |
| TAUY | Saltwater | N m-2 | tile | northward surface stress |
| DEVAP | Saltwater | kg m-2 s-1 | tile | derivative of evaporation |
| DSH | Saltwater | W m-2 | tile | derivative of upward sensible heat flux |
| SNO | Saltwater | kg m-2 s-1 | tile | snowfall |
| TA | Saltwater | K | tile | surface air temperature |
| QA | Saltwater | kg kg-1 | tile | surface air specific humidity |
| UU | Saltwater | m s-1 | tile | surface wind speed |
| UWINDLMTILE | Saltwater | m s-1 | tile | levellm uwind |
| VWINDLMTILE | Saltwater | m s-1 | tile | levellm vwind |
| DZ | Saltwater | m | tile | surface layer height |
| PS | Saltwater | Pa | tile | surface pressure |
| PCU | Saltwater | kg m-2 s-1 | tile | liquid water convective precipitation |
| PLS | Saltwater | kg m-2 s-1 | tile | liquid water large scale precipitation |
| THATM | Saltwater | K | tile | effective surface skin temperature |
| QHATM | Saltwater | kg kg-1 | tile | effective surface specific humidity |
| UHATM | Saltwater | m s-1 | tile | effective surface zonal velocity |
| VHATM | Saltwater | m s-1 | tile | effective surface meridional velocity |
| CTATM | Saltwater | kg m-2 s-1 | tile | surface exchange coefficient for heat |
| CQATM | Saltwater | kg m-2 s-1 | tile | surface exchange coefficient for moisture |
| CMATM | Saltwater | kg m-2 s-1 | tile | surface exchange coefficient for momentum |
| FRACICE | Saltwater | 1 | tile | ice covered fraction of tile |
| UW | Saltwater | m s-1 | tile | zonal velocity of surface water |
| UI | Saltwater | m s-1 | tile | zonal velocity of surface ice |
| VW | Saltwater | m s-1 | tile | meridional velocity of surface water |
| VI | Saltwater | m s-1 | tile | meridional velocity of surface ice |
| KPAR | Saltwater | m-1 | tile | PAR extinction coefficient |
| TS_FOUND | Saltwater | K | tile | foundation temperature for interface layer |
| DTSDT | Saltwater | K s-1 | tile | skin temperature analysis tendency |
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
| DELP | StratChem | Pa | xyz | pressure thickness |
| PLE | StratChem | Pa | xyz | air pressure |
| Q | StratChem | kg kg-1 | xyz | specific humidity |
| QCTOT | StratChem | kg kg-1 | xyz | mass fraction of total cloud water |
| T | StratChem | K | xyz | air temperature |
| AIRDENS | StratChem | kg m-3 | xyz | air density |
| TROPP | StratChem | Pa | xy | tropopause pressure based on blended estimate |
| AREA | StratChem | m^2 | xy | agrid cell area |
| LFR | StratChem | km-2 s-1 | xy | lightning flash rate |
| DUDT | Superdyn | m s-2 | xyz | eastward wind tendency |
| DVDT | Superdyn | m s-2 | xyz | northward wind tendency |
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
| AERO_DP | Surface | kg m-2 s-1 | xy | aerosol deposition |
| DTSDT | Surface | K s-1 | xy | skin temperature analysis tendency |
| TROPP | TR | Pa | xy | tropopause pressure based on blended estimate |
| PLE | TR | Pa | xyz | air pressure |
| ZLE | TR | m | xyz | geopotential height |
| T | TR | K | xyz | air temperature |
| AIRDENS | TR | kgm^3 | xyz | air density |
| AREA | TR | m^2 | xy | agrid cell area |
| Q | TR | kg kg-1 | xyz | specific humidity |
| LWI | TR | 1 | xy | land-ocean-ice mask |
| T2M | TR | K | xy | 2-meter air temperature |
| CLDTT | TR | 1 | xy | total cloud area fraction |
| Z0H | TR | m | xy | surface roughness for heat |
| SWNDSRF | TR | W m-2 | xy | surface net downward shortwave flux |
| USTAR | TR | m s-1 | xy | surface velocity scale |
| FRACI | TR | 1 | xy | ice covered fraction of tile |
| TSOIL1 | TR | K | xy | soil temperatures layer 1 |
| DQDT | TR | s-1 | xyz | specific humidity tendency due to moist |
| PFL_CN | TR | kg m-2 s-1 | xyz | 3D flux of liquid convective precipitation |
| PFL_LSAN | TR | kg m-2 s-1 | xyz | 3D flux of liquid nonconvective precipitation |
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
| PHIS | mkiau | m2 sec-2 | xy | surface geopotential height |
| AK | mkiau | Pa | z | hybrid sigma pressure a |
| BK | mkiau | Pa | z | hybrid sigma pressure b |
| PLE | mkiau | Pa | xyz | air pressure |
| T | mkiau | K | xyz | air temperature |
| U | mkiau | m s-1 | xyz | eastward wind |
| V | mkiau | m s-1 | xyz | northward wind |
| O3PPMV | mkiau | ppmv | xyz | ozone volume mixing ratio |
| TS | mkiau | K | xy | skin temperature |
| QV | mkiau | kgkg | xyz | water vapor specific humdity |

List of GEOS-5 \[IM\] State variables

\_\_FORCETOC\_\_

### Export States (3055)

| Name | Component | Units | Dim | Long name |
|----|----|----|----|----|
| EMIS_S_DMS | AChem | kg m-2 s-1 | xy | DMS emissions in kg-S m-2 s-1 |
| EMIS_S_SO2 | AChem | kg m-2 s-1 | xy | SO2 emissions in kg-S m-2 s-1 |
| EMIS_DMS | AChem | kg m-2 s-1 | xy | DMS emissions |
| EMIS_SO2 | AChem | kg m-2 s-1 | xy | SO2 emissions from biomass burning and anthropogenic sources |
| EMIS_SO2_EXV | AChem | kg m-2 s-1 | xy | SO2 emissions from explosive volcanoes |
| EMIS_SO2_NXV | AChem | kg m-2 s-1 | xy | SO2 emissions from non-explosive volcanoes |
| EMIS_SO2_VOLC | AChem | kg m-2 s-1 | xy | SO2 emissions from explosive and non-explosive volcanoes |
| CIML_S_DMS | AChem | kg m-2 | xy | Column integrated mass loading of DMS in kg-S m-2 |
| CIML_S_MSA | AChem | kg m-2 | xy | Column integrated mass loading of MSA in kg-S m-2 |
| CIML_S_SO2 | AChem | kg m-2 | xy | Column integrated mass loading of SO2 in kg-S m-2 |
| CIML_S_H2SO4 | AChem | kg m-2 | xy | Column integrated mass loading of H2SO4 in kg-S m-2 |
| CIML_S_GAS | AChem | kg m-2 | xy | Column integrated mass loading of sulfur in gas phase |
| CIML_DMS | AChem | kg m-2 | xy | Column integrated mass loading of DMS |
| CIML_MSA | AChem | kg m-2 | xy | Column integrated mass loading of MSA |
| CIML_SO2 | AChem | kg m-2 | xy | Column integrated mass loading of SO2 |
| CIML_H2SO4 | AChem | kg m-2 | xy | Column integrated mass loading of H2SO4 |
| DRY_DEP_SO2 | AChem | kg m-2 s-1 | xy | Dry deposition flux of sulfur dioxide (SO2 gas) |
| DRY_DEP_H2SO4 | AChem | kg m-2 s-1 | xy | Dry deposition flux of sulfuric acid (H2SO4 gas) |
| DRY_DEP_DMS | AChem | kg m-2 s-1 | xy | Dry deposition flux of DMS |
| DRY_DEP_MSA | AChem | kg m-2 s-1 | xy | Dry deposition flux of MSA |
| DRY_DEP_NH3 | AChem | kg m-2 s-1 | xy | Dry deposition flux of NH3 |
| DRY_DEP_SOAG | AChem | kg m-2 s-1 | xy | Dry deposition flux of SOA(gas) |
| pSO4_aq | AChem | mol mol-1 s-1 | xyz | production rate of sulfate (S(VI)) in aqueous phase |
| pNH4_aq | AChem | mol mol-1 s-1 | xyz | production rate of ammonium (NH4) in aqueous phase |
| pSO4_aq_SO2 | AChem | mol mol-1 s-1 | xyz | production rate of sulfate (SO4) from sulfur dioxide (SO2) in aqueous phase |
| pSO4_aq_H2SO4 | AChem | mol mol-1 s-1 | xyz | production rate of sulfate (SO4) from irreversible uptake of sulfuric acid vapor (H2SO2) in aqueous phase |
| pNH4_aq_NH3 | AChem | mol mol-1 s-1 | xyz | production rate of ammonium (NH4) from dissociation of ammonia (NH3) in aqueous phase |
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
| DOXDTDYN | ARIESg3 | kg kg-1 s-1 | xyz | tendency of ozone due to dynamics |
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
| PE | Agcm | m+2 | xy | isotropic variance of filtered topography |
| PT | Agcm | m+2 | xy | isotropic variance of filtered topography |
| TV | Agcm | m+2 | xy | isotropic variance of filtered topography |
| T | Agcm | m+2 | xy | isotropic variance of filtered topography |
| U | Agcm | m+2 | xy | isotropic variance of filtered topography |
| V | Agcm | m+2 | xy | isotropic variance of filtered topography |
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
| BCMASS | BC | kgkg | xyz | Black Carbon Mass Mixing Ratio |
| BCCONC | BC | kg m-3 | xyz | Black Carbon Mass Concentration |
| BCEXTCOEF | BC | m-1 | xyz | Black Carbon Extinction Coefficient \[550 nm\] |
| BCSCACOEF | BC | m-1 | xyz | Black Carbon Scattering Coefficient \[550 nm\] |
| BCEM001 | BC | kg m-2 s-1 | xy | Black Carbon Emission Bin 001 |
| BCEM002 | BC | kg m-2 s-1 | xy | Black Carbon Emission Bin 002 |
| BCSD001 | BC | kg m-2 s-1 | xy | Black Carbon Sedimentation Bin 001 |
| BCSD002 | BC | kg m-2 s-1 | xy | Black Carbon Sedimentation Bin 002 |
| BCDP001 | BC | kg m-2 s-1 | xy | Black Carbon Dry Deposition Bin 001 |
| BCDP002 | BC | kg m-2 s-1 | xy | Black Carbon Dry Deposition Bin 002 |
| BCWT001 | BC | kg m-2 s-1 | xy | Black Carbon Wet Deposition Bin 001 |
| BCWT002 | BC | kg m-2 s-1 | xy | Black Carbon Wet Deposition Bin 002 |
| BCSV001 | BC | kg m-2 s-1 | xy | Black Carbon Convective Scavenging Bin 001 |
| BCSV002 | BC | kg m-2 s-1 | xy | Black Carbon Convective Scavenging Bin 002 |
| BCHYPHIL | BC | kg m-2 s-1 | xy | Black Carbon Hydrophobic to Hydrophilic |
| BCEMAN | BC | kg m-2 s-1 | xy | Black Carbon Anthropogenic Emissions |
| BCEMBB | BC | kg m-2 s-1 | xy | Black Carbon Biomass Burning Emissions |
| BCEMBF | BC | kg m-2 s-1 | xy | Black Carbon Biofuel Emissions |
| BCSMASS | BC | kg m-3 | xy | Black Carbon Surface Mass Concentration |
| BCCMASS | BC | kg m-2 | xy | Black Carbon Column Mass Density |
| BCEXTTAU | BC | 1 | xy | Black Carbon Extinction AOT \[550 nm\] |
| BCSCATAU | BC | 1 | xy | Black Carbon Scattering AOT \[550 nm\] |
| BCANGSTR | BC | 1 | xy | Black Carbon Angstrom parameter \[470-870 nm\] |
| BCFLUXU | BC | kg m-1 s-1 | xy | Black Carbon column u-wind mass flux |
| BCFLUXV | BC | kg m-1 s-1 | xy | Black Carbon column v-wind mass flux |
| CARMA_DUEM | CARMA | kg m-2 s-1 | xy | Dust emission flux |
| CARMA_DUDP | CARMA | kg m-2 s-1 | xy | Dust deposition flux |
| CARMA_DUSD | CARMA | kg m-2 s-1 | xy | Dust sedimentation flux |
| CARMA_DUWT | CARMA | kg m-2 s-1 | xy | Dust wet-deposition flux |
| CARMA_DUSV | CARMA | kg m-2 s-1 | xy | Dust convective scavenging flux |
| CARMA_DUCMASS | CARMA | kg m-2 | xy | Dust column burden |
| CARMA_DUCM001 | CARMA | kg m-2 | xy | Dust column burden Bin 001 |
| CARMA_DUCM002 | CARMA | kg m-2 | xy | Dust column burden Bin 002 |
| CARMA_DUCM003 | CARMA | kg m-2 | xy | Dust column burden Bin 003 |
| CARMA_DUCM004 | CARMA | kg m-2 | xy | Dust column burden Bin 004 |
| CARMA_DUCM005 | CARMA | kg m-2 | xy | Dust column burden Bin 005 |
| CARMA_DUCM006 | CARMA | kg m-2 | xy | Dust column burden Bin 006 |
| CARMA_DUCM007 | CARMA | kg m-2 | xy | Dust column burden Bin 007 |
| CARMA_DUCM008 | CARMA | kg m-2 | xy | Dust column burden Bin 008 |
| CARMA_DUSMASS | CARMA | kg m-3 | xy | Dust surface mass concentration |
| CARMA_DUEXTTAU | CARMA | 1 | xy | Dust 550-nm extinction AOT |
| CARMA_DUSCATAU | CARMA | 1 | xy | Dust 550-nm scattering AOT |
| CARMA_DUANGSTR | CARMA | 1 | xy | Dust 470-870 nm Angstrom parameter |
| CARMA_DUFLUXU | CARMA | kg m-1 s-1 | xy | Dust column u-wind mass flux |
| CARMA_DUFLUXV | CARMA | kg m-1 s-1 | xy | Dust column v-wind mass flux |
| CARMA_DUMASS | CARMA | kg kg-1 | xyz | Dust Mass Mixing Ratio |
| CARMA_DUCONC | CARMA | kg m-3 | xyz | Dust Mass Concentration |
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
| CARMA_TOTEXTTAU | CARMA | 1 | xy | Total 550-nm extinction AOT |
| CARMA_TOTSCATAU | CARMA | 1 | xy | Total 550-nm scattering AOT |
| CARMA_TOTANGSTR | CARMA | 1 | xy | Total 470-870 nm Angstrom parameter |
| AERO | CARMAchem | kg kg-1 | xyz | aerosol mass mixing ratios |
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
| SNOWDP | Catch | m | tile | snow depth |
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
| CHEM_TRACERS | Chem | X |  | chemistry friendly tracers |
| CHEM_TRACERS | Chem | X |  | chemistry friendly tracers |
| CHEM_TRACERS | Chem | X |  | chemistry friendly tracers |
| AERO | Chem | kg kg-1 | xyz | aerosol mass mixing ratios |
| AERO_DP | Chem | kg m-2 s-1 | xy | aerosol deposition |
| AERO_DP | Chem | kg m-2 s-1 | xy | aerosol deposition |
| AERO_DP | Chem | kg m-2 s-1 | xy | aerosol deposition |
| AIRDENS | ChemEnv | kg m-3 | xyz | moist air density |
| AIRDENS_DRY | ChemEnv | kg m-3 | xyz | dry air density |
| DELP | ChemEnv | Pa | xyz | pressure thickness |
| TPREC | ChemEnv | kg m-2 s-1 | xy | total precipitation |
| CN_PRCP | ChemEnv | kg m-2 s-1 | xy | Convective precipitation |
| NCN_PRCP | ChemEnv | kg m-2 s-1 | xy | Non-convective precipitation |
| DUMASS | DU | kg kg-1 | xyz | Dust Mass Mixing Ratio |
| DUMASS25 | DU | kg kg-1 | xyz | Dust Mass Mixing Ratio - PM 2.5 |
| DUCONC | DU | kg m-3 | xyz | Dust Mass Concentration |
| DUEXTCOEF | DU | m-1 | xyz | Dust Extinction Coefficient \[550 nm\] |
| DUSCACOEF | DU | m-1 | xyz | Dust Scattering Coefficient \[550 nm\] |
| DUEM001 | DU | kg m-2 s-1 | xy | Dust Emission Bin 001 |
| DUEM002 | DU | kg m-2 s-1 | xy | Dust Emission Bin 002 |
| DUEM003 | DU | kg m-2 s-1 | xy | Dust Emission Bin 003 |
| DUEM004 | DU | kg m-2 s-1 | xy | Dust Emission Bin 004 |
| DUEM005 | DU | kg m-2 s-1 | xy | Dust Emission Bin 005 |
| DUSD001 | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 001 |
| DUSD002 | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 002 |
| DUSD003 | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 003 |
| DUSD004 | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 004 |
| DUSD005 | DU | kg m-2 s-1 | xy | Dust Sedimentation Bin 005 |
| DUDP001 | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 001 |
| DUDP002 | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 002 |
| DUDP003 | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 003 |
| DUDP004 | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 004 |
| DUDP005 | DU | kg m-2 s-1 | xy | Dust Dry Deposition Bin 005 |
| DUWT001 | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 001 |
| DUWT002 | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 002 |
| DUWT003 | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 003 |
| DUWT004 | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 004 |
| DUWT005 | DU | kg m-2 s-1 | xy | Dust Wet Deposition Bin 005 |
| DUSV001 | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 001 |
| DUSV002 | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 002 |
| DUSV003 | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 003 |
| DUSV004 | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 004 |
| DUSV005 | DU | kg m-2 s-1 | xy | Dust Convective Scavenging Bin 005 |
| DUSMASS | DU | kg m-3 | xy | Dust Surface Mass Concentration |
| DUCMASS | DU | kg m-2 | xy | Dust Column Mass Density |
| DUEXTTAU | DU | 1 | xy | Dust Extinction AOT \[550 nm\] |
| DUSCATAU | DU | 1 | xy | Dust Scattering AOT \[550 nm\] |
| DUSMASS25 | DU | kg m-3 | xy | Dust Surface Mass Concentration - PM 2.5 |
| DUCMASS25 | DU | kg m-2 | xy | Dust Column Mass Density - PM 2.5 |
| DUEXTT25 | DU | 1 | xy | Dust Extinction AOT \[550 nm\] - PM 2.5 |
| DUSCAT25 | DU | 1 | xy | Dust Scattering AOT \[550 nm\] - PM 2.5 |
| DUAERIDX | DU | 1 | xy | Dust TOMS UV Aerosol Index |
| DUFLUXU | DU | kg m-1 s-1 | xy | Dust column u-wind mass flux |
| DUFLUXV | DU | kg m-1 s-1 | xy | Dust column v-wind mass flux |
| DUEXTTFM | DU | 1 | xy | Dust Extinction AOT \[550 nm\] - PM 1.0 um |
| DUSCATFM | DU | 1 | xy | Dust Scattering AOT \[550 nm\] - PM 1.0 um |
| DUANGSTR | DU | 1 | xy | Dust Angstrom parameter \[470-870 nm\] |
| UW | DataSea | m s-1 | xy | zonal velocity of surface water |
| VW | DataSea | m s-1 | xy | meridional velocity of surface water |
| TS_FOUND | DataSea | K | xy | foundation temperature for interface layer |
| TSCALE | DataSea | sec | xy | relaxation time scale |
| DEL_RHO | DataSea | kg m-3 | xy | density difference |
| USTAR_w | DataSea | m s-1 | xy | ustar over water |
| UI | DataSeaIce | m s-1 | xy | zonal velocity of surface seaice |
| VI | DataSeaIce | m s-1 | xy | meridional velocity of surface seaice |
| FRACICE | DataSeaIce | 1 | xy | fractional cover of seaice |
| MELTQ | DataSeaIce | W m-2 | xy | heat of melting or freezing |
| PLE | DatmoDyn | Pascals | xyz | Pressure at the edges |
| T | DatmoDyn | K | xyz | air temperature |
| U | DatmoDyn | ms | xyz | Zonal wind |
| V | DatmoDyn | ms | xyz | meridional wind |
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
| AREA | DatmoDyn | m+2 | xy | agrid cell area |
| AK | DatmoDyn | 1 | z | hybrid sigma pressure a |
| BK | DatmoDyn | 1 | z | hybrid sigma pressure b |
| U_CGRID | DatmoDyn | m s-1 | xyz | eastward wind on C-Grid |
| V_CGRID | DatmoDyn | m s-1 | xyz | northward wind on C-Grid |
| U_DGRID | DatmoDyn | m s-1 | xyz | eastward wind on native D-Grid |
| V_DGRID | DatmoDyn | m s-1 | xyz | northward wind on native D-Grid |
| PT | DatmoDyn | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | DatmoDyn | Pa | xyz | air pressure |
| KE | DynCore | J m-2 | xy | vertically integrated kinetic energy |
| TAVE | DynCore | K | xy | vertically averaged dry temperature |
| UAVE | DynCore | m sec-1 | xy | vertically averaged zonal wind |
| KEPHY | DynCore | W m-2 | xy | vertically integrated kinetic energy tendency due to physics |
| PEPHY | DynCore | W m-2 | xy | total potential energy tendency due to physics |
| TEPHY | DynCore | W m-2 | xy | mountain work tendency due to physics |
| KEANA | DynCore | W m-2 | xy | total kinetic energy tendency due to analysis |
| PEANA | DynCore | W m-2 | xy | total potential energy tendency due to analysis |
| TEANA | DynCore | W m-2 | xy | mountain work tendency due to analysis |
| KEHOT | DynCore | W m-2 | xy | vertically integrated kinetic energy tendency due to HOT |
| KEDP | DynCore | W m-2 | xy | vertically integrated kinetic energy tendency due to pressure change |
| KEADV | DynCore | W m-2 | xy | vertically integrated kinetic energy tendency due to dynamics advection |
| KEPG | DynCore | W m-2 | xy | vertically integrated kinetic energy tendency due to pressure gradient |
| KEDYN | DynCore | W m-2 | xy | vertically integrated kinetic energy tendency due to dynamics |
| PEDYN | DynCore | W m-2 | xy | vertically integrated potential energy tendency due to dynamics |
| TEDYN | DynCore | W m-2 | xy | mountain work tendency due to dynamics |
| KECDCOR | DynCore | W m-2 | xy | vertically integrated kinetic energy tendency due to cdcore |
| PECDCOR | DynCore | W m-2 | xy | vertically integrated potential energy tendency due to cdcore |
| TECDCOR | DynCore | W m-2 | xy | mountain work tendency due to cdcore |
| QFIXER | DynCore | W m-2 | xy | vertically integrated potential energy tendency due to CONSV |
| KEREMAP | DynCore | W m-2 | xy | vertically integrated kinetic energy tendency due to remap |
| PEREMAP | DynCore | W m-2 | xy | vertically integrated potential energy tendency due to remap |
| TEREMAP | DynCore | W m-2 | xy | mountain work tendency due to remap |
| KEGEN | DynCore | W m-2 | xy | vertically integrated generation of kinetic energy |
| DKERESIN | DynCore | W m-2 | xy | vertically integrated kinetic energy residual from inertial terms |
| DKERESPG | DynCore | W m-2 | xy | vertically integrated kinetic energy residual from PG terms |
| DMDTANA | DynCore | kg m-2 s-1 | xy | vertically integrated mass tendency due to analysis |
| DOXDTANAINT | DynCore | kg m-2 s-1 | xy | vertically integrated ozone tendency due to analysis |
| DQVDTANAINT | DynCore | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to analysis |
| DQLDTANAINT | DynCore | kg m-2 s-1 | xy | vertically integrated liquid water tendency due to analysis |
| DQIDTANAINT | DynCore | kg m-2 s-1 | xy | vertically integrated ice water tendency due to analysis |
| DMDTDYN | DynCore | kg m-2 s-1 | xy | vertically integrated mass tendency due to dynamics |
| DOXDTDYNINT | DynCore | kg m-2 s-1 | xy | vertically integrated ozone tendency due to dynamics |
| DTHVDTDYNINT | DynCore | K kg m-2 s-1 | xy | vertically integrated THV tendency due to dynamics |
| DTHVDTREMAP | DynCore | K kg m-2 s-1 | xy | vertically integrated THV tendency due to vertical remapping |
| DTHVDTCONSV | DynCore | K kg m-2 s-1 | xy | vertically integrated THV tendency due to TE conservation |
| DTHVDTPHYINT | DynCore | K kg m-2 s-1 | xy | vertically integrated THV tendency due to physics |
| DTHVDTANAINT | DynCore | K kg m-2 s-1 | xy | vertically integrated THV tendency due to analysis |
| DQVDTDYNINT | DynCore | kg m-2 s-1 | xy | vertically integrated water vapor tendency due to dynamics |
| DQLDTDYNINT | DynCore | kg m-2 s-1 | xy | vertically integrated liquid water tendency due to dynamics |
| DQIDTDYNINT | DynCore | kg m-2 s-1 | xy | vertically integrated ice water tendency due to dynamics |
| CONVKE | DynCore | W m-2 | xy | vertically integrated kinetic energy convergence |
| CONVTHV | DynCore | W m-2 | xy | vertically integrated thetav convergence |
| CONVCPT | DynCore | W m-2 | xy | vertically integrated enthalpy convergence |
| CONVPHI | DynCore | W m-2 | xy | vertically integrated geopotential convergence |
| U | DynCore | m s-1 | xyz | eastward wind |
| V | DynCore | m s-1 | xyz | northward wind |
| T | DynCore | K | xyz | air temperature |
| PL | DynCore | Pa | xyz | mid level pressure |
| ZLE | DynCore | m | xyz | edge heights |
| ZL | DynCore | m | xyz | mid layer heights |
| S | DynCore | m | xyz | mid layer dry static energy |
| PLE | DynCore | Pa | xyz | edge pressure |
| TH | DynCore | K | xyz | potential temperature |
| PLK | DynCore | Pa\$^\kappa\$ | xyz | mid-layer p\$^\kappa\$ |
| W | DynCore | m s-1 | xyz | vertical velocity |
| OMEGA | DynCore | Pa s-1 | xyz | vertical pressure velocity |
| CX | DynCore |  | xyz | eastward accumulated courant number |
| CY | DynCore |  | xyz | northward accumulated courant number |
| CU | DynCore |  | xyz | eastward accumulated courant number |
| CV | DynCore |  | xyz | northward accumulated courant number |
| MX | DynCore | Pa m+2 s-1 | xyz | pressure weighted accumulated eastward mass flux |
| MY | DynCore | Pa m+2 s-1 | xyz | pressure weighted accumulated northward mass flux |
| MFX | DynCore | Pa m+2 s-1 | xyz | pressure weighted accumulated eastward mass flux |
| MFY | DynCore | Pa m+2 s-1 | xyz | pressure weighted accumulated northward mass flux |
| MFZ | DynCore | kg m-2 s-1 | xyz | vertical mass flux |
| PV | DynCore | m+2 kg-1 s-1 | xyz | ertels isentropic potential vorticity |
| EPV | DynCore | K m+2 kg-1 s-1 | xyz | ertels potential vorticity |
| Q | DynCore | 1 | xyz | specific humidity |
| QC | DynCore | 1 | xyz | specific mass of condensate |
| DUDTANA | DynCore | mss | xyz | tendency of eastward wind due to analysis |
| DVDTANA | DynCore | mss | xyz | tendency of northward wind due to analysis |
| DTDTANA | DynCore | K s-1 | xyz | tendency of air temperature due to analysis |
| DDELPDTANA | DynCore | K s-1 | xyz | tendency of pressure thickness due to analysis |
| DUDTDYN | DynCore | mss | xyz | tendency of eastward wind due to dynamics |
| DVDTDYN | DynCore | mss | xyz | tendency of northward wind due to dynamics |
| DTDTDYN | DynCore | K s-1 | xyz | tendency of air temperature due to dynamics |
| DQVDTDYN | DynCore | kgkgs | xyz | tendency of specific humidity due to dynamics |
| DQIDTDYN | DynCore | kgkgs | xyz | tendency of ice water due to dynamics |
| DQLDTDYN | DynCore | kgkgs | xyz | tendency of liquid water due to dynamics |
| DOXDTDYN | DynCore | kgkgs | xyz | tendency of ozone due to dynamics |
| PREF | DynCore | Pa | z | reference air pressure |
| AK | DynCore | 1 | z | hybrid sigma pressure a |
| BK | DynCore | 1 | z | hybrid sigma pressure b |
| PHIS | DynCore | m | xy | surface height |
| PS | DynCore | Pa | xy | surface pressure |
| TA | DynCore | K | xy | surface air temperature |
| QA | DynCore | 1 | xy | surface specific humidity |
| US | DynCore | m s-1 | xy | surface eastward wind |
| VS | DynCore | m s-1 | xy | surface northward wind |
| SPEED | DynCore | m s-1 | xy | surface wind speed |
| DZ | DynCore | m | xy | surface layer height |
| SLP | DynCore | Pa | xy | sea level pressure |
| H1000 | DynCore | m | xy | height at 1000 mb |
| TROPP_EPV | DynCore | Pa | xy | tropopause pressure based on EPV estimate |
| TROPP_THERMAL | DynCore | Pa | xy | tropopause pressure based on thermal estimate |
| TROPP_BLENDED | DynCore | Pa | xy | tropopause pressure based on blended estimate |
| TROPT | DynCore | K | xy | tropopause temperature using blended TROPP estimate |
| TROPQ | DynCore | kgkg | xy | tropopause specific humidity using blended TROPP estimate |
| PLE0 | DynCore | Pa | xyz | pressure at layer edges before dynamics |
| PLE1 | DynCore | Pa | xyz | pressure at layer edges after dynamics |
| DELP | DynCore | Pa | xyz | pressure thickness |
| DELPTOP | DynCore | Pa | xy | pressure thickness at model top |
| U_AGRID | DynCore | m s-1 | xyz | eastward wind on A-Grid |
| V_AGRID | DynCore | m s-1 | xyz | northward wind on A-Grid |
| U_CGRID | DynCore | m s-1 | xyz | eastward wind on C-Grid |
| V_CGRID | DynCore | m s-1 | xyz | northward wind on C-Grid |
| U_DGRID | DynCore | m s-1 | xyz | eastward wind on native D-Grid |
| V_DGRID | DynCore | m s-1 | xyz | northward wind on native D-Grid |
| TV | DynCore | K | xyz | air virtual temperature |
| THV | DynCore | KPa\$^\kappa\$ | xyz | scaled virtual potential temperature |
| DDELPDTDYN | DynCore | Pa s-1 | xyz | tendency of pressure thickness due to dynamics |
| UKE | DynCore | J m-1 s-1 | xy | eastward flux of atmospheric kinetic energy |
| VKE | DynCore | J m-1 s-1 | xy | northward flux of atmospheric kinetic energy |
| UCPT | DynCore | J m-1 s-1 | xy | eastward flux of atmospheric enthalpy |
| VCPT | DynCore | J m-1 s-1 | xy | northward flux of atmospheric enthalpy |
| UPHI | DynCore | J m-1 s-1 | xy | eastward flux of atmospheric potential energy |
| VPHI | DynCore | J m-1 s-1 | xy | northward flux of atmospheric potential energy |
| UQV | DynCore | kg m-1 s-1 | xy | eastward flux of atmospheric water vapor |
| VQV | DynCore | kg m-1 s-1 | xy | northward flux of atmospheric water vapor |
| UQL | DynCore | kg m-1 s-1 | xy | eastward flux of atmospheric liquid water |
| VQL | DynCore | kg m-1 s-1 | xy | northward flux of atmospheric liquid water |
| UQI | DynCore | kg m-1 s-1 | xy | eastward flux of atmospheric ice |
| VQI | DynCore | kg m-1 s-1 | xy | northward flux of atmospheric ice |
| DKE | DynCore | W m-2 | xy | tendency of atmosphere kinetic energy content due to dynamics |
| DCPT | DynCore | W m-2 | xy | tendency of atmosphere dry energy content due to dynamics |
| DPET | DynCore | W m-2 | xy | tendency of atmosphere topographic potential energy due to dynamics |
| WRKT | DynCore | W m-2 | xy | work done by atmosphere at top |
| DQV | DynCore | kg m-2 s-1 | xy | tendency of atmosphere water vapor content due to dynamics |
| DQL | DynCore | kg m-2 s-1 | xy | tendency of atmosphere liquid water content due to dynamics |
| DQI | DynCore | kg m-2 s-1 | xy | tendency of atmosphere ice content due to dynamics |
| CNV | DynCore | W m-2 | xy | generation of atmosphere kinetic energy content |
| UNKNOWN | DynCore | 1 | xy | UNKNOWN |
| UNKNOWN | DynCore | 1 | xyz | UNKNOWN |
| VORT | DynCore | s-1 | xyz | vorticity at mid layer heights |
| VORT850 | DynCore | s-1 | xy | vorticity at 850 hPa |
| VORT700 | DynCore | s-1 | xy | vorticity at 700 hPa |
| VORT200 | DynCore | s-1 | xy | vorticity at 200 hPa |
| DIVG | DynCore | s-1 | xyz | divergence at mid layer heights |
| DIVG850 | DynCore | s-1 | xy | divergence at 850 hPa |
| DIVG700 | DynCore | s-1 | xy | divergence at 700 hPa |
| DIVG200 | DynCore | s-1 | xy | divergence at 200 hPa |
| U850 | DynCore | m s-1 | xy | eastward wind at 850 hPa |
| U700 | DynCore | m s-1 | xy | eastward wind at 700 hPa |
| U500 | DynCore | m s-1 | xy | eastward wind at 500 hPa |
| U250 | DynCore | m s-1 | xy | eastward wind at 250 hPa |
| U200 | DynCore | m s-1 | xy | eastward wind at 200 hPa |
| UTOP | DynCore | m s-1 | xy | eastward wind at model top |
| V850 | DynCore | m s-1 | xy | northward wind at 850 hPa |
| V700 | DynCore | m s-1 | xy | northward wind at 700 hPa |
| V500 | DynCore | m s-1 | xy | northward wind at 500 hPa |
| V250 | DynCore | m s-1 | xy | northward wind at 250 hPa |
| V200 | DynCore | m s-1 | xy | northward wind at 200 hPa |
| VTOP | DynCore | m s-1 | xy | northward wind at model top |
| T850 | DynCore | K | xy | air temperature at 850 hPa |
| T700 | DynCore | K | xy | air temperature at 700 hPa |
| T500 | DynCore | K | xy | air temperature at 500 hPa |
| T300 | DynCore | K | xy | air temperature at 300 hPa |
| T250 | DynCore | K | xy | air temperature at 250 hPa |
| TTOP | DynCore | K | xy | air temperature at model top |
| Q850 | DynCore | kg kg-1 | xy | specific humidity at 850 hPa |
| Q500 | DynCore | kg kg-1 | xy | specific humidity at 500 hPa |
| Q250 | DynCore | kg kg-1 | xy | specific humidity at 250 hPa |
| Z700 | DynCore | m | xy | geopotential height at 700 hPa |
| Z500 | DynCore | m | xy | geopotential height at 500 hPa |
| Z300 | DynCore | m | xy | geopotential height at 300 hPa |
| H850 | DynCore | m | xy | height at 850 hPa |
| H700 | DynCore | m | xy | height at 700 hPa |
| H500 | DynCore | m | xy | height at 500 hPa |
| H300 | DynCore | m | xy | height at 300 hPa |
| H250 | DynCore | m | xy | height at 250 hPa |
| OMEGA850 | DynCore | Pa s-1 | xy | omega at 850 hPa |
| OMEGA500 | DynCore | Pa s-1 | xy | omega at 500 hPa |
| OMEGA200 | DynCore | Pa s-1 | xy | omega at 200 hPa |
| OMEGA10 | DynCore | Pa s-1 | xy | omega at 10 hPa |
| W850 | DynCore | m s-1 | xy | w at 850 hPa |
| W500 | DynCore | m s-1 | xy | w at 500 hPa |
| W200 | DynCore | m s-1 | xy | w at 200 hPa |
| W10 | DynCore | m s-1 | xy | w at 10 hPa |
| U50M | DynCore | m s-1 | xy | eastward wind at 50 meters |
| V50M | DynCore | m s-1 | xy | northward wind at 50 meters |
| DXC | DynCore | m | xy | cgrid delta x |
| DYC | DynCore | m | xy | cgrid delta y |
| AREA | DynCore | m+2 | xy | agrid cell area |
| PT | DynCore | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | DynCore | Pa | xyz | air pressure |
| LONS | DynCore | radians | xy | Center longitudes |
| LATS | DynCore | radians | xy | Center latitudes |
| DYNTIMER | DynCore | seconds | xy | timer in the dynamics |
| COMMTIMER | DynCore | seconds | xy | communication timer in the dynamics |
| PID | DynCore |  | xy | process id |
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
| DOXDTDYN | FVdycore | kg kg-1 s-1 | xyz | tendency of ozone due to dynamics |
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
| AODANA | GAAS | 1 | xy | Aerosol Optical Depth Analysis |
| AODINC | GAAS | 1 | xy | Aerosol Optical Depth Analysis Increment |
| DUANA | GAAS | kgkg | xyz | Dust Mixing Ratio Analysis |
| SSANA | GAAS | kgkg | xyz | Sea-salt Mixing Ratio Analysis |
| SUANA | GAAS | kgkg | xyz | Sulfate Mixing Ratio Analysis |
| BCANA | GAAS | kgkg | xyz | Black Carbon Mixing Ratio Analysis |
| OCANA | GAAS | kgkg | xyz | Organic Carbon Mixing Ratio Analysis |
| DUINC | GAAS | kgkg | xyz | Dust Mixing Ratio Analysis Increments |
| SSINC | GAAS | kgkg | xyz | Sea-salt Mixing Ratio Analysis Increments |
| SUINC | GAAS | kgkg | xyz | Sulfate Mixing Ratio Analysis Increments |
| BCINC | GAAS | kgkg | xyz | Black Carbon Mixing Ratio Analysis Increments |
| OCINC | GAAS | kgkg | xyz | Organic Carbon Mixing Ratio Analysis Increments |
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
| EM_NO | GMICHEM | mol mol-1 s-1 | xyz | nitrous oxide emissions |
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
| AERO | GMIchem | kg kg-1 | xyz | aerosol mass mixing ratios |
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
| AERO | GOCART | kg kg-1 | xyz | aerosol mass mixing ratios |
| AERO_DP | GOCART | kg m-2 s-1 | xy | aerosol deposition |
| TOTEXTTAU | GOCART | 1 | xy | Total Aerosol Extinction AOT \[550 nm\] |
| TOTSCATAU | GOCART | 1 | xy | Total Aerosol Scattering AOT \[550 nm\] |
| TOTEXTT25 | GOCART | 1 | xy | Total Aerosol Exinction AOT \[550 nm\] - PM2.5 |
| TOTSCAT25 | GOCART | 1 | xy | Total Aerosol Scattering AOT \[550 nm\] - PM2.5 |
| TOTEXTTFM | GOCART | 1 | xy | Total Aerosol Exinction AOT \[550 nm\] - PM1.0 |
| TOTSCATFM | GOCART | 1 | xy | Total Aerosol Scattering AOT \[550 nm\] - PM1.0 |
| TOTANGSTR | GOCART | 1 | xy | Total Aerosol Angstrom parameter \[470-870 nm\] |
| MOM_3D_MASK | Gcm |  |  |  |
| T | Gcm |  |  |  |
| S | Gcm |  |  |  |
| U | Gcm |  |  |  |
| V | Gcm |  |  |  |
| Z | Gcm |  |  |  |
| RHO | Gcm |  |  |  |
| SSH | Gcm |  |  |  |
| TX | Gcm |  |  |  |
| TY | Gcm |  |  |  |
| MLD | Gcm |  |  |  |
| PSI | Gcm |  |  |  |
| AICE | Gcm |  |  |  |
| HICE | Gcm |  |  |  |
| CICE_2D_MASK | Gcm |  |  |  |
| CHLOROPHYLL | Gcm |  |  |  |
| NITRATE | Gcm |  |  |  |
| AMMON | Gcm |  |  |  |
| SILICA | Gcm |  |  |  |
| IRON | Gcm |  |  |  |
| AK | Gcm |  |  |  |
| BK | Gcm |  |  |  |
| PS | Gcm |  |  |  |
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
| OLA | Irrad | W m-2 | xy | upwelling longwave flux at toa assuming clear sky and no aerosol |
| FLNS | Irrad | W m-2 | xy | surface net downward longwave flux |
| FLNSNA | Irrad | W m-2 | xy | surface net downward longwave flux and no aerosol |
| FLNSC | Irrad | W m-2 | xy | surface net downward longwave flux assuming clear sky |
| FLNSA | Irrad | W m-2 | xy | surface net downward longwave flux assuming clear sky and no aerosol |
| LWS | Irrad | W m-2 | xy | surface absorbed longwave radiation |
| LWSA | Irrad | W m-2 | xy | surface absorbed longwave radiation and no aerosol |
| LCS | Irrad | W m-2 | xy | surface absorbed longwave radiation assuming clear sky |
| LAS | Irrad | W m-2 | xy | surface absorbed longwave radiation assuming clear sky and no aerosol |
| CLDTMP | Irrad | K | xy | cloud top temperature |
| CLDPRS | Irrad | Pa | xy | cloud top pressure |
| TAUIR | Irrad | W m-2 | xyz | longwave cloud optical thickness at 800 cm-1 |
| CLDTTLW | Irrad | 1 | xy | total cloud area fraction lw |
| CLDHILW | Irrad | 1 | xy | total cloud area fraction lw |
| CLDMDLW | Irrad | 1 | xy | total cloud area fraction lw |
| CLDLOLW | Irrad | 1 | xy | total cloud area fraction lw |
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
| AERO | MAMchem | kg kg-1 | xyz | aerosol mixing ratios |
| AERO_ACI | MAMchem | kg kg-1 | xyz | aerosol cloud interaction |
| AERO_ACI | MAMchem | kg m-2 s-1 | xy | aerosol deposition |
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
| QCTOT | Moist | kg kg-1 | xyz | mass fraction of total cloud water |
| QLTOT | Moist | kg kg-1 | xyz | grid box mass fraction of cloud liquid water |
| QITOT | Moist | kg kg-1 | xyz | grid box mass fraction of cloud ice water |
| QRTOT | Moist | kg kg-1 | xyz | mass fraction of falling rain |
| QSTOT | Moist | kg kg-1 | xyz | mass fraction of falling snow |
| MTRI | Moist | X s-1 | xyz | tracer tendencies due to moist |
| DTHDT | Moist | Pa K s-1 | xyz | pressure weighted potential temperature tendency due to moist |
| DTDTFRIC | Moist | Pa K s-1 | xyz | pressure weighted temperature tendency due to moist friction |
| DQDT | Moist | kg kg-1 s-1 | xyz | specific humidity tendency due to moist |
| DUDT | Moist | m s-2 | xyz | zonal wind tendency due to moist |
| DVDT | Moist | m s-2 | xyz | meridional wind tendency due to moist |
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
| LS_PRCP | Moist | kg m-2 s-1 | xy | nonanvil large scale precipitation |
| AN_PRCP | Moist | kg m-2 s-1 | xy | anvil precipitation |
| CN_PRCP | Moist | kg m-2 s-1 | xy | convective precipitation |
| ER_PRCP | Moist | kg m-2 s-1 | xy | spurious rain from RH cleanup |
| FILLNQV | Moist | kg m-2 s-1 | xy | filling of negative Q |
| PGENTOT | Moist | kg m-2 s-1 | xy | Total column production of precipitation |
| PREVTOT | Moist | kg m-2 s-1 | xy | Total column re-evapsubl of precipitation |
| LS_ARF | Moist | 1 | xy | areal fraction of nonanvil large scale showers |
| AN_ARF | Moist | 1 | xy | areal fraction of anvil showers |
| CN_ARF | Moist | 1 | xy | areal fraction of convective showers |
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
| CAPE | Moist | J m-2 | xy | cape for surface parcel |
| INHB | Moist | 1 | xy | inhibition for surface parcel |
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
| RASTIME | Moist | s | xy | timescale for deep RAS plumes |
| RASPBLQ | Moist | (m+3 s-1)+12 | xy | sqrt of integral KH dz |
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
| RHX | Moist | 1 | xyz | relative humidity after PDF |
| REVSU_CN | Moist | kg kg-1 s-1 | xyz | evap subl of convective precipitation |
| REVSU_LSAN | Moist | kg kg-1 s-1 | xyz | evap subl of non convective precipitation |
| REV_CN | Moist | kg kg-1 s-1 | xyz | evaporation of convective precipitation |
| REV_AN | Moist | kg kg-1 s-1 | xyz | evaporation of anvil precipitation |
| REV_LS | Moist | kg kg-1 s-1 | xyz | evaporation of nonanvil large scale precipitation |
| RSU_CN | Moist | kg kg-1 s-1 | xyz | sublimation of convective precipitation |
| RSU_AN | Moist | kg kg-1 s-1 | xyz | sublimation of anvil precipitation |
| RSU_LS | Moist | kg kg-1 s-1 | xyz | sublimation of nonanvil large scale precipitation |
| ACR_TOT | Moist | kg kg-1 s-1 | xyz | total accretion of precipitation |
| ACRLL_CN | Moist | kg kg-1 s-1 | xyz | liq liq accretion of convective precipitation |
| ACRLL_AN | Moist | kg kg-1 s-1 | xyz | liq liq accretion of anvil precipitation |
| ACRLL_LS | Moist | kg kg-1 s-1 | xyz | liq liq accretion of nonanvil large scale precipitation |
| ACRIL_CN | Moist | kg kg-1 s-1 | xyz | ice liq accretion of convective precipitation |
| ACRIL_AN | Moist | kg kg-1 s-1 | xyz | ice liq accretion of anvil precipitation |
| ACRIL_LS | Moist | kg kg-1 s-1 | xyz | ice liq accretion of nonanvil large scale precipitation |
| PFI_CN | Moist | kg m-2 s-1 | xyz | 3D flux of ice convective precipitation |
| PFI_AN | Moist | kg m-2 s-1 | xyz | 3D flux of ice anvil precipitation |
| PFI_LS | Moist | kg m-2 s-1 | xyz | 3D flux of ice nonanvil large scale precipitation |
| PFI_LSAN | Moist | kg m-2 s-1 | xyz | 3D flux of ice nonconvective precipitation |
| PFL_CN | Moist | kg m-2 s-1 | xyz | 3D flux of liquid convective precipitation |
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
| VFALLSN_AN | Moist | m s-1 | xyz | reevaporation fall velocity of anvil snow |
| VFALLSN_LS | Moist | m s-1 | xyz | reevaporation fall velocity of largescale snow |
| VFALLSN_CN | Moist | m s-1 | xyz | reevaporation fall velocity of convective snow |
| SUBLC | Moist | kg kg-1 s-1 | xyz | sublimation of cloud ice |
| FRZ_TT | Moist | kg kg-1 s-1 | xyz | freezing of cloud condensate |
| FRZ_PP | Moist | kg kg-1 s-1 | xyz | freezing of precip condensate |
| PFRZ | Moist | 1 | xyz | Probability of freezing of aerosol part |
| PDFLZ | Moist | kg m-2 s-1 | xy | statistical source of cloud water |
| PDFIZ | Moist | kg m-2 s-1 | xy | statistical source of cloud ice |
| CNVRNZ | Moist | kg m-2 s-1 | xy | convective production of rain water |
| CNVLZ | Moist | kg m-2 s-1 | xy | convective source of cloud water |
| CNVIZ | Moist | kg m-2 s-1 | xy | convective source of cloud ice |
| EVPCZ | Moist | kg m-2 s-1 | xy | evaporation loss of cloud water |
| SUBCZ | Moist | kg m-2 s-1 | xy | sumblimation loss of cloud ice |
| EVPPZ | Moist | kg m-2 s-1 | xy | evaporation loss of precip water |
| SUBPZ | Moist | kg m-2 s-1 | xy | sumblimation loss of precip ice |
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
| DTDT_micro | Moist | K s-1 | xyz | T tendency due to microphysics |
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
| NHET_DHF | Moist | m-3 | xyz | Deliquesced IN |
| DUST_IMM | Moist | m-3 | xyz | Immersion IN from dust |
| DUST_DEP | Moist | m-3 | xyz | deposition IN from dust |
| DUST_DHF | Moist | m-3 | xyz | DHF IN from dust |
| SCF | Moist | 1 | xyz | Supercooled cloud fraction |
| SCF_ALL | Moist | 1 | xyz | Supercooled cloud fraction including snow and rain |
| SIGW_GW | Moist | m2 s-2 | xyz | Subgrid Scale vertical velocity variance from GW |
| SIGW_CNV | Moist | m2 s-2 | xyz | Subgrid Scale vertical velocity variance from convection |
| SIGW_TURB | Moist | m2 s-2 | xyz | Subgrid Scale vertical velocity variance from turbulence |
| SIGW_RC | Moist | m s-1 | xyz | Mean subgrid Scale vertical velocity from rad cooling |
| CNV_FICE | Moist | 1 | xyz | Ice fraction in convective tower |
| CNV_NDROP | Moist | m-3 | xyz | Droplet number conc. in conv. detrainment |
| CNV_NICE | Moist | m-3 | xyz | Ice crystal number conc. in conv. detrainment |
| RHCmicro | Moist | 1 | xyz | Corrected RHc after micro |
| CCNCOLUMN | Moist | m-2 | xy | Vertically integrated CCN at 1% ssat |
| NDCOLUMN | Moist | m-2 | xy | Vertically integrated NCPL |
| NCCOLUMN | Moist | m-2 | xy | Vertically integrated NCPI |
| DZOVER | Moist | m | xyz | Overshooting height |
| NONDUST_IMM | Moist | m-3 | xyz | Nondust Immersion IN |
| NONDUST_DEP | Moist | m-3 | xyz | Nondust deposition IN |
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
| LWC | Moist | kg m-3 | xyz | liquid water content |
| IWC | Moist | kg m-3 | xyz | ice water content |
| CIRRUS_FREQ_HOM | Moist | 1 | xyz | Frequency of homogeneous freezing in cirrus |
| CIRRUS_FREQ_HET | Moist | 1 | xyz | Frequency of heterogeneous freezing in cirrus |
| LS_ICEDEP | Moist | 1 | xyz | Large scale ice deposition rate |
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
| OCSMASS | OC | kg m-3 | xy | Organic Carbon Surface Mass Concentration ENSEMBLE |
| OCCMASS | OC | kg m-2 | xy | Organic Carbon Column Mass Density ENSEMBLE |
| OCEXTTAU | OC | 1 | xy | Organic Carbon Extinction AOT \[550 nm\] ENSEMBLE |
| OCSCATAU | OC | 1 | xy | Organic Carbon Scattering AOT \[550 nm\] ENSEMBLE |
| OCANGSTR | OC | 1 | xy | Organic Carbon Angstrom parameter \[470-870 nm\] ENSEMBLE |
| OCFLUXU | OC | kg m-1 s-1 | xy | Organic Carbon column u-wind mass flux ENSEMBLE |
| OCFLUXV | OC | kg m-1 s-1 | xy | Organic Carbon column v-wind mass flux ENSEMBLE |
| TURB | Oceanbiogeochem | m-1 | xy | water turbidity |
| UW | Ogcm | m s-1 | tile | zonal velocity of surface water |
| VW | Ogcm | m s-1 | tile | meridional velocity of surface water |
| UI | Ogcm | m s-1 | tile | zonal velocity of surface seaice |
| VI | Ogcm | m s-1 | tile | meridional velocity of surface seaice |
| TILELONS | Ogcm | degrees | tile | longitude |
| TILELATS | Ogcm | degrees | tile | latitude |
| KPAR | Ogcm | m-1 | tile | PAR extinction coefficient |
| TS_FOUND | Ogcm | K | tile | foundation temperature for interface layer |
| FRACICE | Ogcm | 1 | tile | fractional cover of seaice |
| TAUXIBOT | Ogcm | N m-2 | tile | eastward stress at base of ice |
| TAUYIBOT | Ogcm | N m-2 | tile | northward stress at base of ice |
| MOM_3D_MASK | Ogcm | N m-2 | tile | northward stress at base of ice |
| T | Ogcm | N m-2 | tile | northward stress at base of ice |
| S | Ogcm | N m-2 | tile | northward stress at base of ice |
| U | Ogcm | N m-2 | tile | northward stress at base of ice |
| V | Ogcm | N m-2 | tile | northward stress at base of ice |
| Z | Ogcm | N m-2 | tile | northward stress at base of ice |
| RHO | Ogcm | N m-2 | tile | northward stress at base of ice |
| SSH | Ogcm | N m-2 | tile | northward stress at base of ice |
| TX | Ogcm | N m-2 | tile | northward stress at base of ice |
| TY | Ogcm | N m-2 | tile | northward stress at base of ice |
| MLD | Ogcm | N m-2 | tile | northward stress at base of ice |
| PSI | Ogcm | N m-2 | tile | northward stress at base of ice |
| AICE | Ogcm | N m-2 | tile | northward stress at base of ice |
| HICE | Ogcm | N m-2 | tile | northward stress at base of ice |
| CICE_2D_MASK | Ogcm | N m-2 | tile | northward stress at base of ice |
| SWHEAT | Orad | W m-2 | xyz | solar heating rate |
| KPAR | Orad | m-1 | xy | PAR extinction coefficient |
| PENUVR | Orad | W m-2 | xy | net downward penetrating direct UV flux |
| PENPAR | Orad | W m-2 | xy | net downward penetrating direct PAR flux |
| PENUVF | Orad | W m-2 | xy | net downward penetrating diffuse UV flux |
| PENPAF | Orad | W m-2 | xy | net downward penetrating diffuse PAR flux |
| FROCEAN | Orad | 1 | xy | ocean fraction of grid cell |
| H | Orad | dyn-m | xyz | Layer mass |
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
| OXIT | Physics | kg kg-1 s-1 | xyz | tendency of odd oxygen due to turbulence |
| OXIM | Physics | kg kg-1 s-1 | xyz | tendency of odd oxygen due to moist processes |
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
| O3PPMV | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| OX | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| Q | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| QCTOT | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| U10M | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| V10M | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| U10N | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| V10N | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| SNOMAS | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| WET1 | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| TSOIL1 | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| LWI | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| TS | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| FRLAND | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| FRLANDICE | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| FRLAKE | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| FROCEAN | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| FRACI | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
| Z0 | Physics | kg m-2 s-1 | xyz | tendency of cloud ice due to mass scaling |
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
| SSMASS | SS | kg kg-1 | xyz | Sea Salt Mass Mixing Ratio |
| SSMASS25 | SS | kg kg-1 | xyz | Sea Salt Mass Mixing Ratio - PM 2.5 |
| SSCONC | SS | kg m-3 | xyz | Sea Salt Mass Concentration |
| SSEXTCOEF | SS | m-1 | xyz | Sea Salt Extinction Coefficient \[550 nm\] |
| SSSCACOEF | SS | m-1 | xyz | Sea Salt Scattering Coefficient \[550 nm\] |
| SSEM001 | SS | kg m-2 s-1 | xy | Sea Salt Emission Bin 001 |
| SSEM002 | SS | kg m-2 s-1 | xy | Sea Salt Emission Bin 002 |
| SSEM003 | SS | kg m-2 s-1 | xy | Sea Salt Emission Bin 003 |
| SSEM004 | SS | kg m-2 s-1 | xy | Sea Salt Emission Bin 004 |
| SSEM005 | SS | kg m-2 s-1 | xy | Sea Salt Emission Bin 005 |
| SSSD001 | SS | kg m-2 s-1 | xy | Sea Salt Sedimentation Bin 001 |
| SSSD002 | SS | kg m-2 s-1 | xy | Sea Salt Sedimentation Bin 002 |
| SSSD003 | SS | kg m-2 s-1 | xy | Sea Salt Sedimentation Bin 003 |
| SSSD004 | SS | kg m-2 s-1 | xy | Sea Salt Sedimentation Bin 004 |
| SSSD005 | SS | kg m-2 s-1 | xy | Sea Salt Sedimentation Bin 005 |
| SSDP001 | SS | kg m-2 s-1 | xy | Sea Salt Dry Deposition Bin 001 |
| SSDP002 | SS | kg m-2 s-1 | xy | Sea Salt Dry Deposition Bin 002 |
| SSDP003 | SS | kg m-2 s-1 | xy | Sea Salt Dry Deposition Bin 003 |
| SSDP004 | SS | kg m-2 s-1 | xy | Sea Salt Dry Deposition Bin 004 |
| SSDP005 | SS | kg m-2 s-1 | xy | Sea Salt Dry Deposition Bin 005 |
| SSWT001 | SS | kg m-2 s-1 | xy | Sea Salt Wet Deposition Bin 001 |
| SSWT002 | SS | kg m-2 s-1 | xy | Sea Salt Wet Deposition Bin 002 |
| SSWT003 | SS | kg m-2 s-1 | xy | Sea Salt Wet Deposition Bin 003 |
| SSWT004 | SS | kg m-2 s-1 | xy | Sea Salt Wet Deposition Bin 004 |
| SSWT005 | SS | kg m-2 s-1 | xy | Sea Salt Wet Deposition Bin 005 |
| SSSV001 | SS | kg m-2 s-1 | xy | Sea Salt Convective Scavenging Bin 001 |
| SSSV002 | SS | kg m-2 s-1 | xy | Sea Salt Convective Scavenging Bin 002 |
| SSSV003 | SS | kg m-2 s-1 | xy | Sea Salt Convective Scavenging Bin 003 |
| SSSV004 | SS | kg m-2 s-1 | xy | Sea Salt Convective Scavenging Bin 004 |
| SSSV005 | SS | kg m-2 s-1 | xy | Sea Salt Convective Scavenging Bin 005 |
| SSSMASS | SS | kg m-3 | xy | Sea Salt Surface Mass Concentration |
| SSCMASS | SS | kg m-2 | xy | Sea Salt Column Mass Density |
| SSEXTTAU | SS | 1 | xy | Sea Salt Extinction AOT \[550 nm\] |
| SSSCATAU | SS | 1 | xy | Sea Salt Scattering AOT \[550 nm\] |
| SSSMASS25 | SS | kg m-3 | xy | Sea Salt Surface Mass Concentration - PM 2.5 |
| SSCMASS25 | SS | kg m-2 | xy | Sea Salt Column Mass Density - PM 2.5 |
| SSEXTT25 | SS | 1 | xy | Sea Salt Extinction AOT \[550 nm\] - PM 2.5 |
| SSSCAT25 | SS | 1 | xy | Sea Salt Scattering AOT \[550 nm\] - PM 2.5 |
| SSAERIDX | SS | 1 | xy | Sea Salt TOMS UV Aerosol Index |
| SSEXTTFM | SS | 1 | xy | Sea Salt Extinction AOT \[550 nm\] - PM 1.0 um |
| SSSCATFM | SS | 1 | xy | Sea Salt Scattering AOT \[550 nm\] - PM 1.0 um |
| SSANGSTR | SS | 1 | xy | Sea Salt Angstrom parameter \[470-870 nm\] |
| SSFLUXU | SS | kg m-1 s-1 | xy | Sea Salt column u-wind mass flux |
| SSFLUXV | SS | kg m-1 s-1 | xy | Sea Salt column v-wind mass flux |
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
| PSO4G | SU | kg m-2 s-1 | xyz | SO4 Prod from SO2 oxidation ENSEMBLE |
| PSO4WET | SU | kg m-2 s-1 | xyz | SO4 Prod from wet SO2 oxidation ENSEMBLE |
| PSO4AQ | SU | kg m-2 s-1 | xyz | SO4 Prod from aqueous SO2 oxidation ENSEMBLE |
| SUPSO2 | SU | kg m-2 s-1 | xy | SO2 Prod from DMS Oxidation \[column\] ENSEMBLE |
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
| SUCONC | SU | kg m-3 | xyz | SO4 Aerosol Mass Concentration ENSEMBLE |
| SUEXTCOEF | SU | m-1 | xyz | SO4 Extinction Coefficient \[550 nm\] ENSEMBLE |
| SUSCACOEF | SU | m-1 | xyz | SO4 Scattering Coefficient \[550 nm\] ENSEMBLE |
| SUANGSTR | SU | 1 | xy | SO4 Angstrom parameter \[470-870 nm\] ENSEMBLE |
| SUFLUXU | SU | kg m-1 s-1 | xy | SO4 column u-wind mass flux ENSEMBLE |
| SUFLUXV | SU | kg m-1 s-1 | xy | SO4 column v-wind mass flux ENSEMBLE |
| SO4MASS | SU | kg kg-1 | xyz | SO4 Aerosol Mass Mixing Ratio ENSEMBLE |
| SUEXTTAU | SU | 1 | xy | SO4 Extinction AOT \[550 nm\] ENSEMBLE |
| SUSCATAU | SU | 1 | xy | SO4 Scattering AOT \[550 nm\] ENSEMBLE |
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
| PSO4Gvolc | SU | kg m-2 s-1 | xyz | SO4 Prod from SO2 oxidation (Volcanic) |
| PSO4WETvolc | SU | kg m-2 s-1 | xyz | SO4 Prod from wet SO2 oxidation (Volcanic) |
| PSO4AQvolc | SU | kg m-2 s-1 | xyz | SO4 Prod from aqueous SO2 oxidation (Volcanic) |
| SUPSO2volc | SU | kg m-2 s-1 | xy | SO2 Prod from DMS Oxidation \[column\] (Volcanic) |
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
| SUCONCvolc | SU | kg m-3 | xyz | SO4 Aerosol Mass Concentration (Volcanic) |
| SUEXTCOEFvolc | SU | m-1 | xyz | SO4 Extinction Coefficient \[550 nm\] (Volcanic) |
| SUSCACOEFvolc | SU | m-1 | xyz | SO4 Scattering Coefficient \[550 nm\] (Volcanic) |
| SUANGSTRvolc | SU | 1 | xy | SO4 Angstrom parameter \[470-870 nm\] (Volcanic) |
| SUFLUXUvolc | SU | kg m-1 s-1 | xy | SO4 column u-wind mass flux (Volcanic) |
| SUFLUXVvolc | SU | kg m-1 s-1 | xy | SO4 column v-wind mass flux (Volcanic) |
| SO4MASSvolc | SU | kg kg-1 | xyz | SO4 Aerosol Mass Mixing Ratio (Volcanic) |
| SUEXTTAUvolc | SU | 1 | xy | SO4 Extinction AOT \[550 nm\] (Volcanic) |
| SUSCATAUvolc | SU | 1 | xy | SO4 Scattering AOT \[550 nm\] (Volcanic) |
| EMIS | Saltwater | 1 | tile | surface emissivity |
| ALBVR | Saltwater | 1 | tile | surface albedo for visible beam |
| ALBVF | Saltwater | 1 | tile | surface albedo for visible diffuse |
| ALBNR | Saltwater | 1 | tile | surface albedo for near infrared beam |
| ALBNF | Saltwater | 1 | tile | surface albedo for near infrared diffuse |
| EVAPOUT | Saltwater | kg m-2 s-1 | tile | evaporation |
| SUBLIM | Saltwater | kg m-2 s-1 | tile | sublimation |
| SNOWOCN | Saltwater | kg m-2 s-1 | tile | ocean snowfall |
| RAINOCN | Saltwater | kg m-2 s-1 | tile | ocean rainfall |
| SHOUT | Saltwater | W m-2 | tile | upward sensible heat flux |
| SHWTR | Saltwater | W m-2 | tile | open water upward sensible heat flux |
| SHICE | Saltwater | W m-2 | tile | sea ice upward sensible heat flux |
| HLWUP | Saltwater | W m-2 | tile | surface outgoing longwave flux |
| LWNDWTR | Saltwater | W m-2 | tile | open water net downward longwave flux |
| LWNDICE | Saltwater | W m-2 | tile | sea ice net downward longwave flux |
| LWNDSRF | Saltwater | W m-2 | tile | surface net downward longwave flux |
| SWNDSRF | Saltwater | W m-2 | tile | surface net downward shortwave flux |
| SWNDWTR | Saltwater | W m-2 | tile | open water net downward shortwave flux |
| SWNDICE | Saltwater | W m-2 | tile | sea ice net downward shortwave flux |
| HLATN | Saltwater | W m-2 | tile | total latent energy flux |
| HLATWTR | Saltwater | W m-2 | tile | open water latent energy flux |
| HLATICE | Saltwater | W m-2 | tile | sea ice latent energy flux |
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
| PS | Saltwater | Pa | tile | surface pressure |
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
| TAUXW | Saltwater | N m-2 | tile | eastward stress over water |
| TAUYW | Saltwater | N m-2 | tile | northward stress over water |
| TAUXI | Saltwater | N m-2 | tile | eastward stress over ice |
| TAUYI | Saltwater | N m-2 | tile | northward stress over ice |
| TAUXO | Saltwater | N m-2 | tile | eastward stress on ocean |
| TAUYO | Saltwater | N m-2 | tile | northward stress on ocean |
| OUSTAR3 | Saltwater | m+3 s-3 | tile | ocean ustar cubed |
| PENUVF | Saltwater | W m-2 | tile | downwelling uvr diffuse flux at skin base |
| PENUVR | Saltwater | W m-2 | tile | downwelling uvr direct flux at skin base |
| PENPAF | Saltwater | W m-2 | tile | downwelling par diffuse flux at skin base |
| PENPAR | Saltwater | W m-2 | tile | downwelling par direct flux at skin base |
| DCOOL | Saltwater | m | tile | depth of cool layer |
| DWARM | Saltwater | m | tile | depth at base of warm layer |
| TDROP | Saltwater | K | tile | temperature drop across cool layer |
| QCOOL | Saltwater | W m-2 | tile | net heating in cool layer |
| QWARM | Saltwater | W m-2 | tile | net heating in warm layer |
| SWCOOL | Saltwater | W m-2 | tile | solar heating in cool layer |
| SWWARM | Saltwater | W m-2 | tile | solar heating in warm layer |
| PHIW | Saltwater | 1 | tile | Similarity function in warm layer |
| LANGM | Saltwater | 1 | tile | Langmuir number |
| USTARW | Saltwater | m s-1 | tile | ustar over water |
| TBAR | Saltwater | K | tile | mean temperature of interface layer |
| LCOOL | Saltwater | 1 | tile | Saunders parameter |
| BCOOL | Saltwater | m+2 s-3 | tile | bouyancy generation in cool layer |
| TDEL | Saltwater | K | tile | temperature at base of cool layer |
| TS_FOUND | Saltwater | K | tile | foundation temperature for interface layer |
| TAUTW | Saltwater | s | tile | relaxation time of TW to TS FOUND |
| ZETA_W | Saltwater | 1 | tile | Stability parameter in Warm Layer |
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
| HCFCFLX | StratChem | kg s-1 | xy | derived HCFC surface flux |
| CCL4FLX | StratChem | kg s-1 | xy | derived CCl4 surface flux |
| MCFFLX | StratChem | kg s-1 | xy | derived CH3CCl3 surface flux |
| CH3CLFLX | StratChem | kg s-1 | xy | derived CH3Cl surface flux |
| CH3BRFLX | StratChem | kg s-1 | xy | derived CH3Br surface flux |
| H1224FLX | StratChem | kg s-1 | xy | derived H1224 surface flux |
| H1301FLX | StratChem | kg s-1 | xy | derived H1301 surface flux |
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
| HCFC_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HCFC |
| HCFC22_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change HCFC22 |
| CCL4_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CCL4 |
| CH3CCL3_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CH3CCL3 |
| CH3CL_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CH3CL |
| CH3BR_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change CH3BR |
| H1301_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change H1301 |
| H12_24_SCTEND | StratChem | mol mol-1 s-1 | xyz | chemical rate of change H12 24 |
| AOADAYS_SCTEND | StratChem | days s-1 | xyz | chemical rate of change AOADAYS |
| U | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
| V | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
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
| PS | Superdyn | Pa K s-1 | xyz | delta-p weighted temperature tendency |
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
| WCSF | Surface | m-3 m-3 | xy | water surface layer |
| WCRZ | Surface | m-3 m-3 | xy | water root zone |
| WCPR | Surface | m-3 m-3 | xy | water profile |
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
| DISCHARGE_IN | Surface | kg m-2 s-1 | xy | river discharge at ocean points |
| DISCHARGE_OUT | Surface | kg m-2 s-1 | xy | river discharge at ocean points |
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
| ZPBLRI | Turbulence | m | xy | planetary boundary layer height rich 0 |
| ZPBLRI2 | Turbulence | m | xy | planetary boundary layer height rich 02 |
| ZPBLTHV | Turbulence | m | xy | planetary boundary layer height thetav |
| KPBL | Turbulence | 1 | xy | pbltop level |
| SAFDIFFUSE | Turbulence | K | xyz | dry static energy after diffuse |
| SAFUPDATE | Turbulence | K | xyz | dry static energy after update |
| LAI | Vegdyn | 1 | tile | leaf area index |
| GRN | Vegdyn | 1 | tile | greeness fraction |
| Z2CH | Vegdyn | m | tile | canopy height |
| ROOTL | Vegdyn | m+2 | tile | root length density |
| DUDT | mkiau | m s-1 | xyz | eastward wind analysis increment |
| DVDT | mkiau | m s-1 | xyz | northward wind analysis increment |
| DTDT | mkiau | K | xyz | temperature analysis increment |
| DPEDT | mkiau | Pa | xyz | edge pressure analysis increment |
| DQVDT | mkiau | kg kg-1 | xyz | specific humidity analysis increment |
| DO3DT | mkiau | ppmv | xyz | ozone analysis increment |
| DTSDT | mkiau | K | xy | skin temparature increment |
| DUWINDFIX | mkiau | m s-1 | xyz | eastward windfix increment |
| DVWINDFIX | mkiau | m s-1 | xyz | northward windfix increment |
| PLEBKG | mkiau | Pa | xyz | air pressure of background |
| TBKG | mkiau | K | xyz | air temperature of background |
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

### Internal States (489)

| Name | Component | Units | Dim | Long name |
|----|----|----|----|----|
| DMS | AChem | mol mol-1 | xyz | Dimethyl sulfide (DMS gas) |
| MSA | AChem | mol mol-1 | xyz | Methanesulfonic acid (MSA gas) |
| SO2 | AChem | mol mol-1 | xyz | Sulfur dioxide (SO2 gas) |
| H2SO4 | AChem | mol mol-1 | xyz | Sulfuric acid (H2SO4 gas) |
| NH3 | AChem | mol mol-1 | xyz | Ammonia (NH3 gas) |
| SOAG | AChem | mol mol-1 | xyz | Secondary Organic Aerosols (SOA gas) |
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
| CHEM_TRACERS | Chem | X |  | chemistry friendly tracers |
| U_DGRID | DFI | m s-1 | xyz | eastward wind |
| V_DGRID | DFI | m s-1 | xyz | northward wind |
| PT | DFI | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | DFI | Pa | xyz | air pressure |
| Q | DFI | kg kg^\${-1}\$ | xyz | specific humidity |
| OX | DFI | ppmv | xyz | molecular oxigen |
| PREF | DatmoDyn | Pa | z | reference air pressure |
| PLE | DatmoDyn | Pascals | xyz | Pressure at the edges |
| T | DatmoDyn | K | xyz | air temperature |
| U | DatmoDyn | ms | xyz | Zonal wind |
| V | DatmoDyn | ms | xyz | meridional wind |
| OM | DatmoDyn | Pas | xyz | pressure velocity |
| AK | DynCore | Pa | z | hybrid sigma pressure a |
| BK | DynCore | 1 | z | hybrid sigma pressure b |
| U | DynCore | m s-1 | xyz | eastward wind |
| V | DynCore | m s-1 | xyz | northward wind |
| PT | DynCore | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | DynCore | Pa | xyz | air pressure |
| PKZ | DynCore | Pa\$^\kappa\$ | xyz | pressure to kappa |
| DZ | DynCore | m | xyz | height thickness |
| W | DynCore | m s-1 | xyz | vertical velocity |
| AK | FVdycore | Pa | z | hybrid sigma pressure a |
| BK | FVdycore | 1 | z | hybrid sigma pressure b |
| U | FVdycore | m s-1 | xyz | eastward wind |
| V | FVdycore | m s-1 | xyz | northward wind |
| PT | FVdycore | K Pa\$^{-\kappa}\$ | xyz | scaled potential temperature |
| PE | FVdycore | Pa | xyz | air pressure |
| PKZ | FVdycore | Pa\$^\kappa\$ | xyz | pressure to kappa |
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
| N2 | GMICHEM | m^-3 | xyz | Molecular nitrogen |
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
| GCO3 | GMICHEM | mol mol-1 | xyz | Hydroxy peroxyacetyl radical (C2H3O4) |
| GLYC | GMICHEM | mol mol-1 | xyz | Glycoaldehyde (Hydroxyacetaldehyde C2H4O2) |
| GLYX | GMICHEM | mol mol-1 | xyz | Glyoxal (2CHO) |
| GP | GMICHEM | mol mol-1 | xyz | Peroxide (C2H4O4) from GCO3 |
| GPAN | GMICHEM | mol mol-1 | xyz | Peroxyacylnitrate (C2H3O6) |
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
| MVN2 | GMICHEM | mol mol-1 | xyz | C4H6O4N |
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
| ACET | GMICHEM | mol mol-1 | xyz | Acetone |
| O2 | GMICHEM | m^-3 | xyz | Molecular oxygen |
| NUMDENS | GMICHEM | m^-3 | xyz | Total number density |
| T2M15d | GMICHEM | K | xyz | Daily averages of T2M |
| UNKNOWN | GMIchem | UNKNOWN | xyz | UNKNOWN |
| UNKNOWN | GMIchem | UNKNOWN | xyz | UNKNOWN |
| UNKNOWN | GOCART | r%vunits(n) | xyz | r%vtitle(n) |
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
| SFCEM | Irrad | W m-2 | xy | longwave flux emitted from surface |
| TS | Irrad | K | xy | surface temperature |
| FLXA | Irrad | W m-2 | xyz | net downward longwave flux in air and no aerosol |
| FLXAD | Irrad | W m-2 | xyz | downward longwave flux in air and no aerosol |
| FLXAU | Irrad | W m-2 | xyz | upward longwave flux in air and no aerosol |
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
| QW | Moist | kg kg-1 | xyz | mass fraction of wet air |
| KPAR_PREV | Orad | m-1 | xy | KPAR previous |
| KPAR_NEXT | Orad | m-1 | xy | KPAR next |
| OX | PChem | mol mol-1 | xyz | odd oxygen volume mixing ratio |
| N2O | PChem | mol mol-1 | xyz | nitrous oxide volume mixing ratio |
| CFC11 | PChem | mol mol-1 | xyz | CFC11 (CCl3F) volume mixing ratio |
| CFC12 | PChem | mol mol-1 | xyz | CFC12 (CCl2F2) volume mixing ratio |
| HCFC22 | PChem | mol mol-1 | xyz | HCFC22 (CHClF2) volume mixing ratio |
| CH4 | PChem | mol mol-1 | xyz | methane volume mixing ratio |
| AOA | PChem | days | xyz | age of air |
| HSKINW | Saltwater | kg m-2 | tile | water skin layer mass |
| TSKINW | Saltwater | K | tile | water skin temperature |
| SSKINW | Saltwater | psu | tile | water skin salinity |
| HSKINI | Saltwater | kg m-2 | tile | ice skin layer mass |
| TSKINI | Saltwater | K | tile | ice skin temperature |
| SSKINI | Saltwater | psu | tile | ice skin salinity |
| QS | Saltwater | kg kg-1 | tile2 | surface specific humidity |
| CH | Saltwater | kg m-2 s-1 | tile2 | surface heat exchange coefficient |
| CM | Saltwater | kg m-2 s-1 | tile2 | surface momentum exchange coefficient |
| CQ | Saltwater | kg m-2 s-1 | tile2 | surface moisture exchange coefficient |
| Z0 | Saltwater | m | tile2 | aerodynamic roughness |
| WW | Saltwater | m+2 s-2 | tile2 | vertical velocity scale squared |
| TWMTS | Saltwater | K | tile | departure of skin temperature from mean interface temperature |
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
| HCFC | StratChem | mol mol-1 | xyz | HCFC |
| HCFC22 | StratChem | mol mol-1 | xyz | HCFC-22 (CHClF2) |
| CCL4 | StratChem | mol mol-1 | xyz | carbon tetrachloride |
| CH3CCL3 | StratChem | mol mol-1 | xyz | methyl chloroform |
| CH3CL | StratChem | mol mol-1 | xyz | methyl chloride |
| CH3BR | StratChem | mol mol-1 | xyz | methyl bromide |
| H1301 | StratChem | mol mol-1 | xyz | halon 1301 (CBrF3) |
| H12_24 | StratChem | mol mol-1 | xyz | halon 12 24 |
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
| ITY | Vegdyn | 1 | tile | vegetation type |

List of GEOS-5 \[IN\] State variables
