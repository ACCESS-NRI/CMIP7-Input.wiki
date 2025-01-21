# Forcings: Anthropogenic short-lived climate forcer (SLCF) and CO2 emissions

## [input4MIPS dataset overview](https://input4mips-controlled-vocabularies-cvs.readthedocs.io/en/latest/dataset-overviews/anthropogenic-slcf-co2-emissions/)

## Related ACCESS projects
### CMIP7

#### ACCESS-ESM1.6

#### ACCESS-CM3

### CMIP6

#### ACCESS-ESM1.5

#### ACCESS-CM2

## Related NCI file system locations
### CMIP6

#### Forcings


#### Ancillaries
##### AerosolChemistryEmissions

The ancillary files for `n96e` are organized by scenario on Gadi as follows
```
/g/data/access/TIDS/CMIP6_ANCIL/data/ancils/n96e/clim_1750-1850/AerosolChemistryEmissions/: v2
/g/data/access/TIDS/CMIP6_ANCIL/data/ancils/n96e/clim_1985-2014/AerosolChemistryEmissions/: v1
/g/data/access/TIDS/CMIP6_ANCIL/data/ancils/n96e/ssp119/AerosolChemistryEmissions/: v1
/g/data/access/TIDS/CMIP6_ANCIL/data/ancils/n96e/ssp126/AerosolChemistryEmissions/: v1
/g/data/access/TIDS/CMIP6_ANCIL/data/ancils/n96e/ssp245/AerosolChemistryEmissions/: v1
/g/data/access/TIDS/CMIP6_ANCIL/data/ancils/n96e/ssp370/AerosolChemistryEmissions/: v1
/g/data/access/TIDS/CMIP6_ANCIL/data/ancils/n96e/ssp534os/AerosolChemistryEmissions/: v1
/g/data/access/TIDS/CMIP6_ANCIL/data/ancils/n96e/ssp585/AerosolChemistryEmissions/: v1
/g/data/access/TIDS/CMIP6_ANCIL/data/ancils/n96e/timeseries_1850-2014/AerosolChemistryEmissions/: v1
/g/data/access/TIDS/CMIP6_ANCIL/data/ancils/n96e/timeslice_2014/AerosolChemistryEmissions/: v1
```
and on Jasmin as follows:
```
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/ssp119/AerosolChemistryEmissions/: v1
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/ssp126/AerosolChemistryEmissions/: v1
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/ssp245/AerosolChemistryEmissions/: v1
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/ssp370/AerosolChemistryEmissions/: v1
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/ssp370_lowNTCF/AerosolChemistryEmissions/: v1
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/ssp434/AerosolChemistryEmissions/: v1
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/ssp534os/AerosolChemistryEmissions/: v1
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/ssp585/AerosolChemistryEmissions/: v1
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/timeseries_1850-2014/AerosolChemistryEmissions/: v1  v2  v3
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/timeslice_1850/AerosolChemistryEmissions/: v1  v2  v3
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/timeslice_2000/AerosolChemistryEmissions/: v2
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/ancils/n96e/timeslice_2014/AerosolChemistryEmissions/: v1  v2  v3
```

## Related MOSRS projects

### CMIP6

#### CO2 emissions
##### [ANCIL Co2Emissions CMIP6 forcing data](https://code.metoffice.gov.uk/trac/ancil/wiki/CMIP6/ForcingData/Co2Emissions)
Notes:
1. The text files on Jasmin with the monthly global fluxes were moved to:
```
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/users/rjellis/
```
2. The original `CEDS` data on Jasmin was moved to: 
```
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/raw_sources/AerosolChemistryEmissions/1750_2014/2017_05-18/
```
3. There is a regridding source file on Jasmin at
```
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/users/rjellis/regrid_co2.py
```
4. See the [notes on Jasmin directory structure](https://code.metoffice.gov.uk/trac/ancil/wiki/CMIP6/Jasmin/DirectoryStructure).

##### [ANCIL Contrib Co2Emissions conversion script](https://code.metoffice.gov.uk/trac/ancil/log/contrib/branches/dev/richellis/r5207_co2_gridding/Co2Emissions)

Note: The file [Co2Emissions/regrid_co2.py](https://code.metoffice.gov.uk/trac/ancil/browser/contrib/branches/dev/richellis/r5207_co2_gridding/Co2Emissions/regrid_co2.py) looks similar to `/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/users/rjellis/regrid_co2.py` by the same author.

#### Aerosol and chemistry emissions

##### [ANCIL ticket #627: Aerosol and aerosol precursor emissions for CMIP6](https://code.metoffice.gov.uk/trac/ancil/ticket/627) 

##### [ANCIL AerosolChemistryEmissions CMIP6 forcing data](https://code.metoffice.gov.uk/trac/ancil/wiki/CMIP6/ForcingData/AerosolChemistryEmissions)

##### [ANCIL Contrib AerosolChemistryEmissions CMIP6 script](https://code.metoffice.gov.uk/trac/ancil/browser/contrib/trunk/Projects/CMIP/CMIP6/AerosolChemistryEmissions)

#### Chemistry emissions

##### [ANCIL ChemistryEmissions CMIP6 forcing data](https://code.metoffice.gov.uk/trac/ancil/wiki/CMIP6/ForcingData/ChemistryEmissions)

#### Related UK CMIP6 experiments
 
##### [UK CMIP6 Emissions-driven Historical](https://code.metoffice.gov.uk/trac/ukcmip6/wiki/runs/u-bh519)


