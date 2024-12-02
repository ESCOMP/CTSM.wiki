# 2024 CTSM science meeting notes

# Dec 5
### Updates and Announcements (15 minutes)
- Welcome:

- Wins: 
  - Guoqiang got a job at Wuhan University, China.  Starting Feb 2025
  - Linnia completed the Latin hypercube experiment for CLM6 parameterization (3 M hours & >14 TB data)

- Announcements: 
  - All charges should go to P93300041, (the 641 account won't work)
  - Update on land parameterization & more
  - Coupled model updates, if needed?

### Data nugget (40 minutes)
- [Share 1-slide](https://docs.google.com/presentation/d/1nl1xB4dlV-FUGAjwFKoeXU0Cw_ryoBYiQ6caKxnVdfg/edit?usp=sharing) about what you'll be doing at AGU.


# Nov 14
### Updates and Announcements (5 minutes)
- Welcome:
  - Tom B, Univ of FL (maybe joining)

- Wins: 
  - Samar gave a nice presentation at the CGD exchange.

- Announcements: 
  - Continue spending on P93300641 project account through end of Nov., _we have some 'free' hours on derecho._
  - Starting Dec 1 all charges should go to P93300041, (the 641 account won't work)
  - Ideas for 1-slide highlight(s) from TSS for CGD Town Hall on Monday

### Data nugget (15 minutes)
- slightly longer, as I'd appreciate feedback on nitrogen fixation experiment [LMWG-dev discussion](https://github.com/NCAR/LMWG_dev/discussions/73) and [draft PR](https://github.com/ESCOMP/CTSM/pull/2869)

### Land model calibration: effects on the coupled system [Slides](https://docs.google.com/presentation/d/1emmbYYKIHJboW-j5M-loQiVv1dsqGuw_trgAVCJsBcc/edit?usp=sharing)
- See also [Claire's paper](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2024GL108372).


# Nov 7
### Updates and Announcements (5 minutes)
- Welcome:
- Wins: 
  - Bill with > 15 years at NCAR! [Bill's bio on sundog here](https://sundog.ucar.edu/page/9269)
  - Keith with > 25 years at NCAR!  [Keith's bio here](https://sundog.ucar.edu/page/9230)
  - Gordon with > 35 years at NCAR!  [Gordon's bio here](https://sundog.ucar.edu/page/9250)

### CLM6 updates, information sharing and idea exchange [Slides](https://docs.google.com/presentation/d/1LFDrnd9tDD1i8JMNp01YPP6Jbmv4q0l8QH3jaBsfsx0/edit?usp=sharing)
- CLM6 PPE
  - Github: [NCAR/ctsm6_ppe](https://github.com/NCAR/ctsm6_ppe)
  - Wiki: [Documentation](https://docs.google.com/document/d/1eLkpUUczugLLXmo9_NleE310kFDhN7xiUZpo19xBoWI/edit?usp=sharing)
  - [History tapes](https://docs.google.com/spreadsheets/d/1yyv_GCZW5rLhyamLEzFPo79yft9yBqS4fqQKeXDhUvw/edit?usp=drive_link)
- Crop model improvements
- CLM-FATES SP calibration
- CLM6 timeline for CESM3

# Oct 9
### Updates and Announcements (10 minutes)
- Welcome:
- Wins: 
  - CTSM 5.3 tag made!
  - Dust calibration and new land initial condition coming into CESM_beta04 tag 
  - Rosie part of 7 successful proposal teams!
  - Strategy Day seemed productive, Thanks Meg for organizing.

- Announcements & questions:

### Data Nugget (< 10 minutes):
- Danny Leung: Roughness, friction velocity and Z0MG diagnostic

### CTSM 5.3 historical simulations (40 minutes):
This discussion will lean heavily on results from the [latest historical run](https://github.com/NCAR/LMWG_dev/issues/69) that includes [diagnostics](https://webext.cgd.ucar.edu/I20TR/ctsm53n04ctsm52028_f09_hist/lnd/ctsm53n04ctsm52028_f09_hist_2004_2023-ctsm52026_f09_hist_2004_2023/setsIndex.html) 
and [ILAMB results](https://webext.cgd.ucar.edu/I20TR/ctsm53n04ctsm52028_f09_hist/lnd/_build_ctsm53n04ctsm52028_f09_hist/). 

On [this LMWG-dev discussion thread](https://github.com/NCAR/LMWG_dev/discussions/71) we can go over:
- Known issues
- Additional considerations
- Plan for PPE work and LWMG coordination
PPE team is now standing up two public github repositories under the NCAR organization to house PPE related code:
  - [ctsm6_ppe](https://github.com/NCAR/ctsm6_ppe) will be used for ensemble generating code, similar to the existing [CLM5PPE](https://github.com/djk2120/CLM5PPE) repo
  - [ctsm_ppe_analysis](https://github.com/NCAR/ctsm_ppe_analysis) will be used for tools to analyze PPE output, similar to the existing [ppe_tools](https://github.com/djk2120/ppe_tools)
PPE team will work on migrating and consolidating code to these new repos over the next few months.


# Sept 19
### Updates and Announcements (10 minutes)
- Welcome:
- Wins: 
  - Xueli, Andy, & Brett have a paper in JGR-B on [CLM-DART NASA ABoVE project](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2024JG008004).
  - Adrianna submitted TRENDY2024 simulations, with thanks to Daniel, Sean, Peter, Sam L, Keith, & others
  - "_Hand Calibrated, PPE informed_" parameterization [reduced biases in CLM5.3-CRUJRA](https://github.com/NCAR/LMWG_dev/issues/65) 
  - Two continents saved (nearly): 
    - [Soil properties in Africa](https://github.com/ESCOMP/CTSM/issues/2744)
    - [Antartica in CRUJRA runs](https://github.com/ESCOMP/CTSM/issues/2403#issuecomment-2352935148)
- Announcements & questions:

### Data Nugget (< 10 minutes):
- Peter Lawrence with an update on CESM2.1.5 HOPE experiments

### FATES Calibration Cascade Coordination (40 minutes):
[LINK to slides](https://docs.google.com/presentation/d/1tFdZSN8Qi2yFiBjM4mnaF1oXdNxlNaZ5TaBSSFi_xSc/edit?usp=sharing)
- Revisit Aspirational Plans
- Review Progress to Date
- Coordinate Activities for CLM6 release (or decide not to?)

# Sept 5
### Updates and Announcements (10 minutes)
- Welcome:
  - Betty Wörner, visiting TSS through November
  - Mahsa Khaneghahi, visiting Rachel McCrary

- Wins: 
  - CTSM5.3 tag nearly ready, now shooting for Monday

- Announcements & questions:
  - we should have long options for aerosols, ndep, etc for CRU-JRA forced runs that now go through 2022. Should we now extend (for a full year) or use SSP data?

### Data Nugget (< 10 minutes):
- [CTSM 5.3 initial conditions](https://github.com/NCAR/LMWG_dev/issues/65), thanks Sam L, Keith, Linnia, Sam R, Fang, & Erik.  Transient results next week.


### Mahsa Khaneghahi (40 minutes):
- Presents on work on snow and soil temperatures in NoahNP


# Aug 29
### Updates and Announcements (10 minutes)
- Welcome:
- Wins: 
  - :star: 300 :star: on the CTSM repo!
  - 4 tags in a week!  Go Sam R, Sam L & Erik

- Announcements:
  - Shooting for CTSM5.3 tag next week
  - Will have initial conditions and maybe historical results too!

- Data Nugget:
  - CUPiD *'Key Metrics'* look promising, hoping to build an LAI and ALT_Max page in too.

### CTSM5.3
- Evaluate transient runs.  Does LULCC seem OK?
- [Diagnostics here](https://webext.cgd.ucar.edu/I20TR/TRENDY2024_f09_clm60_S3.2004_2023-TRENDY2024_f09_ctsm52_1700-2023_20240813.2004_2023/setsIndex.html)

# Aug 22
### Updates and Announcements (10 minutes)
- Welcome:
- Wins: 
  - Linnia provided suggested parameter files updates to reduce biases with CRUJRA

- Announcements:
  - Last push before code freeze with initial conditions for CTSM5.3 tag to be made soon, [see LMWG-dev](https://github.com/NCAR/LMWG_dev/issues). 
    - Integrates minor updates to surface datasets with new fire code + parameterizations informed by CLM5 PPE.
    - Will not be compatible with CLM5.2 tags.
  - Developing an "online textbook" for running different flavors of single point cases.  Talk to Will & Danica if you want to learn more, contribute or test this out.

### CSL proposal
- LMWG allocation: 23 M core hours / year, 46 M hours total
- CMIP7 DECK experiments covered by CESM.
- Additional MIPS need to be covered by WGs
- Current costs for CESM3 are [estimated here](https://cseg.cgd.ucar.edu/timing/timings/#hide-all).  Briefly costs range wildly between:
  - Coupled model (Mid-top with ne30 grid and ocean BGC) 14000 PE-hrs/yr (12 y/day)
  - Land only spinup (1 degree, f09 grid BGC-Crop) 280 PE-hr/yr (160 yr/day).
  - Land only historical (1 degree, f09 grid BGC-Crop) 640 PE-hr/yr (72 yr/day). Hopefully this gets better...

- For round numbers, the means that for a 300 year simulation (without spinup) we're looking at: 
  - 4.2M PE hours for a fully coupled model and 
  - 200K PE hours for a land only simulation

Let's [fill out this sheet](https://docs.google.com/spreadsheets/d/1qy-fWd_g7QJ72epdSGDgoFJox_isahGVDm1jdVd9ii8/edit?usp=sharing) with experiments we think we'd like to request

# Aug 15
### Updates and Announcements (10 minutes)
- Welcome:
- Wins: 
  - Crop Calendar, Dust, MEGAN, and FATES tags all made
  - TRENDY and CTSM5.3 spinups and historical runs under way! ([see LMWG-dev](https://github.com/NCAR/LMWG_dev/issues))
- Announcements:
  - CSL proposal due soon.  What experiments do we want to support with LMWG allocation?
  - NSF [Dear Colleague Letter](https://www.nsf.gov/pubs/2023/nsf23151/nsf23151.jsp) on climate intervention and [upcoming workshop application](https://apply.knowinnovation.com/climateintervention/).

### Data Nugget (< 10 minutes) 
- Guoqiang Tang shares some of his recent hydrological calibration work

### Authorship discussion, expectations, and norms
- [Slides here](https://docs.google.com/presentation/d/18kzLeIHSPha-wWGzNrRlrW03_LIlp12yijly2nch-Ok/edit?usp=sharing)

# Aug 8
### Joint with PPE meeting
- Linnia [walked through these slides](https://docs.google.com/presentation/d/1tk45tE5X1U1rL8K_fDmOiEssgeF-zutKY50zKDWNhI0/edit?usp=drive_link) 
- Emphasized there will be more opportunities to provide input on the experimental design, parameters, tuning targets, etc.

# Aug 1
### Felix Jaeger gives an update on his work. 

# July 25
### Updates and Announcements (10 minutes)

- Welcome:

- Wins: 
  - Yifan got a job an SUNY-Buffalo
  - FATES-LUH2v2 on main, allowing for transient FATES cases.
  - MatrixCN tag made, closing out a PR from Feb 2019!!! (Yay, queue Hallelujah chorus... led by Erik)
  - Will and Liz have been married 20 years, family survived the 4 pass loop!
   (Erik added exclamation points!)

- Announcements:
  - Aleya is hiring a postdoc with the NOAA Global Monitoring Lab, [posting here](https://jobs.colorado.edu/jobs/JobDetail/CIRES-NOAA-Global-Monitoring-Laboratory-Carbon-Cycle-Modeling-Post-Doctoral-Associate/58006)
  - CMEPS has capability to run land and atmosphere on different grids
    - NorESM will likely use this capability
    - Suggesting CESM will not, which means we need to support post processing tools for CESM3 in CUPiD
    - Erik Note: although this capability exists we have NOT used nor tested it in CESM in quite some time there aren't grids for it now

### Planning and coordination for the rest of summer and fall (10 minutes) 
- Upcoming tags for _code chill_, [summarized in this doc](https://docs.google.com/document/d/10dBRgJQz7bDGvojL6XFRDCI0aQqTnFK8gexEVPvv22Y/edit?usp=sharing), with more details in [upcoming tags project board](https://github.com/ESCOMP/CTSM/projects/6)
- Dave, please clarify what is needed for science features after Aug 1?

### Data Nugget (< 10 minutes) 
- [Peter presents updates on CTSM5.3](https://docs.google.com/presentation/d/1v4vsEnamYqIwdJCW_H1MQCUC7VAM-1lY/edit?usp=sharing&ouid=110501992574177180138&rtpof=true&sd=true) surface data & 
- Discussion on new TRENDY datasets and content/timing with 5.3 tag (discussion may require extra time). 

### Coupled model simulation (15 minutes)
- [Diagnostics](https://webext.cgd.ucar.edu/BLTHIST/b.e23_alpha17f.BLTHIST.ne30_t232.098b/lnd/b.e23_alpha17f.BLTHIST.ne30_t232.098b_1995_2012-b.e21.BHISTcmip6.f09_g17.LE2-1001.001.1995-2014/setsIndex.html) of historical 098b vs. CESM2-LE member
- [ILAMB results](https://webext.cgd.ucar.edu/BLTHIST/b.e23_alpha17f.BLTHIST.ne30_t232.098b/lnd/_build_092Hist/), including 092, 098b, CESM2-LE & CESM2-CMIP6
- Notable features include: 
  - [high LAI](https://webext.cgd.ucar.edu/BLTHIST/b.e23_alpha17f.BLTHIST.ne30_t232.098b/lnd/_build_092Hist/EcosystemandCarbonCycle/LeafAreaIndex/AVHRR/AVHRR.html#AllModels) biases & 
  - [low permafrost extent](https://webext.cgd.ucar.edu/BLTHIST/b.e23_alpha17f.BLTHIST.ne30_t232.098b/lnd/_build_092Hist/HydrologyCycle/Permafrost/Brown2002/Brown2002.html#AllModels).

### Discussion, ideas, concerns (10-15 minutes)
  - Use of CRU-JRA as our 'default' datm dataset?  
    - which version?
  - Next steps, tuning!

# June 27
### Updates and Announcements (5 minutes)

- Welcome:

- Wins: 
  - Heather's [radiocarbon paper](https://www.science.org/doi/10.1126/science.adl4443) published in Science
  - Katie's baby born!

- Announcements:
  - LMWG development account (*641) overspent.  Migrate to Section or LMWG-production, check https://sam.ucar.edu/
 

### Data Nugget (< 10 minutes)
- Keith and Sam L share preliminary CESM3-hist results
  - [ILAMB results](https://webext.cgd.ucar.edu/BLTHIST/b.e23_alpha17f.BLTHIST.ne30_t232.092/lnd/_build_092Hist/) with 092
  - [Diagnostics](https://webext.cgd.ucar.edu/BLTHIST/b.e23_alpha17f.BLTHIST.ne30_t232.092/lnd/b.e23_alpha17f.BLTHIST.ne30_t232.092_1995_2012-b.e21.BHIST.f09_g17.CMIP6-historical.001.1995-2014/setsIndex.html)

### Martin Beland presents on multi layer canopy modeling


# May 30
### Updates and Announcements (5 minutes)

- Welcome:

- Wins: 
  - Naoki started making MOSART diagnostics for CUPiD!
  - Abby received funding for Coupled model PPE work!

- Announcements:
  - [CESM Workshop registration](https://www.cesm.ucar.edu/events/workshops/cesm), all need to register!
  - Science highlights, please [add slides here](https://docs.google.com/presentation/d/1dPORqLgfbqEuqEYF18q6HpVzg-_54C2BcNHecveK2nY/edit?usp=sharing) 

### Data Nugget (< 10 minutes)
- Felix Jäger

### Updates and compset conversation
- [Slides here](https://docs.google.com/presentation/d/1Wkx6U0xMqM5qgU527h0Pn2mfKgmbldnfTwZC1rbLQoQ/edit?usp=sharing)

# May 23
### Updates and Announcements (5 minutes)

- Welcome:
  - Hatim Geli, NMSU

- Wins: 
  - Stars over Avs in 6, go Meg!
  - Katie's soil paper accepted, JGR-B
  - Will's MIMICS-CN paper accepted, JAMES
  - Latest coupled model is running, and [Arctic veg](https://github.com/ESCOMP/CTSM/discussions/2011#discussioncomment-9509168) seems OK

- Announcements:
  - [CESM Workshop registration](https://www.cesm.ucar.edu/events/workshops/cesm), all need to register!
  - Science highlights, please send slides to Will & Dave, email to come.

### Data Nugget (< 10 minutes)
- Katya Jay

### Brett and Xueli 
- Discuss land initialization and DART.

# May 16
### Updates and Announcements (5 minutes)

- Welcome:

- Wins: 
  - [mizuRoute-Lake paper](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2022WR032400) out in WRR

- Announcements:

### Data Nugget (< 10 minutes)
- Daniel Kennedy

### Kachinga Silwimba 
- PhD student at Boise State Univ., ASP GVP visitor through end of May presents his work on 
- "History Matching with Gaussian Processes and Evidential Deep Neural Networks to Improve Total Water Storage Simulations in the Community Land Model"

# May 2

### Updates and Announcements (5 minutes)

- Welcome:
  - Ingrid Petry, visiting through AGU

- Wins: 
  - Linnia hired by LEAP!

- Announcements:
  - CESM workshop June 10-13 [request for talks open through Monday](https://www.cesm.ucar.edu/events/workshops/cesm)

### Data Nugget (< 10 min)
  - Introducing a new feature for our meetings
  - Quick opportunity to informally share work in progress.

### CESM3 Metrics
- [Slides with suggested metrics ](https://docs.google.com/presentation/d/1gWMiYikz3npQobWuptl70i2yntvdVtdV5rFGjt-g-I0/edit?usp=sharing)for evaluating CESM3 simulations. 

# April 25

### Updates and Announcements (5 minutes)

- Welcome:
- Wins: 
  - CTSM 5.2 tag made!

- Announcements:
  - CESM workshop June 10-13 [request for talks open through Monday](https://www.cesm.ucar.edu/events/workshops/cesm)

### ESPAT, role of the LWMG? 
- [Slides here](https://docs.google.com/presentation/d/1_3T6peJWe-AHVUWg-lFlqJMTcIaW9gqwlT7H7Q-4VFs/edit?usp=sharing)

# April 18

### Updates and Announcements (5 minutes)

- Welcome:
- Wins: 
  - CGR meeting in Arizona

- Announcements:
  - CESM workshop June 10-13 [request for talks open](https://www.cesm.ucar.edu/events/workshops/cesm)

### Touching base on several topics, [slides here](https://docs.google.com/presentation/d/17-_LdOARIGnBxiEs4pEAWd2SVpaFdy73hdlh8xISNDo/edit?usp=sharing)
  - Updates on SE progress for CESM3 (5 minutes)
  - CTSM5.2:  What you should know (5 minutes)
  - Tag naming conventions: drop ‘dev’ (5 minutes)

### PFT interactions in the PPE (30 minutes)

### ESP, role of the LWMG? (if time allows, likely to be continued...)


# April 4
### Updates and Announcements (5 minutes)

- Welcome:
- Wins: 
  - CTSM 5.2 nearly to main.
  - Katie's teaching at DU this quarter
  - Kristen Krumhardt is the new BGCWG internal co-chair

- Announcements:
  - < 70 days until the CESM Workshop, June 10-12
  - manage_externals to sunset before long, SE team will work to communicate this to the community

### Working Group Meeting Reflection (5 minutes)
- 150 registered, 41 presentation, > 50% grad student and postdoc
- Reflections & suggestions.
- Should we move to biennial winter WG meeting?
  - No, helpful for students, important for collaborators, helps set a deadline for community & opportunity to share / gather.

### CTSM tutorial: Energy and scheduling (5 minutes)

### ESM simulations,  Peter Lawrence 
- Interactive fire emissions and BVOC that's part of an NSF Growing Convergence Research project.
- [Slides here](https://docs.google.com/presentation/d/1HHTjEeZEeo0E5g20gbRdZLORyUmzafq4/edit?usp=sharing&ouid=110501992574177180138&rtpof=true&sd=true)


# Feb 22
### Updates and Announcements (5 minutes)

- Welcome:

- Wins: 
  - Cenlin's [CLM5-SNICAR paper](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2023MS003861) published.

- Announcements:
  - Check for softlinks to /glade/p in your working directories.
  
### Working Group Meeting (5 minutes)
- [Register for LMWG and BGCWG](https://www.cesm.ucar.edu/events/working-groups/2024/land-biogeochemistry).
- ~120 registered WG meetings next week, 40 in person + Tony asked for our agenda.
- [Moderators discussion](https://docs.google.com/document/d/13TuQrvfpeC-mmilBfbjo09Ts6CdKtf56/edit?usp=sharing&ouid=110501992574177180138&rtpof=true&sd=true).
  - [Resources](https://static1.squarespace.com/static/582cce42bebafbfc47a82b04/t/63b5bfe84d90036456a062aa/1672855534277/Inclusive+Scientific+Meeting+Guide+2023.pdf)
  - Discuss strategies for encouraging remote participation / engagement.

### FATES-SP calibration: Preliminary results (40 minutes)
  - [Slides here](https://docs.google.com/presentation/d/19AvxvRW92VbbIuiF_7b03Ik7ct7bIqnoeXkakXCi_-0/edit?usp=sharing)

# Jan 25
### Updates and Announcements (5 minutes)
- Welcome:

- Wins:
  - Isla's [VPD trend paper published in PNAS](https://doi.org/10.1073/pnas.2302480120)

- Announcements:
  - [Register for LMWG and BGCWG](https://www.cesm.ucar.edu/events/working-groups/2024/land-biogeochemistry).

- Questions: 
  - Anyone using SSP1-1.9, SSP4-6.0, SSP5-3.4 surface data for >CTSM5.2 tags?

### CLM6 / CESM3 timeline and milestones
  - [Project board #40](https://github.com/ESCOMP/CTSM/projects/40)
  - [Slides for discussion can be seen here](https://docs.google.com/presentation/d/1YKVfOVrLpy1l8gcGJN98COx3ZkePwBPtNzHXwL8oDwo/edit?usp=sharing).


# Jan 11
### Updates and Announcements (5 minutes)
- Welcome:

- Wins:
  - Tillage and residue removal on main (Sam R, Mike G, Danica L)
  - MatrixCN up to dev159 (Sam L, Chris, Erik & more)
  - FATES-LULCC v1 on main (Greg, Charlie)
  - FATES 2-stream radiation (nearly) on main (Ryan)
  - Functional global transient hillslope runs (Sean)

- Announcements:
  - LMWG and BGCWG [registration open](https://www.cesm.ucar.edu/events/working-groups/2024/land-biogeochemistry).
  - CESM [tutorial applications](https://www.cesm.ucar.edu/events/tutorials/cesm/apply) open until Feb 4.

- Agenda organization / formatting.  Github vs. Google

### Updates on dead arctic vegetation & new Derecho baselines
 - [Slide linked here](https://docs.google.com/presentation/d/1f-1_rcfTFzglgVNPpiFfki6jdVjNohsxYLCDTyz23n0/edit?usp=sharing)

### Fang Li on:
 - Fire model development and calibration
 - Ozone plant damage work (see [PR draft 2303](https://github.com/ESCOMP/CTSM/pull/2302)) 
