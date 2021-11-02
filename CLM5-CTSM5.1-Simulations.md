### The purpose of this page is to describe and document CLM5/CTSM5.1 simulations shown in this [chart](https://docs.google.com/presentation/d/14SrDTxDKupln1hzbFTaENSRbzQ1vCOMDLTTExn1g-wo/edit?usp=sharing)

**Common simulation attributes:**

* Code base for CLM/CTSM SP and BGC-Crop cases: cesm2_3_alpha02c with PPE.n08_ctsm5.1.dev030
* Code base for CLM/CTSM FATES cases: ??
* Resolution: f09_g17 (f09_f09_mg17 for coupled cases)
* Use CNMatrix method for BGC-Crop spinups
* Historical configuration (except for any spinups required and F2000 cases)
* Carbon isotopes ON for BGC-Crop cases
* History Output: CMIP6 output streams (extra output for F2000 cases [boundary layer, diurnal cycles, etc.]) 
* CTSM5.1 Parameter File: ctsm51_params.c210217_kwo.c210222.nc (used in PPE project)
* CLM5.0 Parameter File: clm50_params.c210217.nc (default in ctsm5.1.dev030)
* Economy Queue

**Diagnostics for the completed simulations below are [here](https://www.cgd.ucar.edu/tss/clm/diagnostics/clm5.0_ctsm5.1/index.html):**

**Configurations (Forcing + Model):**

* GSWP3V1 + CLM5.0SP (clm50sp_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_hist; **COMPLETE**)
   > --compset HIST_DATM%GSWP3v1_CLM50%SP_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > New spinup required (clm50sp_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850spin, 120 years)

   > finidat = clm50sp_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850spin.clm2.r.0121-01-01-00000.nc

   > Restarts at years 2000 and 1979 for F2000 and FHIST simulations
* GSWP3V1 + CLM5.0BGC-Crop (clm50_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_hist; **COMPLETE**)
   > --compset HIST_DATM%GSWP3v1_CLM50%BGC-Crop_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > New spinup required (clm50_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850AD w/RESEED -> clm50_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850SASU -> clm50_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850pSASU)

   > finidat = clm50_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850pSASU.clm2.r.0081-01-01-00000.nc

   > Restarts at years 2000 and 1979 for F2000 and FHIST simulations
* GSWP3V1 + CTSM5.1SP (ctsm51sp_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_hist; **COMPLETE**)
   > --compset HIST_DATM%GSWP3v1_CLM51%SP_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > New spinup required (ctsm51sp_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850spin, 120 years)

   > finidat = ctsm51sp_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850spin.clm2.r.0121-01-01-00000.nc

   > Restarts at years 2000 and 1979 for F2000 and FHIST simulations
* GSWP3V1 + CTSM5.1BGC-Crop (ctsm51_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_hist; **COMPLETE**)
   > --compset HIST_DATM%GSWP3v1_CLM51%BGC-Crop_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > New spinup required (ctsm51_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850AD w/RESEED -> ctsm51_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850SASU -> ctsm51_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850pSASU)

   > finidat = ctsm51_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_1850pSASU.clm2.r.0081-01-01-00000.nc

   > Restarts at years 2000 and 1979 for F2000 and FHIST simulations
* GSWP3V1 + CTSM5.1-FATESsp

   > --compset HIST_DATM%GSWP3v1_CLM51%FATES_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > finidat = ?

   > FATES SP namelist switch?
* GSWP3V1 + CTSM5.1-FATESnoComp

   > --compset HIST_DATM%GSWP3v1_CLM51%FATES_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > finidat = ?

   > FATES noComp namelist switch?
* CRUJRA + CLM5.0SP
   > POSTPONED

   > NO CRUJRA Support Yet

   > 1850-2014

   > New spinup needed
* CRUJRA + CLM5.0BGC-Crop
   > POSTPONED

   > NO CRUJRA Support Yet

   > 1850-2014

   > New spinup needed

* CRUJRA + CTSM5.1SP
   > POSTPONED

   > NO CRUJRA Support Yet

   > 1850-2014

   > New spinup needed
* CRUJRA + CTSM5.1BGC-Crop
   > POSTPONED

   > NO CRUJRA Support Yet

   > 1850-2014

   > New spinup needed
* F2000 + CAM6/CLM5.0SP

   > POSTPONED

   > --compset 2000_CAM60_CLM50%SP_CICE%PRES_DOCN%DOM_MOSART_SGLC_SWAV_SIAC_SESP

   > 2000

   > finidat = From Year 2000 of GSWP3V1 + CLM5.0SP Historical (clm50sp_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_hist.clm2.r.2000-01-01-00000.nc)
* F2000 + CAM6/CTSM5.1SP

   > POSTPONED

   > --compset 2000_CAM60_CLM51%SP_CICE%PRES_DOCN%DOM_MOSART_SGLC_SWAV_SIAC_SESP

   > 2000

   > finidat = From Year 2000 of GSWP3V1 + CTSM5.1SP Historical (ctsn51sp_cesm23a02cPPEn08ctsm51d030_1deg_GSWP3V1_hist.clm2.r.2000-01-01-00000.nc)
* FHIST + CAM6/CLM5.0SP (cam6clm50sp_cesm23a02cPPEn08ctsm51d030_1deg_hist; **COMPLETE**)

   > --compset HIST_CAM60_CLM50%SP_CICE%PRES_DOCN%DOM_MOSART_CISM2%NOEVOLVE_SWAV

   > 1979-2014

   > finidat = From Meg's f.e21.FHIST.f09_f09_mg17.CESM2-NoDrySoilLayer.001 (f.e20.FHIST.f09_f09.cesm2_1.001_v2.clm2.r.1979-01-01-00000.nc)
* FHIST + CAM6/CTSM5.1SP (cam6ctsm51sp_cesm23a02cPPEn08ctsm51d030_1deg_hist; **COMPLETE**)

   > --compset HIST_CAM60_CTSM51%SP_CICE%PRES_DOCN%DOM_MOSART_CISM2%NOEVOLVE_SWAV

   > 1979-2014

   > finidat = From Meg's f.e21.FHIST.f09_f09_mg17.CESM2-NoDrySoilLayer.001 (f.e20.FHIST.f09_f09.cesm2_1.001_v2.clm2.r.1979-01-01-00000.nc)
* F2000 + CAM6/CTSM-FATESsp
   > SMOKE TEST
   > --compset 2000_CAM60_CLM51%FATES_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 2000

   > finidat = 

   > FATES SP namelist switch?
* F2000 + CAM6/CTSM-FATESnoComp
   > SMOKE TEST
   > --compset 2000_CAM60_CLM51%FATES_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 2000

   > finidat = 

   > FATES noComp namelist switch?
* FHIST + CTSM5.1BGC-Crop
   > POSTPONED

   > --compset HIST_CAM60_CLM50%BGC-Crop_CICE%PRES_DOCN%DOM_MOSART_CISM2%NOEVOLVE_SWAV_SIAC_SESP

   > 1979-2014

   > finidat = From Year 1979 of New GSWP3V1 + CTSM5.1BGC-Crop Historical
* PLUMBER2 Towers + CLM5.0SP
   > COMPLETE - Output at /glade/p/cgd/tss/people/oleson/PLUMBER2
* PLUMBER2 Towers + CTSM5.1SP
* PLUMBER2 Towers + CTSM-FATESsp
