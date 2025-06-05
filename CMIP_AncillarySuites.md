There are four workflow candidates for the basis of CMIP7 forcing ancillary workflows for ESM1.6 and ESM3:

1. The Rose/Cylc 7 suites used for CMIP6 forcings for UKESM

   Examples:

   [u-aj635](https://code.metoffice.gov.uk/trac/roses-u/browser/a/j/6/3/5?order=name) `CMIP6 ancillary generation`.

   See also [UKCMIP6_Inputs](UKCMIP6_Inputs).

1. The Rose/Cylc 7 suites used for CMIP6 forcings for ACCESS-CM2

   Examples:

   [u-cd511](https://code.metoffice.gov.uk/trac/roses-u/browser/c/d/5/1/1?order=name) `GA7.0 N96 ACCESS CM2 ancillary suite`.

   See also [accessdev-Trac-archive issue #383](https://github.com/ACCESS-NRI/accessdev-Trac-archive/issues/383) and [MOSRS ancil ticket #215](https://code.metoffice.gov.uk/trac/ancil/ticket/215).

   Properties:
   * Cylc 7.
   * Not a portable suite: there is no `site` directory.
   * Uses `ancilGeneralAero`. This in turn uses
     ```
     GENERALIN=$ANCIL_MASTER/aero_clims/GA6.0_antie/${VERTLEV}/v2/qrclim.${AERO}
     ```
     where
     ```
     ANCIL_MASTER='/g/data/access/umdir/ancil/atmos/master/'
     VERTLEV='L85_85km_20YR'
     ``` 
     and `AERO` is one of `biog`, `biom`, `blck`, `dust`, `ocff`, `sslt`, `sulp`. These files are dated 2015.

1. The Rose/Cylc 7 suites used for GC5 and related models

   Examples:

   [u-dj813](https://code.metoffice.gov.uk/trac/roses-u/browser/d/j/8/1/3?order=name) `GC5 Global Ancillary Suite - ANTS v1.2.0 - NCI`.

   See also [issue #10](../issues/10).

1. The Cylc 8 workflows used for CMIP7 forcings for UKESM

   Examples:

   [u-dk356](https://code.metoffice.gov.uk/trac/roses-u/browser/d/k/3/5/6?order=name) `UKESM - CMIP7 - ANTS v2.0.0`.

   See also [UKCMIP7_AncillarySuites](UKCMIP7_AncillarySuites).

 