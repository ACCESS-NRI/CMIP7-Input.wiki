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

##### NCI file system
As at 2025-03-04:
```
[pcl851@gadi-login-02 input4MIPs]$ ls /g/data/qv56/replicas/input4MIPs/CMIP6Plus/CMIP/PNNL-JGCRI/CEDS-CMIP-2024-10-21
atmos
[pcl851@gadi-login-02 input4MIPs]$ ls /g/data/qv56/replicas/input4MIPs/CMIP6Plus/CMIP/PNNL-JGCRI/CEDS-CMIP-2024-10-21/
atmos
[pcl851@gadi-login-02 input4MIPs]$ ls /g/data/qv56/replicas/input4MIPs/CMIP6Plus/CMIP/PNNL-JGCRI/CEDS-CMIP-2024-10-21-supplemental/
atmos
[pcl851@gadi-login-02 input4MIPs]$ ls /g/data/qv56/replicas/input4MIPs/CMIP6Plus/CMIP/PNNL-JGCRI/CEDS-CMIP-2024-11-25/
atmos
[pcl851@gadi-login-02 input4MIPs]$ ls /g/data/qv56/replicas/input4MIPs/CMIP6Plus/CMIP/PNNL-JGCRI/CEDS-CMIP-2024-11-25-supplemental/
atmos
```
Example:
```
[pcl851@gadi-login-02 input4MIPs]$ ls /g/data/qv56/replicas/input4MIPs/CMIP6Plus/CMIP/PNNL-JGCRI/*/atmos/mon
/g/data/qv56/replicas/input4MIPs/CMIP6Plus/CMIP/PNNL-JGCRI/CEDS-CMIP-2024-10-21/atmos/mon:
BC_em_AIR_anthro  CH4_em_AIR_anthro  CO2_em_AIR_anthro  CO_em_AIR_anthro  N2O_em_AIR_anthro  NH3_em_AIR_anthro  NMVOC_em_AIR_anthro  NMVOC_em_anthro  NOx_em_AIR_anthro  OC_em_AIR_anthro  SO2_em_AIR_anthro

/g/data/qv56/replicas/input4MIPs/CMIP6Plus/CMIP/PNNL-JGCRI/CEDS-CMIP-2024-10-21-supplemental/atmos/mon:
VOC01_alcohols_em_speciated_VOC_anthro  VOC06_hexanes_pl_em_speciated_VOC_anthro  VOC13_benzene_em_speciated_VOC_anthro     VOC18_esters_em_speciated_VOC_anthro      VOC23_ketones_em_speciated_VOC_anthro
VOC02_ethane_em_speciated_VOC_anthro    VOC07_ethene_em_speciated_VOC_anthro      VOC14_toluene_em_speciated_VOC_anthro     VOC19_ethers_em_speciated_VOC_anthro      VOC24_acids_em_speciated_VOC_anthro
VOC03_propane_em_speciated_VOC_anthro   VOC08_propene_em_speciated_VOC_anthro     VOC15_xylene_em_speciated_VOC_anthro      VOC20_chlorinate_em_speciated_VOC_anthro  VOC25_other_voc_em_speciated_VOC_anthro
VOC04_butanes_em_speciated_VOC_anthro   VOC09_ethyne_em_speciated_VOC_anthro      VOC16_trimethylb_em_speciated_VOC_anthro  VOC21_methanal_em_speciated_VOC_anthro
VOC05_pentanes_em_speciated_VOC_anthro  VOC12_other_alke_em_speciated_VOC_anthro  VOC17_other_arom_em_speciated_VOC_anthro  VOC22_other_alka_em_speciated_VOC_anthro

/g/data/qv56/replicas/input4MIPs/CMIP6Plus/CMIP/PNNL-JGCRI/CEDS-CMIP-2024-11-25/atmos/mon:
BC_em_anthro  CH4_em_anthro  CO2_em_anthro  CO_em_anthro  N2O_em_anthro  NH3_em_anthro  NOx_em_anthro  OC_em_anthro  SO2_em_anthro

/g/data/qv56/replicas/input4MIPs/CMIP6Plus/CMIP/PNNL-JGCRI/CEDS-CMIP-2024-11-25-supplemental/atmos/mon:
BC_em_SOLID_BIOFUEL_anthro   CO2_em_SOLID_BIOFUEL_anthro  N2O_em_SOLID_BIOFUEL_anthro  NMVOC_em_SOLID_BIOFUEL_anthro  OC_em_SOLID_BIOFUEL_anthro
CH4_em_SOLID_BIOFUEL_anthro  CO_em_SOLID_BIOFUEL_anthro   NH3_em_SOLID_BIOFUEL_anthro  NOx_em_SOLID_BIOFUEL_anthro    SO2_em_SOLID_BIOFUEL_anthro
```

### CMIP6

#### Forcings
##### input4MIPS query
[(source_id = CEDS-2017-05-18 OR CEDS-2017-05-18-supplemental-data OR CEDS-2017-08-30)](https://aims2.llnl.gov/search?project=input4MIPs&versionType=all&activeFacets=%7B%22source_id%22%3A%5B%22CEDS-2017-05-18%22%2C%22CEDS-2017-05-18-supplemental-data%22%2C%22CEDS-2017-08-30%22%5D%7D)

##### NCI file system
```
[pcl851@gadi-login-02 input4MIPs]$ ls /g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/
atmos
[pcl851@gadi-login-02 input4MIPs]$ ls /g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/
atmos
```
Example:
```
[pcl851@gadi-login-02 input4MIPs]$ ls /g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18*/atmos/mon/*/gn/*/*175001*.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/BC-em-AIR-anthro/gn/v20170519/BC-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/BC-em-anthro/gn/v20170519/BC-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/CO2-em-AIR-anthro/gn/v20170519/CO2-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/CO2-em-anthro/gn/v20170519/CO2-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/CO-em-AIR-anthro/gn/v20170519/CO-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/CO-em-anthro/gn/v20170519/CO-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/NH3-em-AIR-anthro/gn/v20170519/NH3-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/NH3-em-anthro/gn/v20170519/NH3-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/NMVOC-em-AIR-anthro/gn/v20170519/NMVOC-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/NMVOC-em-anthro/gn/v20170519/NMVOC-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/NOx-em-AIR-anthro/gn/v20170519/NOx-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/NOx-em-anthro/gn/v20170519/NOx-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/OC-em-AIR-anthro/gn/v20170519/OC-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/OC-em-anthro/gn/v20170519/OC-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/SO2-em-AIR-anthro/gn/v20170519/SO2-em-AIR-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/atmos/mon/SO2-em-anthro/gn/v20170519/SO2-em-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/BC-em-SOLID-BIOFUEL-anthro/gn/v20170519/BC-em-SOLID-BIOFUEL-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/CO-em-SOLID-BIOFUEL-anthro/gn/v20170519/CO-em-SOLID-BIOFUEL-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/NH3-em-SOLID-BIOFUEL-anthro/gn/v20170519/NH3-em-SOLID-BIOFUEL-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/NMVOC-em-SOLID-BIOFUEL-anthro/gn/v20170519/NMVOC-em-SOLID-BIOFUEL-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/NOx-em-SOLID-BIOFUEL-anthro/gn/v20170519/NOx-em-SOLID-BIOFUEL-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/OC-em-SOLID-BIOFUEL-anthro/gn/v20170519/OC-em-SOLID-BIOFUEL-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/SO2-em-SOLID-BIOFUEL-anthro/gn/v20170519/SO2-em-SOLID-BIOFUEL-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC01-alcohols-em-speciated-VOC-anthro/gn/v20170519/VOC01-alcohols-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC02-ethane-em-speciated-VOC-anthro/gn/v20170519/VOC02-ethane-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC03-propane-em-speciated-VOC-anthro/gn/v20170519/VOC03-propane-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC04-butanes-em-speciated-VOC-anthro/gn/v20170519/VOC04-butanes-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC05-pentanes-em-speciated-VOC-anthro/gn/v20170519/VOC05-pentanes-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC06-hexanes-pl-em-speciated-VOC-anthro/gn/v20170519/VOC06-hexanes-pl-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC07-ethene-em-speciated-VOC-anthro/gn/v20170519/VOC07-ethene-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC08-propene-em-speciated-VOC-anthro/gn/v20170519/VOC08-propene-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC09-ethyne-em-speciated-VOC-anthro/gn/v20170519/VOC09-ethyne-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC12-other-alke-em-speciated-VOC-anthro/gn/v20170519/VOC12-other-alke-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC13-benzene-em-speciated-VOC-anthro/gn/v20170519/VOC13-benzene-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC14-toluene-em-speciated-VOC-anthro/gn/v20170519/VOC14-toluene-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC15-xylene-em-speciated-VOC-anthro/gn/v20170519/VOC15-xylene-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC16-trimethylb-em-speciated-VOC-anthro/gn/v20170519/VOC16-trimethylb-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC17-other-arom-em-speciated-VOC-anthro/gn/v20170519/VOC17-other-arom-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC18-esters-em-speciated-VOC-anthro/gn/v20170519/VOC18-esters-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC19-ethers-em-speciated-VOC-anthro/gn/v20170519/VOC19-ethers-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC20-chlorinate-em-speciated-VOC-anthro/gn/v20170519/VOC20-chlorinate-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC21-methanal-em-speciated-VOC-anthro/gn/v20170519/VOC21-methanal-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC22-other-alka-em-speciated-VOC-anthro/gn/v20170519/VOC22-other-alka-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC23-ketones-em-speciated-VOC-anthro/gn/v20170519/VOC23-ketones-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC24-acids-em-speciated-VOC-anthro/gn/v20170519/VOC24-acids-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
/g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/atmos/mon/VOC25-other-voc-em-speciated-VOC-anthro/gn/v20170519/VOC25-other-voc-em-speciated-VOC-anthro_input4MIPs_emissions_CMIP_CEDS-2017-05-18-supplemental-data_gn_175001-179912.nc
[pcl851@gadi-login-02 input4MIPs]$ ls /g/data/qv56/replicas/input4MIPs/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18*/atmos/mon/*/gn/*/*175001*.nc|wc -l
46
```
##### Jasmin file system
```
[pcl900@sci-vm-01 ~]$ ls /gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18/
atmos
[pcl900@sci-vm-01 ~]$ ls /gws/nopw/j04/cmip6_prep_vol1/input4MIPs/aims3.llnl.gov/CMIP6/CMIP/PNNL-JGCRI/CEDS-2017-05-18-supplemental-data/
atmos
```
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


