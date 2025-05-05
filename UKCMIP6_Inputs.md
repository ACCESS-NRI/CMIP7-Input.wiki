# UK Met Office CMIP6 forcings and ancillaries

## [ANCIL CMIP6 Forcing Data](https://code.metoffice.gov.uk/trac/ancil/wiki/CMIP6/ForcingData)

## [Guidance for production and review of forcing data for CMIP6 experiments](https://code.metoffice.gov.uk/trac/ancil/wiki/CMIP6/ForcingGuidance)

### Note on UK CMIP6 emission forcings and ancillaries

For UK CMIP6, the Met Office consolidated the [CEDS "Anthropogenic short-lived climate forcer and CO2 emissions"](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/anthropogenic-slcf-co2-emissions/) and [GFED "Open biomass burning emissions"](https://input4mips-cvs.readthedocs.io/en/latest/dataset-overviews/open-biomass-burning-emissions/) datasets into a single directory,
`tids/CMIP6_ANCIL/data/raw_sources/AerosolChemistryEmissions/1750_2014` distinguished only by dated subdirectories.
See [MOSRS ancil #511](https://code.metoffice.gov.uk/trac/ancil/ticket/511) and [the shell script](https://code.metoffice.gov.uk/trac/ancil/browser/contrib/branches/dev/harolddyson/cmip6_utils/populate_raw_sources.sh?rev=3824).
See [MOSRS ancil #526](https://code.metoffice.gov.uk/trac/ancil/ticket/526) and [the corresponding code](https://code.metoffice.gov.uk/trac/ancil/browser/contrib/trunk/AerosolChemistryEmissions?rev=4045) for the initial CMIP6 Aerosol preprocessing scripts.
See [MOSRS ancil #627](https://code.metoffice.gov.uk/trac/ancil/ticket/627) for the initial creation of aerosol emissions data from CMIP6 forcing data.

## Rose/Cylc suites for producing CMIP6 ancillaries from forcings
### [Suite instructions](https://code.metoffice.gov.uk/trac/ancil/wiki/CMIP6/Jasmin/RoseSuite)
#### [Using the suite to create new emissions](https://code.metoffice.gov.uk/trac/ancil/wiki/CMIP6/Jasmin/RoseSuite/ConfiguringSuite)
### [u-aj635 branches](https://code.metoffice.gov.uk/trac/roses-u/browser/a/j/6/3/5?order=name)
### [u-aj635 copies](https://code.metoffice.gov.uk/trac/roses-u/search?q=copy+of+u-aj635)
### MOSRS ANCIL Trac tickets concerning u-aj635
* [ANCIL #686 closed defect (fixed): CMIP6 rose suite refinements](https://code.metoffice.gov.uk/trac/ancil/ticket/686)
* [ANCIL #877 closed task (fixed): Move anthropogenic SO2 emissions to surface for UKESM1](https://code.metoffice.gov.uk/trac/ancil/ticket/877)
* [ANCIL #884 closed enhancement (fixed): SO2 emissions at revised emission height for UKESM1 in CMIP6](https://code.metoffice.gov.uk/trac/ancil/ticket/884)
* [ANCIL #923 closed defect (fixed): Incorporate GHGs into CMIP6 forcing suite](https://code.metoffice.gov.uk/trac/ancil/ticket/923)
* [ANCIL #924 closed task (fixed): Adapt CMIP6 forcing suite for scenario emissions](https://code.metoffice.gov.uk/trac/ancil/ticket/924)
* [ANCIL #930 closed defect (fixed): CMIP6 rose suite interface update](https://code.metoffice.gov.uk/trac/ancil/ticket/930)
* [ANCIL #959 closed defect (fixed): ScenarioMIP biomass percentage files have incorrect units](https://code.metoffice.gov.uk/trac/ancil/ticket/959)
* [ANCIL #1039 closed task (fixed): review of Tier 2 scenarios (ssp119, ssp434, ssp534-overshoot)](https://code.metoffice.gov.uk/trac/ancil/ticket/1039)
* [ANCIL #1041 closed task (fixed): Nitrogen Deposition ancillaries for ScenarioMIP TIER 2 simulations (copied from CMIP6 trac)](https://code.metoffice.gov.uk/trac/ancil/ticket/1041)
* [ANCIL #1042 closed task (fixed): Land use forcing for Tier 2 ScenarioMIP scenarios](https://code.metoffice.gov.uk/trac/ancil/ticket/1042)
* [ANCIL #1061 closed task (abandoned): review of UKCA trace gas ancillaries for scenarioMIP](https://code.metoffice.gov.uk/trac/ancil/ticket/1061)
* [ANCIL #1138 closed defect (abandoned): Code updates for scenario extensions](https://code.metoffice.gov.uk/trac/ancil/ticket/1138)
* [ANCIL #1148 closed task (fixed): Historical anthropogenic methane emissions for CMIP6](https://code.metoffice.gov.uk/trac/ancil/ticket/1148)
* [ANCIL #1290 closed task (abandoned): Produce COVID-19 lockdown and recovery forcing data for climate simulations](https://code.metoffice.gov.uk/trac/ancil/ticket/1290)
* [ANCIL #1340 new defect: Fix to the UKESM Land-use ancil code](https://code.metoffice.gov.uk/trac/ancil/ticket/1340)
* [ANCIL #1432 in_progress defect: First attempts to use ancil code](https://code.metoffice.gov.uk/trac/ancil/ticket/1432)
* [ANCIL #1544 new documentation: Producing new/custom UM emissions ancillaries using the CMIP6 processing code](https://code.metoffice.gov.uk/trac/ancil/ticket/1544)

   This ticket introduced [u-cm116](https://code.metoffice.gov.uk/trac/roses-u/search?changeset=on&q=u-cm116), and produced the following documentation: [Using the suite to create new emissions](https://code.metoffice.gov.uk/trac/ancil/wiki/CMIP6/Jasmin/RoseSuite/ConfiguringSuite).

## Other MOSRS ANCIL Trac tickets related to CMIP6
### [ANCIL CMIP6 forcing tickets: closed fixed](https://code.metoffice.gov.uk/trac/ancil/query?status=closed&resolution=fixed&milestone=CMIP6+forcing+data&group=component&max=200&col=id&col=summary&col=owner&col=type&col=priority&col=component&col=resolution&order=priority)

### [ANCIL CMIP6 forcing tickets: not closed](https://code.metoffice.gov.uk/trac/ancil/query?status=approved&status=assigned&status=in_progress&status=new&status=reviewing&milestone=CMIP6+forcing+data&group=status&max=200&col=id&col=summary&col=owner&col=type&col=priority&col=component&col=resolution&order=priority)
