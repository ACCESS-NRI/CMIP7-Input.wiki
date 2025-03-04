# Data curation of the input4MIPs mirror

## Estimate of space needed for an ESGF input4MIPs mirror including CMIP6 and CMIP7 datasets

Space needed for the mirror is approximately 10 TB, based on the space used by `cmip6_prep_vol1/input4MIPs` directories on Jasmin:

* 2.5 TB for `aims3.llnl.gov`
* 1.2 TB for `esgf-data2.llnl.gov`

```
[pcl900@sci-vm-01 ~]$ du -hsc /gws/nopw/j04/cmip6_prep_vol1/input4MIPs/*
2.5T	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov
1.2T	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/esgf-data2.llnl.gov
341G	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/scratch
[pcl900@sci-vm-01 ~]$ ls /gws/nopw/j04/cmip6_prep_vol1/input4MIPs
aims3.llnl.gov  esgf-data2.llnl.gov  scratch
[pcl900@sci-vm-01 ~]$ du -hsc /gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/*
2.5T	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6
2.5T	total
[pcl900@sci-vm-01 ~]$ du -hsc /gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/*
11G	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/AerChemMIP
387M	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/C4MIP
553G	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/CMIP
25G	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/DAMIP
494K	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/DCPP
9.3M	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/FAFMIP
234G	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/HighResMIP
1.6T	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/OMIP
504M	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/PAMIP
7.3M	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/RFMIP
154G	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/ScenarioMIP
2.5T	total
[pcl900@sci-vm-01 ~]$ ls /gws/nopw/j04/cmip6_prep_vol1/input4MIPs/esgf-data2.llnl.gov/
CMIP6  CMIP6Plus
[pcl900@sci-vm-01 ~]$ du -hsc /gws/nopw/j04/cmip6_prep_vol1/input4MIPs/esgf-data2.llnl.gov/*
877G	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/esgf-data2.llnl.gov/CMIP6
323G	/gws/nopw/j04/cmip6_prep_vol1/input4MIPs/esgf-data2.llnl.gov/CMIP6Plus
1.2T	total
```