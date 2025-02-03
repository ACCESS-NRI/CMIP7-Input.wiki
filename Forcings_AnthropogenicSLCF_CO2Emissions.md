# Forcings: Anthropogenic short-lived climate forcer (SLCF) and CO2 emissions

## [input4MIPS dataset overview](https://input4mips-controlled-vocabularies-cvs.readthedocs.io/en/latest/dataset-overviews/anthropogenic-slcf-co2-emissions/)

## Related ACCESS projects
### CMIP7

#### ACCESS-ESM1.6

#### ACCESS-CM3

### CMIP6

#### [ACCESS-ESM1.5](ACCESS_ESM1.5)
##### [ACCESS-ESM1.5 input from CMIP6 forcings](ACCESS_ESM1.5_CMIP6_Input)

#### [ACCESS-CM2](ACCESS_CM2)

## Related input4MIPS queries and file system locations
### CMIP7
#### Forcings
##### input4MIPS query
As at 2025-01-30:

[(source_id = CEDS-CMIP-2024-10-21 OR CEDS-CMIP-2024-10-21-supplemental OR CEDS-CMIP-2024-11-25)](https://aims2.llnl.gov/search?project=input4MIPs&versionType=all&activeFacets=%7B%22source_id%22%3A%5B%22CEDS-CMIP-2024-10-21%22%2C%22CEDS-CMIP-2024-10-21-supplemental%22%2C%22CEDS-CMIP-2024-11-25%22%5D%7D)

### CMIP6

#### Forcings
##### input4MIPS query
[(source_id = CEDS-2017-05-18 OR CEDS-2017-05-18-supplemental-data OR CEDS-2017-08-30)](https://aims2.llnl.gov/search?project=input4MIPs&versionType=all&activeFacets=%7B%22source_id%22%3A%5B%22CEDS-2017-05-18%22%2C%22CEDS-2017-05-18-supplemental-data%22%2C%22CEDS-2017-08-30%22%5D%7D)
##### AerosolChemistryEmissions
Forcing files corresponding to CMIP6 Input4MIPS files are on Jasmin at
```
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/raw_sources/AerosolChemistryEmissions/1750_2014/2017_05-18
```
Example:
```
$ pushd /gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/raw_sources/AerosolChemistryEmissions/1750_2014/2017_05-18;ls *_175001-*.nc
/gws/nopw/j04/cmip6_prep_vol1/cmip6_ancils/data/raw_sources/AerosolChemistryEmissions/1750_2014/2017_05-18 ~
BC-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-08-30_gn_175001-179912.nc
BC-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
CO2-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-08-30_gn_175001-179912.nc
CO2-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
CO-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-08-30_gn_175001-179912.nc
CO-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
NH3-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-08-30_gn_175001-179912.nc
NH3-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
NMVOC-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-08-30_gn_175001-179912.nc
NMVOC-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
NOx-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-08-30_gn_175001-179912.nc
NOx-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
OC-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-08-30_gn_175001-179912.nc
OC-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
SO2-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-08-30_gn_175001-179912.nc
SO2-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
VOC01-alcohols-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC02-ethane-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC03-propane-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC04-butanes-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC05-pentanes-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC06-hexanes-pl-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC07-ethene-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC08-propene-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC09-ethyne-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC12-other-alke-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC13-benzene-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC14-toluene-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC15-xylene-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC16-trimethylb-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC17-other-arom-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC18-esters-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC19-ethers-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC20-chlorinate-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC21-methanal-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC22-other-alka-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC23-ketones-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC24-acids-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
VOC25-other-voc-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
```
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

##### [ANCIL Contrib AerosolChemistryEmissions CMIP6 script documentation](https://code.metoffice.gov.uk/trac/ancil/wiki/CMIP6/ForcingData/AerosolChemistryEmissions/UserManual)

##### [ANCIL Contrib AerosolChemistryEmissions CMIP6 script](https://code.metoffice.gov.uk/trac/ancil/browser/contrib/trunk/Projects/CMIP/CMIP6/AerosolChemistryEmissions)

#### Chemistry emissions

##### [ANCIL ChemistryEmissions CMIP6 forcing data](https://code.metoffice.gov.uk/trac/ancil/wiki/CMIP6/ForcingData/ChemistryEmissions)

#### Related UK CMIP6 experiments
 
##### [UK CMIP6 Emissions-driven Historical](https://code.metoffice.gov.uk/trac/ukcmip6/wiki/runs/u-bh519)


