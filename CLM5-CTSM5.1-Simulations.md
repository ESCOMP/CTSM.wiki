### The purpose of this page is to describe and document CLM5/CTSM5.1 simulations shown in this [chart](https://docs.google.com/presentation/d/14SrDTxDKupln1hzbFTaENSRbzQ1vCOMDLTTExn1g-wo/edit?usp=sharing)

**Common simulation attributes:**

* Code base: cesm2_3_alpha02c with PPE.n08_ctsm5.1.dev030
* Resolution: f19_g17 (f19_f19_mg17 for coupled cases)
* Historical configuration (except for any spinups required and F2000 simulations)
* No carbon isotopes?
* CLM History Output: Standard h0, plus h1 for BGC containing pft-level output for 'TLAI','GPP','BTRANMN','Vcmx25Z'
* CLM Parameter File: ctsm51_params.c210217_kwo.c210222.nc (used in PPE project)

**Configurations (Forcing + Model):**

* GSWP3V1 + CLM5.0SP
   > --compset HIST_DATM%GSWP3v1_CLM50%SP_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > finidat = clmi.I1850Clm50Sp.0181-01-01.0.9x1.25_gx1v7_simyr1850_c200806.nc
* GSWP3V1 + CLM5.0BGC-Crop
   > --compset HIST_DATM%GSWP3v1_CLM50%BGC-Crop_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > finidat = clmi.I1850Clm50BgcCrop.1366-01-01.0.9x1.25_gx1v6_simyr1850_c190312.nc?? (This still comes out of the box incorrectly (clmi.I2000Clm50BgcCrop.2011-01-01.1.9x2.5_gx1v7_gl4_simyr2000_c190312.nc) - Issue #1193)
* GSWP3V1 + CTSM5.1SP
   > --compset HIST_DATM%GSWP3v1_CLM51%SP_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > Restarts at years 1979 and 2000 for F2000 and FHIST simulations

   > finidat = clm51_PPEn02ctsm51d021_2deg_GSWP3V1_leafbiomassesai_PPE3_1850pAD.clm2.r.2041-01-01-00000.nc
* GSWP3V1 + CTSM5.1BGC-Crop
   > --compset HIST_DATM%GSWP3v1_CLM51%BGC-Crop_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > Restarts at years 1979 and 2000 for F2000 and FHIST simulations

   > finidat = clm51_PPEn02ctsm51d021_2deg_GSWP3V1_leafbiomassesai_PPE3_1850pAD.clm2.r.2041-01-01-00000.nc
* GSWP3V1 + CTSM-FATESsp

   > --compset HIST_DATM%GSWP3v1_CLM51%FATES_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > finidat = 

   > FATES SP namelist switch?
* GSWP3V1 + CTSM-FATESnoComp

   > --compset HIST_DATM%GSWP3v1_CLM51%FATES_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 1850-2014

   > Fixed GSWP3V1 (QBOT)

   > finidat = 

   > FATES noComp namelist switch?
* CRUJRA + CLM5.0SP
   > NO CRUJRA Support Yet

   > 1850-2014

   > New spinup needed
* CRUJRA + CLM5.0BGC-Crop
   > NO CRUJRA Support Yet

   > 1850-2014

   > New spinup needed

* CRUJRA + CTSM5.1SP
   > NO CRUJRA Support Yet

   > 1850-2014

   > New spinup needed
* CRUJRA + CTSM5.1BGC-Crop
   > NO CRUJRA Support Yet

   > 1850-2014

   > New spinup needed
* F2000 + CAM6/CTSM5.1SP
   > --compset 2000_CAM60_CLM51%SP_CICE%PRES_DOCN%DOM_MOSART_SGLC_SWAV_SIAC_SESP

   > 2000

   > finidat = clm51_PPEn02ctsm51d021_2deg_GSWP3V1_leafbiomassesai_PPE3_hist.clm2.r.2005-01-01-00000.nc
               OR From Year 2000 of New GSWP3V1 + CTSM5.1SP Historical
* F2000 + CAM6/CTSM5.1BGC-Crop
   > --compset 2000_CAM60_CLM51%BGC-Crop_CICE%PRES_DOCN%DOM_MOSART_SGLC_SWAV_SIAC_SESP

   > 2000

   > finidat = clm51_PPEn02ctsm51d021_2deg_GSWP3V1_leafbiomassesai_PPE3_hist.clm2.r.2005-01-01-00000.nc
               OR From Year 2000 of New GSWP3V1 + CTSM5.1BGC-Crop Historical
* F2000 + CAM6/CTSM-FATESsp
   > --compset 2000_CAM60_CLM51%FATES_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 2000

   > finidat = 

   > FATES SP namelist switch?
* F2000 + CAM6/CTSM-FATESnoComp
   > --compset 2000_CAM60_CLM51%FATES_SICE_SOCN_MOSART_SGLC_SWAV_SIAC_SESP

   > 2000

   > finidat = 

   > FATES noComp namelist switch?
* FHIST + CTSM5.1SP
   > --compset HIST_CAM60_CLM50%SP_CICE%PRES_DOCN%DOM_MOSART_CISM2%NOEVOLVE_SWAV_SIAC_SESP

   > 1979-2014

   > finidat = clm51_PPEn02ctsm51d021_2deg_GSWP3V1_leafbiomassesai_PPE3_hist.clm2.r.1989-01-01-00000.nc
               OR From Year 1979 of New GSWP3V1 + CTSM5.1SP Historical
* FHIST + CTSM5.1BGC-Crop
   > --compset HIST_CAM60_CLM50%BGC-Crop_CICE%PRES_DOCN%DOM_MOSART_CISM2%NOEVOLVE_SWAV_SIAC_SESP

   > 1979-2014

   > finidat = clm51_PPEn02ctsm51d021_2deg_GSWP3V1_leafbiomassesai_PPE3_hist.clm2.r.1989-01-01-00000.nc
               OR From Year 1979 of New GSWP3V1 + CTSM5.1BGC-Crop Historical
* PLUMBER2 Towers + CLM5.0SP
   > COMPLETE - Output at /glade/p/cgd/tss/people/oleson/PLUMBER2
* PLUMBER2 Towers + CTSM5.1SP
* PLUMBER2 Towers + CTSM-FATESsp
