# Jan/10/2020

## CLM Software

## Agenda

- [ ] Erik: mizuRoute notes. First version will not handle frozen stream. First version will pass zero's for mizuRoute export state. First version import and export state on same grid, but in general this is NOT true for mizuRoute. Initial version of the "namelist" control file will be to read in the same version, convert it into a python dictionary, and then possibly change the values according to CESM XML settings. It'll write out a control file that doesn't have the comments in it. But, it should be easy to extend it a bit so that you can add settings to user_nl_mizuRoute
- [ ] Erik: Need to add some new paramdata fields for Fang's Fire changes. I think this should be handled by checking if they exist and if not, set values to nan. Then if used the code will choke. We could also handle it by checking version of the file or some such thing. Or put them all files.