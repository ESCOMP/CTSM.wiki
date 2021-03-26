### The purpose of this page is to describe and document CTSM5.1 simulations as shown in this [chart](https://docs.google.com/presentation/d/14SrDTxDKupln1hzbFTaENSRbzQ1vCOMDLTTExn1g-wo/edit?usp=sharing)

**Common simulation attributes:**

* Code base: cesm2_3_alpha02c with PPE.n08_ctsm5.1.dev023
* Resolution: f19_g17 (f19_f19_mg17 for coupled cases)
* Historical configuration (except for F2000 simulations)
* CLM History Output: Standard h0, plus h1 for BGC containing pft-level output for 'TLAI','GPP','BTRANMN','Vcmx25Z'
* CLM Parameter File: ctsm51_params.c210217_kwo.c210222.nc (used in PPE project)

**Configurations (Forcing + Model):**

* GSWP3V1 + CLM5.0SP
* GSWP3V1 + CLM5.0BGC-Crop
* GSWP3V1 + CTSM5.1SP
* GSWP3V1 + CTSM5.1BGC-Crop
   > finidat = clm51_PPEn02ctsm51d021_2deg_GSWP3V1_leafbiomassesai_PPE3_1850pAD.clm2.r.2041-01-01-00000.nc
* GSWP3V1 + CTSM-FATESsp
* GSWP3V1 + CTSM-FATESnoComp
* CRUJRA + CLM5.0SP
* CRUJRA + CLM5.0BGC-Crop
* CRUJRA + CTSM5.1SP
* CRUJRA + CTSM5.1BGC-Crop
* F2000 + CAM6/CTSM5.1SP
   > --compset 2000_CAM60_CLM51%SP_CICE%PRES_DOCN%DOM_MOSART_SGLC_SWAV

   > finidat = clm51_PPEn02ctsm51d021_2deg_GSWP3V1_leafbiomassesai_PPE3_hist.clm2.r.2005-01-01-00000.nc
* F2000 + CAM6/CTSM5.1BGC-Crop
* F2000 + CAM6/CTSM-FATESsp
* F2000 + CAM6/CTSM-FATESnoComp
* FHIST + CTSM5.1SP
* FHIST + CTSM5.1BGC-Crop
* PLUMBER2 Towers + CLM5.0SP
* PLUMBER2 Towers + CTSM5.1SP
* PLUMBER2 Towers + CTSM-FATESsp
