---
title: Configuration for GEOS-5.12 Nature Run (Non-hydrostatic, 7km)
last_updated: 2014-02-06T22:27:13+00:00
---
This is a working document defining the main attributes of the GEOS-5 system used for the 2014 GEOS-5.12 Nature Run (Non-hydostatic 7 km Global Mesoscale Simulation)

## To Do List

- sanitize D-AQ page
- prepare template
- update model info
- update emissions

## Recent System Configuration Updates

- **6 February 2014**: created this wikipage based on the DISCOVER-AQ wikipage.

## The Baseline System

The starting point for this configuration is the GEOS-5 Atmospheric General Circulation Model (GEOS-5 AGCM) part of the GEOS-5.12 Data Assimilation System.

This system is complemented by the GEOS-5 Aerosol/Chemistry (AeroChem) components including

- Global CO and CO2 tracers
- GOCART aerosols:
  - Dust: 5 bins
  - Sea-salt: 5 bins
  - Organic carbon: hydrophobic and hydrophilic tracers
  - Black carbon: hydrophobic and hydrophilic tracers
  - Sulfates: SO2, SO4, Dimethylsulphide (DMS) and Methanesulphonic acid (MSA)

Advection, diffusion, and convective transport of the above tracers are performed on-line within the GEOS-5 AGCM.

## GEOS-5 Customization for GEOS-5.12 Nature Run

The baseline GEOS-5 system will include the following new features in support of DISCOVER-AQ:

- The [GEOS-5.7.2 File Specification](http://gmao.gsfc.nasa.gov/products/documents/GEOS-5%207%202_File_Specification_17June2011_Final.pdf) document describes the data products being generated
- A real-time data delivery system consisting of
  - OPeNDAP server
  - Anonymous FTP
  - Download tool
- On-line visualization system tailored for DISCOVER-AQ
  - WMS viewer (SIVO)
  - Visualization of [*Chemical Weather*](http://acdb-ext.gsfc.nasa.gov/People/Colarco/Mission_Support/) (Code 613.3)
  - [Envirograms for target locations](http://gmao.gsfc.nasa.gov/products/nwp/systems/fp/envirogram/)

## Chemical Boundary Condition Datasets

### CO Sources

CO emissions from **fossil fuels** are from a merge of several inventories. The emission files have been merged by Bryan Duncan using code and inventories provided by Bob Yantosca at Harvard University:

- Global emissions:
  - Fossil fuel: 371.230 Tg
  - Bio-fuel: 165.776 Tg
- EDGAR (2000) is the base global emissions for CO
- **Note**:: Base emissions are overwritten in regional areas with

`             + EPA/NEI99     over continental USA (1999)`  
`             + EMEP          over Europe (??)`  
`             + BRAVO         over Northern Mexico (??)`  
`             + David Streets over SE Asia & China (2000)`  
`             + David Streets over China only (2001)`

- no diurnal variation
- seasonal variation (+/- 10%) applied to N. America and Europe \>36 N as described in Duncan et al. (2007),except for China as Streets provides monthly emissions"

**CO biofuel** emissions are from Yevich et al.\[2003, Global Biogeochemical Cycles, 17 (4), 1095, <doi:10.1029/2002GB001952>\]. To account for production of CO from co-emitted NMHC we apply scale factors to the direct emission sources from fossil fuels, biofuels, and biomass burning following Duncan et al. \[2007, JGR, 112, D22301, <doi:10.1029/2007JD008459>\]:

` co_ff = 1.20 * co_ff_inventory`  
` co_bf = 1.19 * co_bf_inventory `  
` co_bb = 1.11 * co_bb_inventory. `

**Isoprene** and **terpene** emissions were calculated by the GMI combo model based on Guenther et al. \[1995, JGR, 100 (D5), 8,873-8,892\]\], using GEOS-4 meteorological fields; the estimation of the production of CO from **biogenic NMHC** is described in Duncan et al. \[2007\]. A given CO source from the oxidation of biogenic methanol was distributed according to the emission of isoprene as described in Duncan et al. \[2007\]. CO produced from **methane oxidation** is accounted for by using the monthly CH4 fields and assuming a CO yield of 1. The **monthly CH4** fields are based on the data from the NOAA GMD sites and distributed as a function of latitude \[Bian et al., 2007\].

- [Fossil Fuel](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/co_fossilfuel.x360_y181_t12.2001)
- [Biofuel](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/co_biofuel.x360_y181_t12.2001)
- [Isoprene Emissions](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/co_biogenic.x288_y181_t12.2006.emcoisop)
- [Methanol Emissions](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/o_biogenic.x288_y181_t12.2006.emconvoc)
- [Terpene Emissions](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/co_biogenic.x288_y181_t12.2006.emcoterp)
- [Methane (sfc)](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/gmi_oh_ch4_h2o2_no3.x144_y91_z72_t12.2006.ch4)
- [Methane (zonal average)](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/gmi_oh_ch4_h2o2_no3.x144_y91_z72_t12.2006.zonal.ch4)

### Biomass burning emissions

Daily QFED v2.2 fire emissions. The [QFED Level3b](http://opendap.gsfc.nasa.gov:9090/dods/Emissions/QFED/NRT/) product includes BC, OC, CO, CO2, SO2 and PM25 emissions.

### CO2 Emission Fluxes

CO2 emissions were compiled by Transcom 3 \[Gurney et al., 2002\]. CO2 fossil fuel is from Andres et al. \[1996\] and has a global total of 6.17 PgC/yr in 1995. CO2 ecosystem productivity is from a seasonally balanced terrestrial biosphere based on computations of net primary productivity from the Carnegie-Ames-Stanford Approach (CASA) biogeochemical model \[Randerson et al., 1997\]. CO2 ocean exchange due to air-sea gas exchange has a magnitude of -2.2 PgC/yr from 1x1 monthly mean CO2 fluxes derived from sea-surface pCO2 measurements \[Takahashi et al., 1999\].  

- [Fossil Fuels](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/bian.co2.x288_y181_t12.2001.emco2ff/)
- [Ecosystem Productivity](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/bian.co2.x288_y181_t12.2001.emco2nep/)
- [Ocean Exchange](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/bian.co2.x288_y181_t12.2001.emco2ocn/)

### Dust Source Function

Fractional efficiency of grid cell at emitting dust. Based on Ginoux et al. 2001 \[JGR, 106 (D17), 20,255-20273\] and modified as in Chin et al. 2003 \[JGR, 108 (D23), <doi:10.1029/2003JD003642>\].  

- [Dust Source Function](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/gocart.dust_source.v4a.x540_y361.1971/)

### CFC Sources

Surface emissions from the bottom-up emission inventory from IPCC \[2005\], which is generated based on McCulloch et al. 2001 \[Atmos. Environ. 35(26), 4387-4397\] and McCulloch et el. 2003 \[Atmos. Environ. 37(7), 889-902\] and AFEAS (Alternative Fluorocarbons Environmental Acceptability Study) \[2004\].  

- [CFC-12 Emission Fluxes](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/ARCTAS.CFC12/)

### Anthropogenic Aerosol and Precursor Emissions

Fuel combustion emissions of SO2, BC, and OC in 2006 from 17 world regions are from David Streets (personal communication). We then map those emissions to global 1x1 grids based on the gridded emission patterns from Bonds et al. (1996) for BC and OC and EDGAR 2005 for SO2. SO2 from non-energy sectors is emitted at 0m - 100m. SO2 from the energy sector is emitted at 100m - 500m. We also assume a sulfate emission from fuel combustion sources which is 3% of the SO2 emission.  

- [Black Carbon](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/bond_streets.anthro_bc_src.sfc.x360_y181.2006/)
- [Organic Carbon](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/bond_streets.anthro_oc_src.sfc.x360_y181.2006/)
- [SO2](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/bond_streets.anthro_so2_src.sfc.x360_y181.2006/)

### Ship-based Aerosol and Precursor Emissions

Total amount of SO2, BC, and OC emissions from international ship traffic are based on Eyring et al. (2005) for the years of 1980, 1995, 2001, and 2020 (projected). These numbers are distributed spatially based on the EDGAR 32FT2000 database and interpolated to 2006.  

- [Black Carbon](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/edgar.ship_bc_src.sfc.x360_y181.2007)
- [Organic Carbon](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/edgar.ship_oc_src.sfc.x360_y181.2007)
- [SO2](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/edgar.ship_so2_src.sfc.x360_y181.2007)
- [Sulfate](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/edgar.ship_so4_src.sfc.x360_y181.2007)

### Biofuel Aerosol Emissions

Biofuel emissions are from the Yevich and Logan \[2003, Globlal Biogeochemical Cycles, 17, <doi:10.1029/2002GB001952>\] with a seasonal variability in the United States as in Park et al. \[2003, JGR, 108 (D12), 4355, <doi:10.1029/2002JD003190>\].  

- [Black Carbon](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/harvard_rjpark.bc_biofuel.x360_y181_t12.1971/)
- [Organic Carbon](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/harvard_rjpark.oc_biofuel.x360_y181_t12.1971/)

### DMS

DMS has a wind speed dependent emission source at the ocean surface and a spatial emission pattern based on a monthly varying climatology of dissolved DMS \[Kettle et al., 1999, Global Biogeochemical Cycles, 13 (2), 399-444\].  

- [DMS Surface Concentrations](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/kettle_chin.dms_sfcconcentration.x360_y181_t12.1971/)

### Terpene for Organic Aerosol Production

Terpene emissions are from Guenther et al. \[1995, JGR, 100 (D5), 8,873-8,892\].  

- [Terpene Emissions for Organic Carbon Aerosol Production](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/geia.terpene_biogenic.x144_y91_t12.1971/)

### Outgassing Volcanic SO2

Continuously erupting volcanic emissions of SO2 are taken from Andres and Kasgnoc (1998) and is assumed to have a constant emission rate. Sporadically erupting volcanic emissions are based on the Global Volcanism Program (GVP) database and the TOMS/OMI SO2 data. Emission height is estimated using the volcanic eruption index (VEI) and the TOMS volcanic SO2 index (VSI) (Chin et al., 2000).  

- [Outgassing Volcanic SO2](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/gocart_tldiehl.so2_continuous_volcanic.x544_y361.2000/)

### Aircraft Fuel Consumption for SO2 Emissions

Aircraft emissions of SO2, BC, and OC are estimated based fuel consumption data from the Atmospheric Effects of Aviation Project (AEAP) for 1976, 1984, 1992, 1999, and 2015 (projected) and interpolated to 2006.  

- [Aircraft Fuel Consumption (column integrated)](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/nasa_aeap.aircraft_fuel.eta.x360_y181_z72_t12.2007/)
- [Aircraft Fuel Consumption (zonal average)](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/nasa_aeap.aircraft_fuel.eta.x360_y181_z72_t12.2007.zonal/)

### Oxidant Fields

All oxidant fields are from the GMI combo Aura2_nlp model simulation.  
\* [H2O2 (sfc)](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/gmi_oh_ch4_h2o2_no3.x144_y91_z72_t12.2006.h2o2/)

- [H2O2 (zonal average)](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/gmi_oh_ch4_h2o2_no3.x144_y91_z72_t12.2006.zonal.h2o2/)
- [NO3 (sfc)](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/gmi_oh_ch4_h2o2_no3.x144_y91_z72_t12.2006.no3/)
- [NO3 (zonal average)](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/gmi_oh_ch4_h2o2_no3.x144_y91_z72_t12.2006.zonal.no3/)
- [OH (sfc)](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/gmi_oh_ch4_h2o2_no3.x144_y91_z72_t12.2006.oh/)
- [OH (zonal average)](http://hyperion.gsfc.nasa.gov/People/Colarco/arctas/gmi_oh_ch4_h2o2_no3.x144_y91_z72_t12.2006.zonal.oh/)

## References
