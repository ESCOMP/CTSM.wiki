## List of answer-changing tags on master since ctsm1.0.dev001

### Purpose of this page

This page lists answer-changing tags on master since ctsm1.0.dev001,
which is the first tag not on the release-clm5.0 branch. Some of these
are significantly answer-changing, and others are just roundoff-level.

Tags in **bold**, with the additional designator **[SIGNIFICANT]** are
expected to have greater than roundoff-level differences from the
release-clm5.0 branch in standard configurations, in more than just a
handful of diagnostic fields.

### Tags that have been satisfactorily investigated

**The following tags have been satisfactorily investigated, and either
confirmed to be climate preserving or have answer changes in line with
expectations.**

* :bangbang: **ctsm1.0.dev001 [SIGNIFICANT]**: Begin separating
  SoilHydrology flux calculations
  * Larger than roundoff-level changes expected from the following:
    * Include `qflx_h2osfc_surf` in BGC code: expected to be same climate
    * Two changes just affecting VIC
    * A change just affecting the QOVER diagnostic field
  * Additional roundoff-level changes
  * Keith Oleson ran the 9-timestep verification test, with comparison
    against release-clm5.0.01. This passed. (See also
    https://github.com/ESCOMP/CTSM/issues/690)
    
* ctsm1.0.dev002: Fix NFIX flux variables so special land-units are
  zeroed out, tools update, add some *_MAX fields on mksurfdata_map for
  transient cases
  * Changes answers for all clm5_0 BGC cases
  * This is on the release branch; no need to do verification of it
  
* ctsm1.0.dev004: Add some new diagnostic fields, fix a few issues,
  update cmip6 output
  * Changes answers for year-2000 cases
  * This is on the release branch; no need to do verification of it
  
* ctsm1.0.dev007: Avoid glacier dynamic landunit adjustments in first
  time step
  * Changes answers for startup / hybrid runs that include CISM (even
    NOEVOLVE) and do not use init_interp. Changes can be larger than
    roundoff.
  * This is on the release branch; no need to do verification of it

* ctsm1.0.dev008: Update 1850 ndep file and last year for streams for
  Historical transient cases
  * Changes answers for 1850 and 20th century cases; expected to be similar climate.
  * This is on the release branch; no need to do verification of it

* ctsm1.0.dev013: Fix the fact that transient Bgc and SP cases had
  constant crop area in time
  * Significant answer changes for these transient non-crop cases
  * This is on the release branch; no need to do verification of it

* ctsm1.0.dev016: Update cime, fix FATES DEBUG token, add script to
  easily run system tests
  * Changes answers due to datm update: new presaero and CO2 datasets
  * No need to do verification of this

* ctsm1.0.dev018: Water tracer updates for initial things in driver loop
  * Roundoff-level changes in sensible heat flux; everything else bfb
  * No need to do verification of this
  
* :bangbang: **ctsm1.0.dev019 [SIGNIFICANT]**: Rework cold start initialization of wa and zwt
  * Larger-than-roundoff changes for CLM50 cold start and transient (Hist) cases; expected to be same climate
  * It might be worth doing more thorough testing of this tag

* ctsm1.0.dev020: New options for irrigation and crop fsat
  * No longer resets `wa_col` to `aquifer_water_baseline` every time step
  * Differences only observed for cold start tests or when using a CLM45
    initial conditions file in a CLM50 case, but it's possible that
    other configurations would see differences rarely
  * It might be worth doing more thorough testing of this tag. This
    doesn't seem too important, but this could be combined with other
    tag(s) in doing some additional testing.

* ctsm1.0.dev022: Set tracer version of irrigation fluxes
  * Roundoff-level changes with groundwater irrigation
  * Roundoff-level changes in the diagnostic field, `QIRRIG_FROM_SURFACE`
  * No need to do verification of this

* ctsm1.0.dev028: Interpolate out-of-the-box initial conditions and
  remove expensive tests
  * Changes answers for cases that require interpolation of
    out-of-the-box initial conditions
  * I was a bit suspicious of the changes in this tag. However, given
    that this only affects cases that require interpolation of
    out-of-the-box initial conditions, this probably won't affect most
    scientifically-important configurations, and also wouldn't be picked
    up by standard diagnostics runs.
  * So no need to do verification of this
  
* ctsm1.0.dev030: Update CIME; hookup expected test fails
  * cime update resulted in differences for `f19_g17` (roundoff-level) and `T31_g37`
  * No need to do verification of this
  
* ctsm1.0.dev031: Subtract virtual states to reduce dynbal fluxes for
  transient glaciers
  * Large answer changes for runs with transient glaciers
  * For runs with transient vegetation, roundoff-level changes in dynbal fluxes
  * Large changes in diagnostic variables `ICE_CONTENT1`,
    `LIQUID_CONTENT1` and `HEAT_CONTENT1`, over grid cells containing some
    glacier area
  * No need to do verification of this

* ctsm1.0.dev034: Change clm4_5: Use Justin Perket snow on vegetation
  * Just changes answers for clm45
  * No need to do verification of this
  
* ctsm1.0.dev035: Change h2ocan to a purely diagnostic variable
  * Replaces uses of h2ocan with snocan + liqcan
  * Expected to be just roundoff-level, but some differences seen in the test suite raised suspicions
  * We should do more thorough testing of this tag

Opened https://github.com/ESCOMP/CTSM/issues/691 for tags up to this point

* ctsm1.0.dev036: Fix carbon isotope bug that caused wrong answers for
  isotopes under transient land-use change
  * Just changes answers for ciso cases
  * This is also on the release branch (release-clm5.0.22)

* ctsm1.0.dev037: Change year alignment for present-day I compsets
  * Just changes answers for I2000 cases

* :bangbang: **ctsm1.0.dev039 [SIGNIFICANT]**: Remove excess canopy liquid/snow regardless of temperature
  * We want to do more thorough testing of this tag

(2019-05-03) Keith ran the diagnostics package on the changes up to this
point, with comparison against release-clm5.0.01 (comparing
1989-2014). He found that diffs are larger than roundoff but same
climate: GOOD!

* ctsm1.0.dev040: Move some hard-coded parameters from code to params.nc
  file
  * Single-precision roundoff-level changes to four parameters
  
* ctsm1.0.dev041: Add water tracers to CanopyHydrologyMod
  * Just roundoff-level changes
  
* ctsm1.0.dev042: Rename, correct, and simplify parameters `dewmx` and
  `sno_stor_max`
  * Just roundoff-level changes
  
* :bangbang: **ctsm1.0.dev043 [SIGNIFICANT]**: Fix FUN bug (`frac_ideal_C_use` was backwards in
  regard to `delta_CN`), and replace Ball-Berry mbbopt with the CLM4.5
  version
  * FUN bug fix affects any case with use_fun=.true. (so Clm50Bgc
    compsets). Climate is similar but not identical: "Our assessment is
    that the impact is relatively small, but would affect climate;
    however it doesn’t appear to strongly affect transient C response."
    See ChangeLog entry for this tag for pointers to diagnostics run on
    just this change.
  * Ball-Berry parameter fix just affects Clm5.0 cases with Ball-Berry
    method (so, by default, just Clm50Nwp compsets)
    
* :bangbang: **ctsm1.0.dev045 [SIGNIFICANT]**: Recalculate h2osno for the sake of SnowCapping
  * Answer changes are expected to be small, since this should just
    change the timing of snow capping a bit, but I haven't looked
    closely at the magnitude of the answer changes.
    
* ctsm1.0.dev046: Separate the two uses of h2osno
  * For standard configurations, just roundoff-level changes
  * Greater than roundoff-level changes for cases for which number of
    snow layers is less in the case than in its initial conditions file,
    due to fixing #749
    
* :bangbang: **ctsm1.0.dev047 [SIGNIFICANT]**: Fix negative snow compaction during snow melt
  * Sean Swenson and Keith Oleson looked at impacts via a run of the
    LMWG diagnostics package
  * Overall, this doesn't look climate changing, but could potentially
    have a significant impact on select grid cells, and on some
    variables in polar regions
  * For more details, see notes in ChangeLog entry for this tag
  
* ctsm1.0.dev048: Updates for buildlib changes and cime and externals
  updates
  * Just roundoff-level changes for cases with RTM, due to update in the
    version of RTM
    
* ctsm1.0.dev049: Update mosart and intel to intel-19 on cheyenne
  * Roundoff-level changes due to externals updates
  
* ctsm1.0.dev050: dz --> dz_lake bug-fix in LakeTemperatureMod.F90 line
  960
  * Just changes answers in diagnostic variable, WTGQ, for cases with
    use_lch4 = .true.
  
* ctsm1.0.dev051: Update water tracers for remainder of first stage of
  hydrology
  * Just roundoff-level changes in `FSH_PRECIP_CONVERSION`,
    `FSH_TO_COUPLER`, `l2x_Fall_sen` due to refactored calculation of
    `FSH_PRECIP_CONVERSION`

* ctsm1.0.dev053: Soil layer definition clean-up and user-defined option
  * Just changes answers for NWP configurations
  
* ctsm1.0.dev056: Start adding water tracers to LakeHydrology, and
  related refactoring
  * Just roundoff-level changes
  
* :bangbang: **ctsm1.0.dev057 [SIGNIFICANT]**: Fix frac_sno bugs
  * Two bug fixes with significant answer changes:
    * Fix lake frac_sno always being 0
      (https://github.com/ESCOMP/CTSM/issues/783). This fixes the albedo
      calculation (and possibly others) over snow-covered lake surfaces.
    * Fix threshold for explicit snow pack initiation to use
      `frac_sno_eff`, not `frac_sno`
      (https://github.com/ESCOMP/CTSM/issues/785). For standard runs
      (which have `use_subgrid_fluxes` = .true.), this just changes
      answers for urban columns. This also changes answers more widely
      for runs with `use_subgrid_fluxes` = .false.
  * In addition, a roundoff-level change: Rewrite Swenson & Lawrence
    2012 frac_sno equation to be more straightforward and less sensitive
    to roundoff errors (https://github.com/ESCOMP/CTSM/issues/784)
  * Expected to be same climate in general, because the only impacts are
    on urban and lake points, which represent a small fraction of most
    grid cells. However, this needs further investigation.

* :bangbang: **ctsm1.0.dev058 [SIGNIFICANT]**: Soil texture
  interpolation bug fix
  * Can change which soil layer from the surface dataset is used for a
    given model layer

(2019-08-26) Keith Oleson ran the diagnostics package on changes up to
this point.
- Keith says:
  - I went ahead and ran a comparison of ctsm1.0.dev058 to the last run
    I did with ctsm1.0.dev039:
    http://webext.cgd.ucar.edu/I20TR/clm50_ctsm10d058_2deg_GSWP3V1_hist/lnd/clm50_ctsm10d058_2deg_GSWP3V1_hist.1995_2014-clm50_cesm20Rctsm10d039_2deg_GSWP3V1_hist.1995_2014/setsIndex.html
  - Differences are certainly larger than roundoff.  Vegetation appears
    to be a bit more productive (only by about 1% or so), particularly
    in the tropics.  Runoff is lower in the tropics.  The spatial
    patterns of changes look quite similar to those associated with the
    FUN bug (fixed in ctsm1.0.dev043):
    http://webext.cgd.ucar.edu/I20TR/clm50_release-clm5.0.15_delta_CN_FUNbug_2deg_GSWP3V1_hist/lnd/clm50_release-clm5.0.15_delta_CN_FUNbug_2deg_GSWP3V1_hist.1995_2014-clm50_release-clm5.0.15_2deg_GSWP3V1_hist.1995_2014/setsIndex.html
  - There is an overall increase in snow-covered fraction and albedo in
    the polar regions, particularly over gridcells with lakes, I assume
    this is because of the frac_sno lake bug fix.
  - Overall, I not sure we could say that these changes are
    climate-preserving.  In particular, the coupled climate could be
    sensitive to the changes in the northern hemisphere due to the
    concentration of lakes, particularly in Canada.
- From follow-up discussion with Keith Oleson and Dave Lawrence, the
  feeling was that this investigation is sufficient to not be concerned
  about unanticipated major consequences of the above tags.


### Tags that have NOT yet been satisfactorily investigated

(None yet.)
