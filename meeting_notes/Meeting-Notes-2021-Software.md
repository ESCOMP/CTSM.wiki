# January 14, 2021

## Agenda

- [ ] Dave: Questions for Ryan about stocking density in FATES
 (Erik note, I've set it up so that nstem from the params file is used for all BGC
   cases [whether BHS is on or off])
- [ ] Bill: Slack thoughts/questions
- [ ] Greg: fates_main_api update to ctsm5.1.dev020 and fixing CNFireArea change
- [ ] Erik: A FATES tag came out with info on the previous tag, is this OK? Since, we don't plan on
  doing very many of these I'm thinking that's fine.
- [ ] Erik: Should we talk about #1247 and getting BHS to work with FATES?
- [ ] Erik: For mizuRoute lake work to balance water mizuRoute should send back the amount of
  water it takes out. Normally that would be -P-E, but if the lake is drained it could be less
  than that. In that case CTSM will need to know and compensate for water balance. Is the idea
  to assume that doesn't happen and allow water imbalance? When should we meet to talk about lakes
  in CTSM/mizuRoute?
- [ ] Erik: Tracking down the energy balance error lead Sean to find the error in BHS. I plan to have him show
  me what he did for that. Do others want to be involved? I also want to have Keith show me how he's been doing
  the same on the matrix branch. Likely won't do either for at least a little while. So this is partially FYI.
- [ ] Erik: List of little things...
- [ ] Erik: There's two caveat's I put in the BHS tag:
   Setting of leaf/stem biomass should be refactored and removed from CanopyFluxes and put in either BGC or SP modules.
   There's a change in CNGapMortality that could change for DV when AD mode is on (should we fix this later?)
- [ ] Erik: One other thought on BHS there are new history variables for RAH and RAW labeled as 1 and 2
  I think they really mean in and below canopy, so should be labeled that way for readability. I don't
  see why they are labeled with numbers rather than something a user could understand. Should we make
  an issue to change this?
- [ ] Erik: Why does spinup_factor_deadwood for fire subtract 1 from it for fire?
- [ ] Erik: There's another spinup_state simplification that I could do, but didn't. Later?
- [ ] Erik/Sean: Sean asks if dbh for prognostic crops on the params file should be the same as for grasses/generic crops.
  It isn't actually used, but people may ask "why are they different"?
- [ ] Erik: FYI. Because I had to change paramsfile anyway, the clm4_5 and clm5_0
  params file do allow you to run BHS on. We didn't need this but it wasn't going
  to affect the time of anything.

## Slack

### Bill's thoughts before the meeting

- I hope this won't be a substitute for commenting in GitHub issues,
  because I've found it VERY helpful to have everything related to an
  issue in one place for later reference

- If people want me to be engaged in this, I will need a tutorial on how
  to use Slack effectively, without it filling the workday with
  constant, irrelevant interruptions.

# January 7, 2021

## Agenda

- [x] Mariana: Simplified method for specifying land mask
- [x] Dave: Initializing C13 run without C13 on IC file
- [x] Erik: Do we want FATES to work with Biomass Heat Storage? And if
   so do we want to hook it up now or later?

## Mariana's reworked method for specifying land mask

No longer need fatmlndfrac (domain) file. Instead, read in an ocean mesh
and regrid on the fly in initialization.

For lilac, for backwards compatibility, still reading in the
fatmlndfrac. We could move to just using the land mask that is already
sent through the interface from the atmosphere, thus not requiring any
additional file to specify the mask.

This leads to roundoff-level changes in latitude from the current
baselines. And there will be some big changes in f10 cases; we'll do
that as a separate step.

In single-point cases, assume mask is 1, and no need for a domain file
or anything else.

There is some question about roundoff-differences in landmask arising
from differences in processor count. Will look into this more.

## Biomass heat storage & FATES

Biomass heat storage will be on by default in CLM51 cases.

For now, these two can't be turned on together. We had some discussion
about what would be needed for them to work together.

Sean is working on one final test in the test suite that's
failing: spinup. Then Erik will rerun full testing.

## FATES main api integration into CTSM master

https://github.com/ESCOMP/CTSM/pull/1231 is pretty much ready. But then
there are some other changes on CTSM master that need to be pulled in to
`fates_main_api`. That needs to be done before we can consider
deprecating `fates_main_api`.

Erik just added one clm51 fates test. Most tests in the test suite are
still with clm50.

For now, there's no reason for fates users to use clm51. As we add more
things, there may be a reason to switch - though, so far, a lot of the
clm51 changes (e.g., Leah's arctic stuff & luna bug fixes) shouldn't
impact fates.

At one point Erik suggested merging up to ctsm5.1.dev012 first, since
that's what the PPE branch is based off of. But it might be fine to just
merge all the way up to the latest master (currently dev020) all at
once.

For merging `fates_main_api` to master, we're pretty much okay with this
happening whenever. Greg will run full testing & write ChangeLog, then
Erik or Bill will do the final merge to master.
