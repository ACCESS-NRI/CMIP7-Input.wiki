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

#### Inputs
* Ancil directory `/g/data/p66/txz599/data/ancil/CMIP6`.
* Ancil files -- aerosols.
```
$ grep '^  [A-Z].*AFILE=.*1849*' HI-05/HI-05.init|sort
  BIO_AFILE=Bio_1849_2015_ESM1.anc
  OCFF_AFILE=OCFF_1849_2015_ESM1.anc
  OZONE_AFILE=ozone_1849_2015_ESM1.anc
  SOOT_AFILE=BC_hi_1849_2015_ESM1.anc
  SULP_AFILE=scycl_1849_2015_ESM1_v4.anc
```
* Process step 1 -- aerosols.
```
  module load python
  ~access/data/ACCESS_CMIP5/utils/set_ancil_initday1.py $BIO_AFILE
  ...
$ cat ~access/data/ACCESS_CMIP5/utils/set_ancil_initday1.py
#!/usr/bin/env python2
# Change the initial date of a UM ancillary file to day 1
...
```
* Input files - OASIS3
```
inputdir=/projects/access/data/ACCESS_CMIP5
...
  # Get input files for oasis3:
  cd $cplrundir/
  # a. ref and grids data
  cp -f $inputdir/oasis3/cf_name_table.txt .
  cp -f $inputdir/oasis3/oasis3_grids_20101208.nc       grids.nc
  cp -f $inputdir/oasis3/oasis3_masks_20101208.nc       masks.nc
  cp -f $inputdir/oasis3/oasis3_areas_20101208.nc       areas.nc

  cp -f  $inputdir/oasis3-mct/rmp_um*.nc $atmrundir/
  cp -f  $inputdir/oasis3-mct/rmp_cice*.nc $icerundir/

  # b. the pre-processed coupling restart files:
#  cp -f $inputdir/oasis3/a2i_24fields_20100130.nc       a2i.nc
#  cp -f $inputdir/oasis3/o2i_7fields_20100130.nc        o2i.nc
#  cp -f $inputdir/oasis3/i2a_18fields_20100130.nc       i2a.nc
#
if (( $cold_start == 1 )); then  
  #co2 fields added
  cp -f $inputdir/oasis3-mct/a2i_26fields_20100130.nc       a2i.nc
  cp -f $inputdir/oasis3-mct/o2i_9fields_20100130.nc        o2i.nc
  cp -f $inputdir/oasis3-mct/i2a_20fields_20100130.nc       i2a.nc
else  #warm start --> for historical run, cold_start must be 0
    cp ${ic_archivedir}/cpl/*.nc-${ic_edate} ${archivedir}/restart/cpl/ 
    rename $ic_edate $realedate ${archivedir}/restart/cpl/*.nc-$ic_edate

    cp ${archivedir}/restart/cpl/a2i.nc-${prevdate} $cplrundir/a2i.nc
    cp ${archivedir}/restart/cpl/o2i.nc-${prevdate} $cplrundir/o2i.nc
    cp ${archivedir}/restart/cpl/i2a.nc-${prevdate} $cplrundir/i2a.nc

fi #cold_start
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