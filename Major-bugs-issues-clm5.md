The following summarizes major bugs and issues found since the release of CLM5

* [Issue#675](https://github.com/ESCOMP/ctsm/issues/675): Enabling carbon isotopes changes answers for transient cases
   
   13C and 14C soil C, litter C, root C, and soil respiration are incorrect in simulations with land cover change.

   During land cover transition, 14C and 13C root carbon that should be transferred into 14C and 13C litter pools is 
   mistakenly transferred to the bulk C litter pool.  This has effectively no impact on bulk C or anything downstream in 
   the coupled system. It affects 13C and 14C soil C, litter C, root C, and soil respiration where there has been land 
   cover change.  Note that all runs without land cover change are unaffected.

   The following variables published on ESG have been removed for all transient simulations (i.e., amip, deforest-globe, 
   historical, land-hist):

   c13Land
   c13Litter
   c13Soil
   netAtmosLandC13Flux
   rac13
   rhc13
   c14Land
   c14Litter
   c14Soil
   netAtmosLandC14Flux
   rac14
   rhc14

Based on a search of what is currently published on ESGF, these experiment IDs are affected (all ensemble members):

amip
deforest-globe
historical
land-hist