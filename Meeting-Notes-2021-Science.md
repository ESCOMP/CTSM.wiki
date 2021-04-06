# 2021 CTSM science meeting notes

# April 8
### Bill and Danica lead a [discussion on grid cell averaging](https://github.com/ESCOMP/CTSM/issues/1297)

### Katie leads a [discussion on ESDS goals](https://ncar.github.io/esds/) which likely will include development of new python-based diagnostics packages for CESM component models.
- This will be a bottom-up effort.
  - Funding  / people / time spring to mind as issues
  - Maybe NCAR-NEON activity will be a good place to start!
 
- CAM Diagnostics - Brian Mederios 
  - https://github.com/NCAR/CAM_diagnostics
  - Working on replacing csh script using NCL scripts (dates to 2001) & improving modularity using Python
  - Makes use of YAML files for configuration
  - Part of broader effort - focused on atmosphere, can extend to larger scale
  - Hopefully be helpful to other components
  - Make our focus on the calculations
  - Link to PDF of presentation: https://www.dropbox.com/s/no9ob9yca85l1er/diagnostics_esds.pdf?dl=0
- POP-tools
  - https://github.com/NCAR/pop-tools/

# March 25
### Ronny Meier introduces project on roughness lengths for deciduous vegetation [#1316]((https://github.com/ESCOMP/CTSM/issues/1316)

# March 11, 2021
### LMWG discussion 
 - [ ] Congratulations to Yue and Inne, 2021 Slater Award winners
 - [ ] Surprises, thoughts, or recollections?
 - [ ] Considerations for CESM Workshop: Panel based discussions around themes (e.g.):
  - Discussion questions before meeting
  - Series of lightening talks from (invited?) speakers:
  - Themes: 
    - natural disturbance (fire, windthrow, drought)
    - management (managed forests, agriculture)
    - land-hydrology connections
    - land-atmosphere interactions

### Updates on PPE and CTSM5.1 tag(s).
- CTSM5.1.0 tag will also rename `master` to `main`

### Discussion of [CTSM5.1 simulations](https://docs.google.com/presentation/d/14SrDTxDKupln1hzbFTaENSRbzQ1vCOMDLTTExn1g-wo/edit?usp=sharing)

### Crowd Sourcing model diagnostics
- do we pass the 'eye' test  Dave, for Nate and ILAMB

### Web page(s): Keith.

# Feb 11, 2021
### Simulating [DOM fluxes in CTSM](https://github.com/ESCOMP/CTSM/issues/1216), Devaraju

### Updates on PPE tag & state of CTSM5.1 simulations

### Planned simulations with CTSM5.1
* Land only big leaf & FATES reduced complexity modes.
  - Reduced complexity FATES needs to be integrated [PR 1182](https://github.com/ESCOMP/CTSM/pull/1182).
  - For transient LULCC we need the raw LUH2 data brought in as streams files [#1077](https://github.com/ESCOMP/CTSM/issues/1077).
* CESM-FATES smoke test (waiting for FATES-SP + CESM2.2.beta02 tag)

### LMWG meeting 


# Jan 28, 2021
### Brainstorming ideas for land contributions to CESM2-LENS
* Brainstorming [JamBoard](https://jamboard.google.com/d/1P1iUmSjXhR2MtqAJ_hvRG49AxqioKg6aZnjPcMSV51g/edit?usp=sharing)
* Pages are organized to show:
  - Mature work (Keith and Ryohei's work at Pusan),  
  - Topics / analyses that are (relatively) developed,
  - Idea for additional analyses,  
  - Additional Questions & Requests &  
  - A quick look at some data (very preliminary).
* Please contribute ideas and thoughts to the JamBoard & contact Keith R. if interested in pursuing a topic in greater depth.   

# Jan 14, 2021
### Updates
* LMWG and BGCWG meetings Feb 23-25, 2021. https://www.cesm.ucar.edu/events/wg-meetings/2021/land.html
* Biomass heat storage PR to CTSM5.1
  - Stocking density as new CLM5.1 parameter
  - FATES integration beginning
* Community simulations of CESM2 with forcing from CESM1-LENS runs. 
  - Investigate the relative role of forcing changes versus model structural changes in the differences between CESM2 CMIP6 runs and the CESM1-LENS runs. 
  - Marika and Cecile are considering putting together an overview paper that describes these runs with a few key results. 
  - Interest in contributing to paper or analyzing results?
* CESM2-LENS simulations, discussion at 4 MST Jan 28.

### Isla's findings on improved wintertime temperature variability
* Update from Fall 2020, related to snow density!

### WUE diagnostics
* Daniel introduces different flavors and how to calculate them