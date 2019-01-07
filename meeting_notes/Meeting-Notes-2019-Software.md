# January 10, 2019

## Agenda

- [ ] Bill: Do we want/need to maintain `create_crop_landunit=.false.`
  as an option? (I think the plan was to remove this eventually, partly
  because this will simplify the code. But do we want to maintain it for
  performance reasons?)
- [ ] Dave:  As part of FATES land use change development, I was tasked with 
  inquiring about how difficult it would be to add additional landunits
  (e.g., secondary land and pastureland). 
- [ ] Bill: Make sure we're all in agreement about what the NWP
  compset's defaults will be
  - https://github.com/ESCOMP/ctsm/issues/456
  - surface dataset and other grid files
  - Any other changes Mike needed to make in CTSM or CIME to support
  the CONUS NWP configuration out of the box
- [ ] Bill: What should happen if you try to run NWP at some other
  resolution? Should it abort? Should it let you do it, noting that the
  configuration won't be set up quite right (since we're using a custom
  surface dataset for the targe resolution)?
- [ ] Bill: Similarly, what should happen if you try to run the NLDAS
  grid with a CLM configuration?
