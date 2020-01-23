# January 22, 2020

## Mike Barlage - CTSM-WRF coupling

This is a very preliminary analysis: no effort has gone into improving
scientific performance of this coupling (we're still verifying some of
the coupling fields).

CTSM took about 20% of the time of WRF. This was with hourly output,
with a 90s time step. Expectation is that this could be improved, partly
by reducing output, and possibly through other means.

Evaluations of scientific performance: Again, it's really important to
note that no effort has gone into improving this.... That said, CTSM is
currently showing a high bias in temperature across much of CONUS.

Tim Hoar: Based on his experience with WRF DA, WRF with Noah could be
getting the right answers for the wrong reasons (e.g., bad soil
moisture; improving soil moisture degrades the coupled simulation). This
further emphasizes the point that not too much should be made of the
degraded scientific performance with CTSM at this point.

Initial conditions for land for CTSM: Currently, use climatological
initial conditions, not specific to the given time period. Tim Hoar
points out that we could use the DART hindcast data assimilation product
for the sake of initialization.

## Bill Sacks - Software of CTSM-WRF coupling

(I didn't get many notes on this, since I was giving the presentation.)

Ethan G: It seems possible that the redistribution of data between the
atmosphere and land decompositions could be a bottleneck, at least at
high processor counts.
- Bill: We definitely want to measure this. Based on experiences with
  CESM, this redistribution doesn't seem to generally be a bottleneck,
  but we do plan to check on this. If necessary, we could introduce a
  new decomposition method in CTSM that allows it to use the
  atmosphere's decomposition.

## Dave Lawrence - upcoming CTSM scientific additions to the model

Ned: How to handle urban, specifically thinking about buildings that
extend into the atmosphere?
- Mike Barlage: There is some question about where the urban model
  should live: inside CTSM vs. inside WRF.
- We'll have a future meeting focused on urban


