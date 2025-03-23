# [ACCESS-ESM1.5 CMIP6 Forcings](ACCESS_ESM1.5_CMIP6_Forcings)
## [ACCESS CMIP6 datasets paper](https://www.publish.csiro.au/ES/pdf/ES21031)
This paper describes both the ACCESS-ESM1.6 and ACCESS-CM2 CMIP6 experiments, including the treatment of forcing data.
Section 2.2 describes the experiments. Section 2.3 describes the forcing data. 
CMIP6 Forcing data for ESM1.5 is described by forcing type as follows.

### 2.3 Forcings

"Depending on the experiment, ACCESS requires time-varying
forcings, including prescribed monthly solar forcing, greenhouse gases (GHGs), volcanic aerosol optical depth, aerosol
chemistry emissions and ozone (Eyring et al. 2016). Land-use
and land-cover forcing variations have also been implemented for ACCESS-ESM1.5. Most of the input forcing data
were supplied either directly from CMIP6 by input4MIPs (Meinshausen and Vogel 2016; Durack et al. 2018) or prepared by the UKMO for use in their HadGEM3-GC31-LL CMIP6 submission. Other forcings were determined as specified below."

"Idealised experiments in CMIP6, such as **1pctCO2** and **abrupt-4xCO2**, largely follow the **piControl**, with historical
data used in the **historical** and related experiments (such as **DAMIP**; Gillett et al. 2016) and the **amip** simulation. Other
MIPs provide or specify additional forcing data (e.g. ScenarioMIP; O’Neill et al. 2016) or protocols (e.g. **RFMIP**;
Pincus et al. 2016)."

"In general, we adopted the same forcing files for ACCESS-CM2 as were used for HadGEM3-GC3.1 (Sellar et al. 2020),
whereas ACCESS-ESM1.5 required further alterations to input data, including interpolation to the HadGAM2 grid, or
the use of separately prepared ancillary data as with land-use change forcings. The forcings used for the **PMIP** (Kageyama
et al. 2018) experiments performed with the ACCESS-ESM1.5 (**lig127k** and **midHolocene**) follow the PMIP4 protocols (Otto-Bliesner et al. 2017)."

#### 2.3.1 Solar variability

"For ACCESS-ESM1.5, the ... model spin up was initiated prior to release of CMIP6 protocols, therefore both the spin-up and all idealised experiments, including the **piControl** were performed using the CMIP5 solar constant of 1365.65 W m−2, as it was in the
CMIP5 versions of ACCESS. ACCESS-ESM1.5 does not utilise full spectral variations."

"Historical and future scenario solar variability was based on the historical reconstructions of the 1850–2014 period,
and projections of the 2015–2299 period, by Matthes et al. (2017). For ACCESS-ESM1.5, the CMIP6 TSI data were
adjusted by a constant 4.9 W m−2 offset in the **historical** and future simulations to match the CMIP5-style **piControl**
setup (Ziehn et al. 2020a)."

"All experiments except **PMIP** use orbital parameters corresponding to the year 2000. For **PMIP** experiments, Earth’s
orbital parameters (eccentricity, longitude of perihelion and obliquity) were adjusted to the estimated values of the Last
Interglacial and mid-Holocene periods (Berger and Loutre 1991; Otto-Bliesner et al. 2017). These orbital parameters
modulate the magnitude, and seasonal and latitudinal distribution of the incoming solar radiation."

#### 2.3.2 Stratospheric volcanic aerosol

"Stratospheric volcanic aerosol optical depths (AODs), originating from explosive volcanic events, are determined
from the zonal mean data of Arfeuille et al. (2014) and Thomason et al. (2018), with aerosol optical properties in
the solar (shortwave) and terrestrial (longwave) spectrum. As per the CMIP6 protocols, a climatology of the 1850–2014
period was used for all idealised experiments and future scenarios past 2025, with a smooth transition occurring in
2015–2024 between the 2014 values and the climatology."

"ACCESS-ESM1.5 and ACCESS-CM2 use different approaches for specifying stratospheric aerosols ... 
For ACCESS-ESM1.5, we derived AODs over four equal latitude bands from the simple 550 nm AOD data 
provided for use in CMIP6 (Ziehn et al. 2020a). A small offset was applied to account for the difference in 
the average AOD from CMIP6 and the CMIP5 data used for the ACCESS-ESM1-5 spin-up and **piControl**." 

#### 2.3.3 Well-mixed GHGs

"The GHG concentrations are included in ACCESS models as globally uniform annual mass mixing ratios. .... 
ACCESS-ESM1.5 uses CO2, CH4, N2O and separate values for CFC11, CFC12, CFC113, HCFC22, HFC125 and HFC134a, which together
account for 98% of the change in the historical radiative forcing (Meinshausen et al. 2017). In the **piControl**,
these values follow: CO2 = 284.317 ppm, CH4 = 808.25 ppb and N2O = 273.02 ppb. The GHG concentrations from
Meinshausen et al. (2017) were used for the **historical** and related experiments (such as **amip**), whereas for all future
scenarios the values from Meinshausen et al. (2020) were used. For **PMIP** experiments, the concentrations of CO2,
CH4 and N2O were adjusted to the estimated concentrations of the mid-Holocene and Last Interglacial (lig127k:
CO2 = 275 ppm, CH4 = 685 ppb and N2O = 255 ppb; midHolocene: CO2 = 264.4 ppm, CH4 = 597 ppb and
N2O = 262 ppb; Otto-Bliesner et al. 2017)."

"ACCESS-ESM1.5 was also used for CO2 emissions-driven simulations (such as **esm-historical**) in interactive mode, with
emissions prescribed by Hoesly et al. (2018). Emissions
sources were combined and released from the surface, following interpolation to the ACCESS-ESM1.5 grid and scaling
to ensure that total annual emissions agree with the CEDS project. All other GHG concentrations are prescribed for
ACCESS-ESM1.5 emissions-driven simulations." 

#### 2.3.4 Aerosol emissions (anthropogenic and natural)

Both ACCESS-CM2 and ACCESS-ESM1.5 use emissions of black carbon, organic carbon, sulfur dioxide, dimethyl sulfide
(DMS) and sea salt for determining optical depths from tropospheric aerosol. Sources of carbon emissions include anthropogenic fossil-fuel and biofuel burning (Hoesly et al. 2018),
as well as the forest biomass burning emissions of van Marle et al. (2017), as per CMIP6 protocols. Sulfur dioxide emissions
originate from both prescribed anthropogenic (Hoesly et al. 2018) and natural (volcanic degassing, calculated internally
by climatology) sources which act as a precursor to secondary sulfate aerosol, along with DMS emissions, which are simulated interactively using prescribed seawater DMS. Sea salt emissions are also simulated interactively in both models.
Biogenic and natural emissions are not supplied by CMIP6, and are implemented as in the setup of the UKMO CMIP6
models (Sellar et al. 2020), including a fixed monthly climatology of terpene emissions. Mineral dust is not
included in the aerosol schemes of either model, and is simulated separately using the six-bin mass-based scheme
of Woodward (2011)."

"... ACCESS-ESM1.5 uses the CLASSIC scheme of Bellouin et al. (2011b). Emission
files were adopted from the setup of the UKMO GC3.1 model simulations, and were used directly in ACCESS-CM2, but
ACCESS-ESM1.5 required regridding prior to use."

#### 2.3.5 Ozone

"Although some CMIP6 models simulate ozone, many prescribe ozone distributions. Both ACCESS configurations apply
prescribed monthly ozone concentrations with ... ACCESS-ESM1.5 using zonal means. This
input data originated from the ozone data sets of Morgenstern et al. (2017) for stratospheric ozone, and Checa-Garcia et al.
(2018) for tropospheric ozone, which were interpolated from pressure levels to hybrid height coordinates by the UKMO
(Sellar et al. 2020). For ACCESS-ESM1.5, further interpolation from 85 to 38 model levels was required."

"In ACCESS-CM2 simulations (except for piControl), an additional calculation was applied at each simulation year
in order to ensure that the prescribed ozone and model tropopause remain consistent as the tropopause height
changes with temperature. ... ACCESS-ESM1.5 has much lower vertical resolution about the tropopause and this adjustment
would have much less effect and is not included."

#### 2.3.6 Land use change and nitrogen deposition

"ACCESS-ESM1.5 uses a simple land-use scheme which allows for annual changes in tile fractions, and reallocates
carbon, nitrogen and phosphorus pools accordingly (Zhang et al. 2013; Ziehn et al. 2020a). Forcing data for changes in
vegetation fractions were derived from the Land-Use Harmonisation 2 (LUH2) dataset (Hurtt et al. 2017), which
were mapped onto the CABLE plant functional types used in the model."

"Nitrogen and phosphorus deposition forcings are used in all ACCESS-ESM1.5 simulations. Nitrogen deposition data are
provided by CMIP6 (Jones et al. 2016), whereas phosphorus deposition data (not provided in CMIP6) were adopted from
simulations of the predecessor of ACCESS-ESM1.5, ACCESS-ESM1, based on datasets used in Wang et al. 2010)."

#### 2.3.7 Atmosphere-only sea surface temperature and sea-ice cover forcings

"Sea surface temperatures (SSTs) and sea-ice concentrations are prescribed in the atmosphere-only **amip** simulations of the DECK, the data for which were derived from the input4MIPs datasets of Durack and Taylor (2017), and interpolated to the UM model grid and N96 land-sea fractional mask by the UKMO."

"These data were used in all ACCESS-ESM1.5 amip simulations, ..."

"The SST and sea-ice concentrations were also prescribed in all **RFMIP** experiments. Climatologies were calculated from
the first 50 years of the **piControl** experiment of each model. These were then interpolated to daily values, and adjusted
following the AMIP II boundary condition calculation of Taylor et al. (2000) to ensure that the interpolated monthly
means match the original climatology. No issues arose from these ancillary files, because they were internally consistent
with each of the models and their associated land-sea masks."
  