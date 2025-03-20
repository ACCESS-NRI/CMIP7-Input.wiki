# CMIP7 DECK experiments

Within the Coupled Model Intercomparison Project, the term DECK stands for Diagnostics, Evaluation, and Characterization of Kilma.
As noted in the table below, for CMIP7, the DECK experiments have been expanded to include the Historical experiments as well as three fixed pre-industrial Sea Surface Temperature experiments similar to those in CMIP6 RFMIP.

For the source data for this page, see [the CMIP AR7 Fast Track experiment viewer on the CMIP7 web page](https://wcrp-cmip.org/cmip7/) as well as [1, Table 1] and [2, Table A1].
 
| Experiment <br /> short name | In CMIP6 | Description | Anthropogenic <br /> Forcing | Volcanic <br /> Forcing | Solar <br /> Forcing | Start | End   |
| ---------------------------- | :------: | ----------- | ---------------------------- | ----------------------- | ---------------------- | ----- | ----- | 
| 1pctCO2               | DECK  [2,A1.4] | CO2 prescribed <br /> to increase at <br /> 1% per year | Same as <br /> piControl <br /> except CO2 <br /> prescribed <br /> to increase at <br /> 1% per year | Same as <br /> piControl | Same as <br /> piControl | 1 (branching <br /> from year <br /> 101 or <br /> later of <br /> piControl) | 150 |
| abrupt-4xCO2          | DECK  [2,A1.3] | CO2 prescribed <br /> to 4 times <br /> piControl | Same as <br /> piControl <br /> except CO2 <br /> prescribed <br /> to 4 times <br /> piControl  | Same as <br /> piControl | Same as <br /> piControl | 1 (branching <br /> from year <br /> 101 or <br /> later of <br /> piControl) | 150+ <br /> (300) |
| amip                  | DECK  [2,A1.1] | Observed SSTs <br /> and SICs <br /> prescribed | Time-varying | Time-varying | Time-varying | 1979 | 2021 |
| esm-historical        | Historical [2,A2] | Same as <br /> historical <br /> but using CO2 <br /> concentration <br /> calculated <br /> from emission | Same as <br /> historical <br /> but with <br /> prescribed <br /> CO2 emission <br /> and calculated <br /> CO2 concentration | Same as <br /> historical | Same as <br /> historical | Same as <br /> historical | Same as <br /> historical | 
| esm-piControl         | DECK  [2,A1.2] | Same as <br /> piControl <br /> but using CO2 <br /> concentration <br /> calculated <br /> from emission | CO2 emission <br /> from both <br /> fossil fuel use <br /> and land use <br /> change <br /> prescribed <br /> to be 0 | Same as <br /> piControl | Same as <br /> piControl | Same as <br /> piControl | Same as <br /> piControl |
| historical            | Historical [2,A2] | Simulation of <br /> the recent past | Time-varying | Time-varying | Time-varying | 1850 | 2021 |
| piClim-4xCO2          | RFMIP [3,Table 1] | Same as <br /> piClim-control <br /> except CO2 <br /> prescribed <br /> to 4 times <br /> piControl | Same as <br /> piControl <br /> except CO2 <br /> prescribed <br /> to 4 times <br /> piControl  | Same as <br /> piControl | Same as <br /> piControl | 1 | 30 |
| piClim-anthro         | RFMIP [3,Table 1] | Same as <br /> piClim-control <br /> except <br /> present-day <br /> anthropogenic <br /> forcing  | All 2021, CO2 <br /> prescribed <br /> concentration | Same as <br /> piControl | Same as <br /> piControl | 1 | 30 | 
| piClim-control        | RFMIP [3,Table 1] | Preindustrial <br /> with prescribed <br /> SST and SIC | All 1850, CO2 <br /> prescribed <br /> concentration | Same as <br /> piControl | Same as <br /> piControl | 1 | 30 |
| piControl             | DECK  [2,A1.2] | Coupled <br /> atmosphere- <br /> ocean <br /> preindustrial <br /> control | All 1850, <br /> prescribed CO2 <br /> concentration | Fixed mean <br /> radiative <br /> forcing <br /> matching <br /> historical | Fixed mean <br /> value <br /> matching <br /> first two <br /> solar cycles <br /> of historical | 1 | 400+ |

The column **Anthropogenic Forcing** above refers to all 7 of the following historical forcings in [1, Table 2], including some natural forcings:

| Forcing dataset | Short description |
| --------------- | ----------------- |
| Anthropogenic short-lived <br /> climate forcer (SLCF) and <br /> CO2 emissions | Gridded monthly mean historical emission estimates by sector, and fuel for  <br />anthropogenic aerosol and precursor compounds, and CO2, CH4 and N2O. |
| Open biomass burning <br /> emissions | Gridded monthly estimates of open biomass burning emissions (forests, <br /> grasslands, agricultural waste burning on fields, peatlands). |
| Land use | Gridded annual estimates of the fractional land-use patterns, underlying <br /> land-use transitions, and key agricultural management information. |
| Greenhouse gas historical <br /> concentrations | Consolidated data sets of historical atmospheric (volume) mixing ratios of <br /> 43 greenhouse gases and ozone depleting substances. |
| Ozone concentrations | TBD, expected: Gridded monthly mean 3-D ozone mixing ratios. |
| Nitrogen deposition  | TBD, expected: Gridded monthly mean 2-D nitrogen deposition flux.  |
| Aerosol optical <br /> properties/MACv2-SP | Anthropogenic aerosol optical properties for a number of key plumes <br /> based on the MACv2-SP parameterization |

References

[[1]](https://egusphere.copernicus.org/preprints/2024/egusphere-2024-3874/) Dunne, John Patrick, et al. 
"An evolving Coupled Model Intercomparison Project phase 7 (CMIP7) and Fast Track in support of future climate assessment." 
EGUsphere 2024 (2024): 1-51.

[[2]](https://gmd.copernicus.org/articles/9/1937/2016/) Eyring, Veronika, et al. 
"Overview of the Coupled Model Intercomparison Project Phase 6 (CMIP6) experimental design and organization." 
Geoscientific Model Development 9.5 (2016): 1937-1958.

[[3]](https://gmd.copernicus.org/articles/9/3447/2016/) Pincus, Robert, Piers M. Forster, and Bjorn Stevens. 
"The radiative forcing model intercomparison project (RFMIP): Experimental protocol for CMIP6." 
Geoscientific Model Development 9.9 (2016): 3447-3460.
