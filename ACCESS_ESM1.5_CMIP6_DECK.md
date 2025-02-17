# ACCESS-ESM1.5 CMIP6 DECK configurations and experiments

## 1pctCO2
### [accessdev #396: ESM1.5 1pct CO2](https://github.com/ACCESS-NRI/accessdev-Trac-archive/issues/396)
### ACCESS-ESM1.5 CMIP6 file system locations at NCI
#### Configurations and experiments
* Directory `/g/data/p66/txz599/ACCESS-ESM1p5/exp/PI-1pct-01`
* Script file `PI-1pct-01.init`
```
$ ls -lh PI-1pct-01/PI-1pct-01.init
-rw-r--r-- 1 txz599 p66 51K Feb 26  2019 PI-1pct-01/PI-1pct-01.init
```
#### Inputs
* Ancil directory `/g/data1a/p66/txz599/data/ancil/CMIP6`
* Ancil files -- the file used depends on year, with 1850 being the year relevant to the pre-industrial control.
```
$ grep '^  [A-Z].*AFILE=' PI-1pct-01/PI-1pct-01.init
  OZONE_AFILE=ozone_1850_ESM1.anc
  OZONE_AFILE=SPARCO3_1850-2009_L38.anc
  OZONE_AFILE=SPARC_O3_2005-2099_L38_nopolsol_v2.anc
  SULP_AFILE=scycl_1850_ESM1_v4.anc
  SULP_AFILE=scycle_1850_2000_IPCCf
  SULP_AFILE=sulp_RCP45_2000_2100f.N96
  SOOT_AFILE=BC_hi_1850_ESM1.anc
  SOOT_AFILE=BC_hi_IPCC_1850_2000.N96
  SOOT_AFILE=BC_hi_RCP45_2000_2100.N96
  BIO_AFILE=Bio_1850_ESM1.anc
  BIO_AFILE=Bio_IPCC_1850_2000.N96
  BIO_AFILE=Bio_RCP45_2000_2100.N96
  OCFF_AFILE=OCFF_1850_ESM1.anc
  OCFF_AFILE=OCFF_IPCC_1850_2000.N96
  OCFF_AFILE=OCFF_RCP45_2000_2100.N96
```
* GHG concentrations: 
  * Original `PI-01` script uses `/g/data/p66/txz599/data/ancil/CMIP6/trgas_rcp_historical_ESM.dat` which has 10 columns.
```
YEARS          CO2          CH4          N2O       CFC_11       CFC_12      CFC_113      HCFC_22       HFC125      HFC134a
 kg/kg  kg/kg  kg/kg  kg/kg  kg/kg  kg/kg  kg/kg  kg/kg  kg/kg  kg/kg
1850.  4.314801e-04 4.470459e-07 4.143596e-07 0.000000e+00 0.000000e+00 0.000000e+00 0.000000e+00 0.000000e+00 0.000000e+00
```
*
  * Current config uses `atmosphere/namelists` -> `RUN_Radiation` with `*MMR` fields with values that match the 1850 values of `trgas_rcp_historical_ESM.dat`.
  * This matches the `RUN_Radiation` namelist defined at https://github.com/ACCESS-NRI/UM7/blob/access-esm1.5/umbase_hg3/src/include/common/cruntimc.h
  * The corresponding CMIP6 ancil file is `cmip6_ancils/data/ancils/any/timeseries_1850-2014/GreenhouseGases/v1/trgas_rcp_historical.dat` which has 24 columns and uses different units.
```
! historical GHG data for CMIP6 
! source: /group_workspaces/jasmin2/tids/CMIP6_ANCIL/data/inputs4MIPs_2017-06-08/UoM/GHGConcentrations/CMIP/UoM-CMIP-1-2-0/yr/ 
 &THISFILE_SPECIFICATIONS 
 THISFILE_DATACOLUMNS    =          24, 
 THISFILE_FIRSTYEAR      =        1850, 
 THISFILE_LASTYEAR       =        2014, 
 THISFILE_ANNUALSTEPS    =           1, 
 THISFILE_FIRSTDATAROW   =          15, 
 THISFILE_UNITS          =  SEE ROW 13, 
 THISFILE_DATTYPE        =  RCPDAT 
/ 
   COLUMN:      1   2   3   4   5   6   7   8   9   10   11   12   13   14   15   16   17   18   19   20   21   22   23   24
   UNITS:      ppt   ppm   ppb   ppb   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt   ppt
   YEARS      DUMM0   CO2   CH4   N2O   HFC125   HFC134a   CFC_11   CFC_12   DUMM1   CFC_113   CFC_114   CFC_115   CARB_TET   MCF   HCFC_22   HCFC_141B   HCFC_142B   HALON1211   HALON1202   HALON1301   HALON2402   CH3BR   CH3CL   DUMM2
   1850    -0.0000e+00    2.8432e+02    8.0825e+02    2.7302e+02    0.0000e+00    0.0000e+00    0.0000e+00    0.0000e+00    -0.0000e+00    0.0000e+00    0.0000e+00    0.0000e+00    2.5000e-02    0.0000e+00    0.0000e+00    0.0000e+00    0.0000e+00    4.4466e-03    0.0000e+00    0.0000e+00    0.0000e+00    5.3000e+00    4.5700e+02    -0.0000e+00
```
#### Outputs
* Directory `g/data/fs38/publications/CMIP6/CMIP/CSIRO/ACCESS-ESM1-5/1pctCO2`
* 158 NetCDF files `r1i1p1f1/*mon/*/gn/files/d20191115/*gn_010101-025012.nc`
## abrupt-4xCO2

## amip
### [accessdev #391: AM-{04..10}](https://github.com/ACCESS-NRI/accessdev-Trac-archive/issues/391)
## esm-piControl

## piControl
### [coecms pre-industrial configuration](https://github.com/coecms/access-esm/tree/pre-industrial)

### [ACCESS-NRI preindustrial+concentrations configuration](https://github.com/ACCESS-NRI/access-esm1.5-configs/tree/release-preindustrial%2Bconcentrations)

### ACCESS-ESM1.5 CMIP6 file system locations at NCI
#### Configurations and experiments
* Directory `/g/data/p66/txz599/ACCESS-ESM1p5/exp/PI-01`
* Script file `PI-01.init`
```
$ ls -lh PI-01/*.init
-rw-r--r-- 1 txz599 p66 51K Nov 13  2019 PI-01/PI-01.init
```
#### Inputs
* Ancil directory `/g/data1a/p66/txz599/data/ancil/CMIP6`
* Ancil files:
```
$ grep 1850_ESM1 PI-01/*.init
  OZONE_AFILE=ozone_1850_ESM1.anc
  SULP_AFILE=scycl_1850_ESM1_v4.anc
  SOOT_AFILE=BC_hi_1850_ESM1.anc
  BIO_AFILE=Bio_1850_ESM1.anc
  OCFF_AFILE=OCFF_1850_ESM1.anc
NDEPFIL= 'NDEPFIL  : /g/data1a/p66/txz599/data/ancil/CMIP6/Ndep_1850_ESM1.anc',
```
#### Outputs
* Directory `/g/data/fs38/publications/CMIP6/CMIP/CSIRO/ACCESS-ESM1-5/piControl`
* 151 NetCDF files `r1i1p1f1/*mon/*/gn/files/d20191112/*gn_010101-060012.nc`
