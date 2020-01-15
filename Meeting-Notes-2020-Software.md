# Jan 15, 2020 - CLM Software

## Agenda

- [ ] Erik: FYI. Keith had some examples of pictures and references in
  the User's Guide (UG). I added most of the pictures (all but one) and
  the references to them. Still need to do more references and the last
  picture (which also includes discussion of mksurfdata_map).
- [ ] Erik: mizuRoute notes. First version will not handle frozen
  stream. First version will pass zero's for mizuRoute export
  state. First version import and export state on same grid, but in
  general this is NOT true for mizuRoute. mizuRoute is going to
  initially expect ice, direct-to-ocean runoff and irrigation fields
  from, but will ignore them.
- [ ] Erik: Initial version of the "namelist" control file will be to
  read in the same version, convert it into a python dictionary, and
  then possibly change the values according to CESM XML settings. The
  first version will ignore user_nl_mizuRoute, but the next version
  could read it, but only in the mizuRoute input control file
  format. But, it will allow you to make changes to the control file
  from user_nl_mizuRoute. A future version could change it so that
  user_nl_mizuRoute expects namelist format as other user_nl_* files.
- [ ] Erik: In the nuopc driver we should turn off ice, direct-to-ocean
  and irrigation sent to mizuRoute if they are turned off. Also flooding
  will be off and ignored in mizuRoute. Note, the nupopc driver for
  dlnd, only handles cism, will need to be extended to have a ROF
  standalone setup. The MCT driver is more general in this respect.
- [ ] Erik: We need a cime branch for mizuRoute (that will eventually
  come to cime master). It needs some changes to get mizuRoute to work
  as a component, and to have rof standalone. We also need to check that
  mizuRoute grids are correct by looking at the ID's rather than grid
  centers (mizuRoute grids don't have grid centers and with thousands of
  vertices it doesn't make sense to calculate them. I plan to put this
  branch on my fork.
- [ ] Erik: mizuRoute runs with a river network file that's different
  than the catchments that's used for input. We can translate it to the
  input grid, but some catchments don't have rivers, so runoff will
  directly pass through in these areas.
- [ ] Erik: Need to add some new paramdata fields for Fang's Fire
  changes. I think this should be handled by checking if they exist and
  if not, set values to nan. Then if used the code will choke. We could
  also handle it by checking version of the file or some such thing. Or
  put them on all files.
- [ ] Erik: I'm adding a ctsm5_1 physics option on Fang's branch, and
  compsets for it. One thing is that it looks like for archiving, if the
  compset has _CTSM5_1%BGC-CROP_ in the name, it seems to expect
  filenames with ".ctsm" in them. I haven't tracked this down in the
  cime code, but it does seem to work this way, and the change isn't too
  hard. Is this OK? I'm also assuming we want plain .ctsm" and not with
  a version number ".ctsm5". It looks like adding version numbers works
  without trouble.
- [ ] Erik: Fang's branch also has a change to btran2 (which is just for
  her Fire model). I'm handling that with a hydrology namelist item. The
  fire changes are done with a new module CNFireLi2021Mod.F90 and new
  fire_method='li2021gswpfrc'.
- [ ] Erik: Working on tag for Friday's release.
- [ ] Bill: Changed "closed: invalid" to "closed: non-issue". Any better
  suggestions?
  
- [ ] Negin: Naming conventions have few exceptions that we need to discuss, laid out in #869. What do you think about them?