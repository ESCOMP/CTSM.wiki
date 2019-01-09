# Next CTSM software meeting

## Agenda

- [ ] Bill: Do we want/need to maintain `create_crop_landunit=.false.`
  as an option? (I think the plan was to remove this eventually, partly
  because this will simplify the code. But do we want to maintain it for
  performance reasons?) (Erik -- note, this is currently required for fates,
  removing it will require changes to fates)
# January 9, 2019

## Agenda

- [ ] Bill: Getting rid of use cases?
  (https://github.com/ESCOMP/ctsm/issues/605)
- [ ] Erik: Need to import atmospheric CH4 from CAM to CIME/CPL to CTSM?
  And send rates back from CTSM? Is this a future requirement? Or a dead one that we aren't going to support?
- [ ] Erik: New bug about blocky patterns (#608)?
- [ ] Erik: Process to do single point simulations, for CTSM tutorial? Need to decide on and get a group together to discuss it (Sean, Will, Keith, Erik, and Danica I think are the key people)
- [ ] Erik: Go over upcoming tags for master and release-clm5.0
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
  surface dataset for the target resolution)?
- [ ] Bill: Similarly, what should happen if you try to run the NLDAS
  grid with a CLM configuration?
- [ ] Erik: How can we make sure PR reviews are timely? Should we reserve time
  to do PR reviews? Put suggested deadlines in the request?
- [ ] Erik: What res's should we create landuse.timeseries for (and for which SSP-RCP combo's)?
- [ ] Erik: Note: GRAZING is zero now, UNREPRESENTED_* will be zero until Peter creates a new
  set of data that includes shifting cultivation, that comes to master.
- [ ] Erik: Note: Peter and I talked about the fact that mksurfdata_map does an interpolation including
   zero's is not ideal for fertilizer. It should really mask and only use grid cells that contain data for
   that CFT. He's going to change the rawdata so that zero's will be filled in with nearest data in order to
   compensate for this.
- [ ] Bill: Go through open PRs

## Bill's pre-meeting thoughts on Dave's additional landunit question

In the past, I've been hesitant about adding a new landunit unless it's
really needed (because the landunit is being treated in fundamentally
different ways from other landunits - in ways that cannot easily be
captured via different parameter values). That said, it may be the case
that pastureland truly does operate in a fundamentally different way
(e.g., some old notes suggested that pastureland would not invoke
hillslope hydrology's multiple columns). Furthermore, the addition of
hillslope hydrology could argue for using landunits rather than columns
for things like this.

However, I'd really like to have a meeting (or series of meetings) to
all get on the same page about where we're going with the subgrid
hierarchy over the next 5-10 years. In addition to TSS/LMWG folks, this
should also include one or more LIWG scientists. I'd like any major
changes in the subgrid hierarchy to be made with consideration of how
that change might interact with other upcoming changes, and with an eye
towards consistency. (I'm not suggesting that hasn't been the case to
date - mainly that I don't feel like I have a clear enough vision of
this myself.)

Assume we move ahead with the idea of adding one or two new landunits:
Before any new landunits are added, I'd want to see a cleanup of the
existing code: There are many places that check if the landunit type is
soil or crop. This is bad enough as is, but gets nightmarish if we
introduce a 3rd or 4th vegetated landunit. See
https://github.com/ESCOMP/ctsm/issues/5

Once that refactoring is done, I suspect it will not be *too* hard to
add a new landunit to the code - but never having done it myself, the
hard bits are likely to be the ones I'm not thinking of :-). Some care
will be needed in `mksurfdata_map` and `init_interp`, including ensuring
backwards compatibility with old initial conditions files (if that is
needed). One challenge is: For the sake of understandability and
(possibly) performance, it could be good to group similar landunits
together in order. We currently have an empty slot at landunit #3, but
could only accommodate one new landunit with that, not two. So adding
two new landunits would require shifting the indices of special
landunits down by one. I'm not sure what implications that may have for
(a) `init_interp`, and (b) people's post-processing scripts.

