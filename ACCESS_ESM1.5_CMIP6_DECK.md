# ACCESS-ESM1.5 CMIP6 DECK configurations and experiments

## 1pctCO2
### [accessdev #396: ESM1.5 1pct CO2](https://github.com/ACCESS-NRI/accessdev-Trac-archive/issues/396)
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
