# 2021 CTSM science meeting notes
# Aug 26
## CLM / CTSM Accomplishments 
Examples of fields where CESM, since its inception, had a profound impact on, changing the course of that particular field, leading to breakthrough science with major / broad impacts including on society. Ideally, CESM should be the first to recognize the importance of these efforts, leading them, and showing its breakthrough impacts.  
- _For each such topic, a slide is requested stating the importance of the work and its impacts. If you can provide such a topic and its slide, please send them my way by 31 August._
- [This figure from Rosie & Charlie's paper ](https://docs.google.com/presentation/d/1ob0OWoynj224lNoO5P9LYuG87GXrgJXhIWpgWX53At0/edit?usp=sharing) may help spark discussion.

## CTSM website

# Aug 12
## Announcements
- Welcome
  - Katya Jay, postdoc coming to CU Boulder
  - Dan Muccio, graduate student at Michigan
  - Others
- CTSM tutorial 
  - May 23-27, 2022

## NEON collaboration and developing single point capabilities in CTSM 


# July 14
## Announcements
- CTSM tutorial 
  - in person, suggested May/June 2022
- MIP and other support
  - TRENDY: Data just posted Daniel, will figure out what needs to happen here?
  - SMYLE: Steve wants to run near term forecast with CESM2, with components initialized through May 2021.  Sean's started this process and we need to coordinate next steps.
  - ISIMIP and RECCAP simulations that Wim and Dev have volunteered to help with are using input data from GFDL. I'm assuming they're doing these simulations on their own machines and should generate their own input data, but maybe Sean's script can help with this?  Hopefully this is one we can provide with minimal support...

## CESM2-LE results
- Will presents preliminary results on 21st century changes in snow, runoff, and growing season length

# July 1
## Joe Hamman presents on his work at [CarbonPlan](https://carbonplan.org/) 

# May 20
## Announcements
 - CESM Workshop.  Registration still open for attendance.

## Updates: [FATES-SP, Rosie](https://docs.google.com/presentation/d/1liOyKR5WoAOnJtXj9ph4NegHz3PM89MX9IM7f1aAWx8/edit#slide=id.p)
 - FATES-SP mostly working with PR to FATES-main pending
 - CLM5-SP != CLM-FATES-SP: Fast gas exchange has diverged since 2012. (LUNA, Medlyn, acclimation, etc).
 - Unwinding these changes makes the models look more similar, but FATES also requires consideration of:
    - Crops
    - SAI bug
    - leaf layers & direct vs diffuse light
  - Long term, this raises questions about how we maintain the duplication / redundancies of photosynthesis code in CTSM and FATES.
    - How does the whole system work when you 'roll forward' the CTSM and FATES codes, 
    - Especially when Big-Leaf is used for crops and FATES is used for natural vegetation?
    - Are we close enough to having an efficient FATES code that can replace the big leaf radiation scheme? This may require a big-leaf implementation in FATES. 
 
## Updates: Hillslope model, Sean
  - Previously implemented:
    - Slope and aspect affects on radiation has been implemented.
    - Soil thickness can also vary based on slope position, aspect, etc.
    - Elevation-based temperature downscaling 
  - New elevation-based temperature downscaling 
  - Remapping from 16 column hillslope simulation to high resolution shows spatial structure within each grid.
  - Now trying to maintain large scale relationships using irregular grids / mesh


# May 6
## Announcements
#### Computing resources, are there community projects we should saving this for, or consider donating hours to CESM testing?
- 8.4 million on LMWG Prod (93300041) 10/31
- 2.4 million on LMWG Dev (93300641) 10/31
- 2.7 million on TSS (08010000) 9/30

#### Obligations and Requests
- 1M  PPE for 1-at at time
- 1M+ PPE for latin hypercube
- Trendy (try running 0.5 degree?) & other MIP requests
- Meg & climate process team
- Claire & Abby, CAM-CLM perturbed simulations
- Jackie, tropical FATES & Fire
- 400k Sanjiv for high res. 
- 1.5M Peter for
- 500k Andy Newman, CTSM high resolution calibration on NNA project.
- 500k Andy Wood, CTSM and S2S predictions (if needed)
- Polly Boutte, regional FATES simulations
- Andy Fox & Xuli, Global DA on LAI
- Danica, Crops & clouds AMIP runs  
- Rosie, FATES calibration efforts (2.5 M on CSL allocation)

# April 22
## Katie leads a [discussion on ESDS goals](https://ncar.github.io/esds/) which likely will include development of new python-based diagnostics packages for CESM component models.
### [Slides are here](https://drive.google.com/file/d/1BGOuGiOVgH-dlkxRczgWheCd_pS1QJ8W/view?usp=sharing)

- This will be a bottom-up effort.
  - Funding  / people / time spring to mind as issues
  - Maybe NCAR-NEON activity will be a good place to start!

### Example projects for reference 
- CAM Diagnostics - Brian Mederios, Jesse Nusbaumer and Cecile Hannay
  - https://github.com/NCAR/CAM_diagnostics
  - Working on replacing csh script using NCL scripts (dates to 2001) & improving modularity using Python
  - Makes use of YAML files for configuration
  - Part of broader effort - focused on atmosphere, can extend to larger scale
  - Hopefully be helpful to other components
  - Make our focus on the calculations
  - Link to PDF of presentation: https://www.dropbox.com/s/no9ob9yca85l1er/diagnostics_esds.pdf?dl=0
- POP-tools
  - *Tools to support analysis of POP2-CESM model solutions with xarray*
  - https://github.com/NCAR/pop-tools/
  - Work is a broad effort by various members of the OMWG and CISL.
- POP HiRes Analysis 
  - *Building a set of tools for analyzing BGC output in a high-resolution POP run*
  - https://github.com/marbl-ecosys/HiRes-CESM-analysis 
  - Effort is led by Mike Levy, Keith Lindsay, Anderson Banihirwe, and Matt Long. 

### LMWG opportunities
- CTSM-py https://github.com/NCAR/ctsm_python_gallery, 
  - A place to put sample workflows and tools that use CTSM model output
- PPE-tools - Daniel Kennedy, Katie Dagon (under development) 
  - Tools to support scripting and analysis of the CLM5 perturbed parameter ensemble (PPE)
- NCAR-NEON
- LMWG diagnostics?

# April 15
### CESM Workshop, Virtually 14 - 17 June 2021
- LMWG 3.5 hours Tues. morning
- [x] Overview presentation (this is expected, helpful)?
- Topical discussions centered on: 
  - Disturbance and Management
    - **Fire** - Charlie Koven - probabilistic vs prognostic method of handling fire and impacts
    - **Agriculture**
  - Interactions and Feedbacks
    - **Hillslope Hydrology**
    - **Mizuroute**?
    - **FATES-SP** - priorities and progress, results?
    - **NEON simulations**
- Series of <5 minute lightning talks (~6 talks per topic)
- [x] Coordination committee
  - Jackie, Rosie, Peter, Charlie, Negin, Sanjiv, Adrianna, Stefanie
- [x] Invited talks only? welcome poster presentations (some of which may be elevated to main session)
  - moderated discussion with guiding questions
  - single slide introduction to posters?

### Energy closure issue, Martyn Clark

 
# April 8
### Bill and Danica lead a [discussion on grid cell averaging](https://github.com/ESCOMP/CTSM/issues/1297)

**[Link to slides from this discussion](https://drive.google.com/file/d/15AZOUGg5WzEbzsaJzeJ7-62J4PVesndc/view?usp=sharing)**

#### Background
- Sparked by discussion regarding history fields related to ozone code.
- How does grid cell averaging (from subgrid, e.g., column or patch level, especially when a variable is not calculated on some land units)?
  - extensive vs. intensive quantities (gC/m2 vs. K)
- How do users generate regional or global averages, especially with some fraction of a grid cells has land units w/ no values.
  - Should be weighted by fraction of grid cell that a quantity is calculated over 
    - This is further complicated by LULCC, since fields are updated annually.
  - We don't currently provide the metadata to do this correctly or which fields should be used for each variable of interest.  
  - Maybe use `pct_nat_veg`, `pct_crop` & other land units, but additional metadata are needed on history files for this to be done correctly.

#### How this is done in the code.
  - LOTS of different ways...
  - `l2g_scale_type` provides a way to do this for veg, crop, urban, ice, etc. 
    - _Bill seems to like this_ since it clarifies metadata associated with each variable.
    - Daniel asked if this could have `veg_intensive` and `veg_extensive` definitions to handle *most* of the history fields.
  - `set_*`, can be set to spval or 0. depending on if a quantity is included in averages or not. 
    - _Bill doesn't seem to like this_
    - Erik also think this this should not be used 
  - most history fields are typically set to `spval`, so they are not included in gridcell averages unless they are defined elsewhere.
  - Other variables are later set to zeros later in the code, which doesn't lend  itself well to documentation in metadata.
  - Peter asked how we maintain backwards compatibility in old history files and how we do our analyses?
    - Bill thought this seemed more like a bug, if averaging was done incorrectly. 
  - Katie asked what other modeling group do?
    - Dave noted this would be a great topic for the land model summit, if it ever happens.

#### Questions to consider moving forward
##### Is there an agreement on a path forward?
- We need to add metadata to document how the field was averaged, as well as provide the landuse fractions so users can do what’s needed with it.
- `l2g_scale_type` seems like a good way to do this, especially for new history fields.
- Crops & urban seem like particular use cases that may deserve additional consideration.

##### How do we get there, at what priority?
- It's somewhat daunting given the 1400 fields we can write out on history files.
- Issue seems greater w/ biogeophysics (BGC seems OK?).
- Write out `l2g_scale_type` metadata on history files.
  - Bill's still concerned this may be misleading based on `set_*` = `spval`, although we're we're explicitly setting `l2g_scale_type` this may be OK?
- Dave suggested picking a small set of variable to do this correctly.
- Possibly extend this to more commonly used variables used in analyses.
- Also need to build in the tools so that analyses are done correctly (ESDS & CTSM_py activities).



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
