## Dec 3
### Updates and Announcements (5 minutes)
- Welcome:  

- Wins: 
  - CLM Tutorial.  Thanks to all who contributed.
  - CLM-FATES tag made.  Spinups are underway.
  - Erik: 30 years at NCAR!  Thanks for your contributions.

### Data Nugget: CESM3 data workflow (5 minutes)
  - We have too little disk space and too much data.  Redundant data is not really an option.
  - Proposal to:
    1. Create single variable timeseries; 
    2. CMORize (rename & change units).
    3. Regrid select variables from ne30 to 1 degree; &
  - CMORized & select CLM variables at native resolution WILL be saved. 

### AGU Sneak Peak
  - Daniel
  - Samar

## Oct 22
### Updates and Announcements (5 minutes)
- Welcome:  

- Wins: 
  - CLM-FATES is running in the PI control spin up of NorESM3!
  - riding bikes over fallen leaves is fun

- Announcements:
  - CLM Tutorial practical review, Nov 5 from 1-3 Mountain.  [Draft progress here](https://ncar.github.io/CLM-Tutorial/README.html)
  - Registration is closing soon for the [6th Annual Land Data Assimilation (DA) Community Virtual Workshop](https://gcc02.safelinks.protection.outlook.com/?url=https%3A%2F%2Faimesproject.org%2F6th-annual-land-data-assimilation-community-workshop%2F&data=05%7C02%7Candrew.fox%40NASA.GOV%7C18557fd864724b3e886808df2fa12576%7C7005d45845be48ae8140d43da96dd17b%7C0%7C0%7C639282041641492933%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=zWdW4ZeY8LRNYV1su%2F3INb6cEPvskSN7k2bQYg3AOPE%3D&reserved=0), taking place October 27–28, 2026. 
Please [Register Here](https://gcc02.safelinks.protection.outlook.com/?url=https%3A%2F%2Fforms.gle%2Fdsk98Rgpn2Rf2NUa6&data=05%7C02%7Candrew.fox%40NASA.GOV%7C18557fd864724b3e886808df2fa12576%7C7005d45845be48ae8140d43da96dd17b%7C0%7C0%7C639282041641519073%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=4lkx6wlHCbvuzOhv96b8b9xKpJqaC%2FOSoZLZWO7AU90%3D&reserved=0) by Friday, October 23, 2026.

### Data Nugget: CESM3 data workflow (10 minutes)
  - We have too little disk space and too much data.  Redundant data is not really an option.
  - Proposal to:
    1. Create single variable timeseries; 
    2. CMORize (rename & change units).
    3. Regrid from ne30 to 1 degree; &
  - CLM variables at native resolution won't be saved. 
  - Request to add meta-data on variable calculations from CMORized data.
  - Moving forward this may be a workflow for all CESM and CLM post processing.
  - How do we handle subgrid output that may not be in the CMORized data request?
    - Is there a detriment to regridding subgrid data?
    - Is there a risk to not saving data on the native resolution? 

### Jen Valentine (45 minutes):
  - Increasing diurnal temperature range in CLM, a comparison with field observations.



## Oct 8
### Updates and Announcements (10 minutes)
- Welcome:  

- Wins: 
  - Coupled model seems to have a stable climate, new land spinup underway

- Announcements:
  - CTSM 5.5 release branch coming soon (for CESM3 tag)
  - CLM tutorial Nov 16-19.
  - Land Model and Biogeochemistry WG meeting scheduled Feb 9-11, 2027
  - Is there any interest in preserving CLP_HIST output from CMIP6 runs?
    - If so, what's most important?

### Mozhgan shares results from new CONUS-CTSM experiments
- Website:  https://project.cgd.ucar.edu/projects/ctsm-conus/


## Sept 24
### Updates and Announcements (15 minutes)
- Welcome:  

- Wins: 
  - Naoki has balance checks passing for mizuRoute
     - This is a big accomplishment for getting mizuRoute as the default river model.
  - Adrianna's talk as part of the Nature Conservancy - NCAR series
  - Erik earned an On-the-Spot award from Bill Sacks for juggling various pieces for the CESM3 release (lately DATM).
    - PR with CDEPS/CMEPS updates for CPLHIST mode 
    - Thoughtfully uses the CLM6-CAM7 parameter file in an I case! 
  - Full CLM-U documentation is in the [tech note](https://escomp.github.io/CTSM/tech_note/Urban/CLMU_Tech_Note.html)!  
    - Sam Levis and Claude converted ~200 page word document with figures & formulas into the 21st century.
  - A/C dehumidification PR merged to master (default off), thanks Cathy & Keith 
  - Wetland branch merged to master (thanks Sean, Erik, & Sam L)
  - WIEMIP simulations completed & uploaded
     - 14 1% CO2 experiments (1850-2000)
     - 1 Historical experiment
     - 24 overshoot experiments (2024-2100)
   - TRENDY simulations completed and submitted
 
- Announcements:
  - CLM tutorial Nov 16-19.
  - Land Model and Biogeochemistry WG meeting scheduled Feb 9-11, 2027

### CESM3 update (10 minutes)
- beta10 tag made
- Land spinup completed (3x!) with CPL_HIST forcing
  - Details on LMWG_dev with links to [LDF plots](https://webext.cgd.ucar.edu/I1850/wetlands_CplHist_380_ne30_BgcCrop_180_pSASU/)
- Starting PI control runs

### Land Surface Model Summit 2 reflections (35 minutes)
[Link to slides](https://docs.google.com/presentation/d/1b_ZJqhkE0kXjeHdhXWAxOZn9NSEvHrcu6S31uvpjP_8/edit?usp=sharing)


## Aug 27
[Link to slides](https://docs.google.com/presentation/d/1kmLsOkhMjKP_4pUfl2My1IMR-EgkYzh3dICcvkXU3zk/edit?usp=sharing)
### Updates and Announcements (10 minutes)
- Welcome:  
   - Baptiste Wijas, Cary Institute & Microbe Net^Net

- Wins: 
   - Sam Levis earned an on-the-spot award for CESM Forum responses
   - Keith improved the Run_tower script to support BGC spinup at PLUMBER2 sites (latest tag: ctsm5.4.053)
   - 35 students registered for CLM tutorial
 
- Visitors, collaborators, and access to computing:
  - Challenges, issues, questions?  contact help@ucar.edu 
  - See also update to [NCAR GitHub Organization](https://docs.google.com/document/d/1rc53Q8OJ-hOfWOihtdsqd5F_zaJsPKXutNugiyA9QdQ/edit?tab=t.0#heading=h.5a7tzlr92i18)

### Baptiste shares (10 minutes)

### CLM and CESM development runs (20 minutes)
  - CESM status
  - CLM historical case  

### CLM tutorial planning (15 minutes)


---
## Aug 20
### Updates and Announcements (10 minutes)
- Round robin introductions for Anna

### Anna Trugman, TSS affiliate scientist and UCSB faculty shares research interests  


---
## Aug 13
### Updates and Announcements (10 minutes)
- Welcome:  

- Wins: 
   - Naoki ran CESM3-mizuRoute simulations!
   - Dave ran a CESM tutorial solo in Brazil
   - Sam R promoted to SE III.
 
- Announcement:
   - Anna Trugman from UCSB visiting next week.  Can people do a hike / meal one day?
   - CLM tutorial: November 16-19 [Registration link here](https://forms.gle/NLNtMTm74rwRiXnd7)

### Data nugget:
   - Latest CLM6 spinup ([LMWG_dev #174](https://github.com/NCAR/LMWG_dev/issues/174); Wetland branch w/ Sean's arctic phenology fix); thanks Sam L.
      - [LDF plots](https://webext.cgd.ucar.edu/I1850/wetlands.n04.ctsm5.4.044_f09BgcCrop_flat_174_pSASU_141_160_vs_ctsm5.4.CMIP7_ciso_ctsm5.3.075_f09_124_pSASU_141_160/ldf/website/index.html)
      - [ILAMB results](https://webext.cgd.ucar.edu/I1850/wetlands.n04.ctsm5.4.044_f09BgcCrop_flat_174_pSASU_141_160_vs_ctsm5.4.CMIP7_ciso_ctsm5.3.075_f09_124_pSASU_141_160/ilamb/index.html)

### ML-Canopy work
  - Zhiyi Zhou and Yan Chen, both at CSU will present and lead discussion


---
## July 9
### Updates and Announcements (10 minutes)
- Welcome:  

- Wins: 
   - Sam Rabin received an "On-the-Spot" award for spreading the documentation love
   - CESM tutorial
   - Updates / questions for CGD Leadership

- Announcement:
   - CLM tutorial: November 16-19 [Registration link here](https://forms.gle/NLNtMTm74rwRiXnd7)

### CESM Workshop & Tutorial reflections thoughts (10 minutes)

### Open floor
- ??
- [WIEMIP results](https://github.com/NCAR/LMWG_dev/issues/169) posted here


---
## June 11
### Updates and Announcements (10 minutes)
- Welcome:  

- Wins: 
   - Sam Rabin received a CISL Special Recognition _Award for Collaboration in Advancing CI/CD Across NCAR_

- Announcement:
   - CESM workshop next week
   - CLM tutorial: November 16-20
       - Cap 60 people?
       - No funding to support travel, lodging, ground transportation or food.
       - Will require ~$100 registration fee
 
### Data Nugget (10 minutes)
- CESM3 hist case + 1% CO2 results for WIEMIP
   - [ILAMB CESM3_dev runs](https://webext.cgd.ucar.edu/BLTHIST/b.e30_alpha08o.BHISTC_MTt4s.ne30_t232_wgx3.330_branch/_build_BHIST330/) vs CESM2 (thanks Keith!)
   - WIEMIP 1% CO2 runs [CTRL vs COU](https://webext.cgd.ucar.edu/I1850/wiemip_1pct/clm6_hh_ukesm_cou_1850_2000_vs_clm6_hh_ukesm_ctrl_1850_2000/website/) & 
[BGC vs RAD](https://webext.cgd.ucar.edu/I1850/wiemip_1pct/clm6_hh_ukesm_rad_1850_2000_vs_clm6_hh_ukesm_bgc_1850_2000/website/index.html)

### Nazanin Tavakoli 
- Using a machine learning algorithm to look at the mismatch between model and observations in evaporation–soil moisture regimes.


---
## May 21
### Updates and Announcements (10 minutes)
- Welcome:  
   - Carolina Corcuera, SOARS from Stony Brook
   - Je-Yu (Leo) Chou, CI-Compass
   - Nazanin Tavakoli, from GMU
   - Max Bouman, from DLR

- Wins: 

- Announcement:
   - Documentation Party III: Thursday, May 28

### Alice DuVivier
  - CESM 3 simulations with focus on polar BGC & Arctic geoengineering experiments
  - Interest in the LWMG?  Also, what land output should we save?

### Shuyue Li
   - Water use efficiency of real world vegetation and vegetation in CLM


---
## May 14
### Updates and Announcements (10 minutes)
- Welcome:  
- Wins: 
   - Will: NSC Allocation for WIE-MIP simulations awarded
   - Sam R: NASA Biocrust project funded!
   - CTSM PR #4000 made last week, which included a number of documentation PRs

- Announcement:
   - Documentation Party III: Thursday, May 28
   - [ADF for hillslope hydrology spinup](https://webext.cgd.ucar.edu/I1850/wetlands.n03.ctsm5.4.029_f09noCrop_HH_165/wetlands.n03.ctsm5.4.029_f09noCrop_HH_165_pSASU_1_180_vs_wetlands.n03.ctsm5.4.029_f09noCrop_flat_164_pSASU_1_180/website/html_img/mean_diag_RegionalClimo.html) vs. 'flat' model.
   - Next steps 1% CO2 (RAD, BGC & COU) experiments to diagnose TCRE

### Data nugget:
  - Postprocessing tips, including relevant variables: [Crops](https://github.com/ESCOMP/CTSM/issues/2494), [irrigation](https://github.com/ESCOMP/CTSM/issues/1640#issuecomment-4421899203), [above/belowground biomass](https://github.com/ESCOMP/CTSM/issues/3995)
   - Scripts, too! CTSM documentation vs. external repositories / workflows? 

### CLM6 simulations & papers
  - [Skeleton outline](https://docs.google.com/document/d/1TJHy0jYrpDxRyUBnTb-HXpNmYJp85PHmEas7hv_BwX8/edit?usp=sharing) 


----
## April 30
### Updates and Announcements (10 minutes)
- Welcome:  
- Wins: 
   - PR made to complete the FATES-CLM nitrogen coupling!
   - Documentation party 2 successful
   - WIEMIP runs with Hillslope hydrology look like a reality.
- Announcement:
   - CESM workshop June 15-17.  [Please register & present](https://www.cesm.ucar.edu/events/workshops/cesm).

### Data nugget:
  - How do we calculate crop yields in CESM 2.2? [Forum Post](https://bb.cgd.ucar.edu/cesm/threads/how-to-calculate-crop-yield-tonnes-ha-simulated-by-clm5.12130/#post-63893)

### Maoya Bassiouni 
- New water stress function with intermediate complexity between BTRAN and plant hydraulics.


---
## April 16
### Updates and Announcements (10 minutes)
- Welcome:  
- Wins: 
   - Documentation working session successful, thanks Erik, Sam, & Sam 
- Announcement:
   - Ying Sun new external co-chair
   - Documentation Collaboration II April 23 1-4.

### Land Predictability, initialization and ESPAT involvement, Meg. 
  - [Slides here](https://docs.google.com/presentation/d/1JxydqEvg-f9iwWvqEpT9V1oXb1EORchTiJ8LeD104vw/edit?usp=sharing)


----
## March 26
### Updates and Announcements (10 minutes)
- Welcome:  
- Wins: 
   - LMWG and BGCWG > 140 registered and > 40 talks
   - WIE-MIP funding awarded. Congratulations, Dave!

- Announcement:

### Data Nugget: 
- Generic Crops parameter choice

### Methane, hillslope and documentation
- Developing [slide deck is here](https://docs.google.com/presentation/d/1AemEKZreqs1EzC-2-rOn01AHuRSo30NgixwNX_G9Nlw/edit?usp=sharing).
- Rough methane calibration 
- Preliminary hillslope hydrology results
- Documentation updates


----
## Feb 12
### Updates and Announcements (10 minutes)
- Welcome:  
- Wins: 
   - LMWG and BGCWG > 100 registered and > 40 talks!  [Draft agenda posted](https://www.cesm.ucar.edu/events/working-groups/2026/land-bio) 
   - FATES one at a time paper led by Adrianna accepted in JAMES
- Announcement:
   - OK to be assigned as moderators for LMWG / BGCWG meetings? 

### Data Nugget: Katie Rocci - aligning field and model experiments

### CESM fire tunings and parameter discussion
  - [Slides](https://docs.google.com/presentation/d/1m3SNT_4kCsoeMILAk-h0bR6rkWVRGi41Z6FfbsWBtLQ/edit?usp=sharing)


----
## Feb 5
### Updates and Announcements (10 minutes)
- Welcome:  
- Wins: 
- Announcement:
  - Renewed parallel work session Weds Feb 11 2-4
  - (Hybrid, join to work on CTSM with others in same space to ask questions of)
  - (We will try a format of: 
      - Start with asking what you'll be working on
      - Everyone works in parallel on their thing
      - Ask questions of people in the room
      - Have a room for a small group to work on the same thing together if applicable
      - At the end talk about any small wins they made in progress for their task 
  - (Let us know how to make this useful/attractive for you to come)

### Data Nugget: Generic crop parameters
  - see github [issue #3659](https://github.com/ESCOMP/CTSM/issues/3659)
  - [discussion #3421](https://github.com/ESCOMP/CTSM/discussions/3421)

### Current status and ideas forward for land C cycle in CESM3
  - [slides](https://docs.google.com/presentation/d/1kqB6ewP7LINtWGKYQ_hHNABGZv1I0GTHC6Pr5oI1j3A/edit?usp=sharing)


----
## Jan 22
### Updates and Announcements (10 minutes)
- Welcome:  
- Wins: 
  - Keith's Dew PR merged
  - Sam L is testing a crop bug fix 
  - Greenland snow hole filled
  - CUPiD runs both LDF and ILAMB on regular grids [sample here](https://webext.cgd.ucar.edu/I2000/CUPID_test01/computed_notebooks/_build/html/lnd/LDF.html).  Tutorial development underway.

- Announcements:
  - LMWG Feb 24-26, [registration open](https://www.cesm.ucar.edu/events/working-groups/2026/land-bio)

### Fig 1 discussion
- [Slide](https://docs.google.com/presentation/d/1kR1MbbmLv-a76bRteZfzS7uRiDFblLpQ/edit?usp=sharing&ouid=110501992574177180138&rtpof=true&sd=true)
- You can see it in the [original publication.](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2018ms001583)


-----
## Jan 8
### Updates and Announcements (10 minutes)
- Welcome:  
- Wins: 
  - Baby Kate arrived, congrats to Ruth & Daniel!
  - Katie Rocci and Teagan King have both taken new positions
  - Katya's [paper on plant trait uncertainty out in New Phyt](http://dx.doi.org/10.1111/nph.70740)
  - 5.4 release tag, based on 5.4.002 (see [What's New in 5.4](https://github.com/ESCOMP/CTSM/blob/master/WhatsNewInCTSM5.4.md))
  - CESM alpha08a tag, based on 5.4.003 (Fire, crop, and PPE tunings)
  - Historical BGC-Crop simulations based on 5.4.004
  - FATES JSON parameter files in 5.4.005

- Announcements:
  - LMWG Feb 24-26, [registration open](https://www.cesm.ucar.edu/events/working-groups/2026/land-bio)

### Potpourri: questions and updates
  - [Evolving slide deck](https://docs.google.com/presentation/d/1qnQgTme3b-yytCuBTtgROgiAW2EMQlv9yf5rYOE0bZU/edit?usp=sharing)
