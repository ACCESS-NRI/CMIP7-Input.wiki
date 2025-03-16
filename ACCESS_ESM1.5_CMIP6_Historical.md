# ACCESS-ESM1.5 CMIP6 Historical configurations and experiments

## [esm-historical](https://github.com/ACCESS-NRI/CMIP7-Input/wiki/ACCESS_ESM1.5_CMIP6_ESM_Historical)

## historical
### [accessdev #404: ESM1.5 historical](https://github.com/ACCESS-NRI/accessdev-Trac-archive/issues/404)

### ACCESS-ESM1.5 CMIP6 file system locations at NCI
#### Configurations and experiments
* Directory `/g/data/p66/txz599/ACCESS-ESM1p5/exp/HI-05`
* Script file `HI-05.init`
```
$ ls -lh HI-05/*.init
-rw-r--r-- 1 txz599 p66 52K Jul  8  2019 HI-05/HI-05.init
```
#### Outputs
* Directory `/g/data/fs38/publications/CMIP6/CMIP/CSIRO/ACCESS-ESM1-5/historical
```
[pcl851@gadi-login-09 historical]$ ncfiles=$(ls r*/Emon/orog/gn/files/d*/orog_*.nc|sort -t'r' -h -k2.4)
[pcl851@gadi-login-09 historical]$ for n in $ncfiles; do echo $n;ncdump -h $n | grep 'Local ID:';done
r1i1p1f1/Emon/orog/gn/files/d20191115/orog_Emon_ACCESS-ESM1-5_historical_r1i1p1f1_gn_185001-201412.nc
                :notes = "Exp: ESM-historical; Local ID: HI-05; Variable: orog ([\'fld_s00i033\'])" ;
r2i1p1f1/Emon/orog/gn/files/d20191128/orog_Emon_ACCESS-ESM1-5_historical_r2i1p1f1_gn_185001-201412.nc
                :notes = "Exp: ESM-historical; Local ID: HI-06; Variable: orog ([\'fld_s00i033\'])" ;
r3i1p1f1/Emon/orog/gn/files/d20191203/orog_Emon_ACCESS-ESM1-5_historical_r3i1p1f1_gn_185001-201412.nc
                :notes = "Exp: ESM-historical; Local ID: HI-07; Variable: orog ([\'fld_s00i033\'])" ;
...
r38i1p1f1/Emon/orog/gn/files/d20210525/orog_Emon_ACCESS-ESM1-5_historical_r38i1p1f1_gn_185001-201412.nc
                :notes = "Exp: ESM-historical; Local ID: HI-42; Variable: orog ([\'fld_s00i033\'])" ;
r39i1p1f1/Emon/orog/gn/files/d20210525/orog_Emon_ACCESS-ESM1-5_historical_r39i1p1f1_gn_185001-201412.nc
                :notes = "Exp: ESM-historical; Local ID: HI-43; Variable: orog ([\'fld_s00i033\'])" ;
r40i1p1f1/Emon/orog/gn/files/d20210525/orog_Emon_ACCESS-ESM1-5_historical_r40i1p1f1_gn_185001-201412.nc
                :notes = "Exp: ESM-historical; Local ID: HI-44; Variable: orog ([\'fld_s00i033\'])" ;
```