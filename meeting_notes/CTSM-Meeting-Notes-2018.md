# Next CTSM meeting

* [ ] Meetings: do we want to maintain separate meetings for CLM software and science vs. CTSM or combine those? Also, bigger CTSM meetings?

# January 8th, 2018

DML - Single point on Cheyenne
ebk -- RTM/mosart issue #1, missing history file with gnu compiler
ebk -- note ran yellowstone_pgi test list on both cheyenne_intel/cheyenne_gnu worked find outside of above issue with gnu for rtm/mosart.
ebk -- moving to new testlist format (also allows wallclock time, and memleak fraction), and for mosart/rtm. Some of those tests weren't being run because they weren't changed from aux_clm45 to aux_clm. Some machines are gone now: janus, hopper. There was a testlist for "aux_clm_ys_pgi", I don't think that applies anymore.

# January 4, 2018

## Agenda

* [x] Git migration follow-up: see email from Bill before the holidays

* [x] Agendas now stored in the notes

* [x] Ditching origflag

* [x] Status of lateral flow modularization

* [x] Interest in CTSM: What's our strategy to introduce people?

## Git migration

https://github.com/escomp/ctsm

has migrated from old repo - in `unified_land_model` branch. This will
become master after CLM5 release is done.

## origflag

People are comfortable with removing it as long as it's in the
history. It will be in the CLM5 release.

We may want to re-introduce the parameterizations that were covered with
origflag eventually - but can be ditched for now.

## Lateral flow modularization

Eventually, we may want to treat `qflx_latflow_out` and
`qflx_latflow_out_vol` in a more unified / consistent way. Will do that
in a second step.

## Interest in CTSM / introducing people

### Transitioning from CLM to CTSM, maintaining CLM brand and CLM science

We can do this quickly after the CLM5 release.

We should have some sort of document letting people know what's
happening: CTSM branching off of CLM5, with CLM remaining an
instantiation of CTSM.

We want to maintain the CLM "brand", probably via a suite of physics
options.

We may want to think about how to verify that changes we make moving
forward maintain the science of CLM5. Could do something like the
verification test that's used for atmosphere and ocean?

* Bill notes that you can't rely on roundoff-level changes remaining
  roundoff-level in most cases - things tend to blow up over some time,
  at least in some grid cells.

As we change things like the numerics, do we need to maintain the old
numerics, too? Or can we allow changes that are greater than roundoff,
which reproduce CLM5 science without necessarily reproducing CLM5
answers? Feeling is that we can be more flexible here: want to maintain
CLM5 science capabilities, but not the exact answers.

But we still want a tool to tell us if a change leads to anything going
off the rails - e.g., the roundoff-level hydrology reordering that led
methane to go to 0. So instead of or in addition to a more formal
verification tool, could have something that checks whether any variable
went grossly off the rails.

#### Tag numbering

Tag numbering: For CLM, we've come up with a scheme where we flag
science changes. We'll probably drop this in CTSM (since it's
multi-model), and just note this in the ChangeLog.

We could start with CTSM v. 0 being CLM5.

Currently we've been using tags like `clm4_5_18_r270`. `clm4_5` gives
release / interim release versions. `18` tells you when the science has
changed in the last release version. `r270` is bumped for every tag.

For CTSM, maybe we can get away with just two numbers: a major release
version and a tag number.

Updated feeling: let's use 3 numbers:

* 1st number: major release

* 2nd number: big change (e.g., introducing FATES)

* 3rd number: normal changes

#### Documentation: Tech note and User's guide

Mariana suggests following the model of cime: The rst source for the
tech note and user's guide lives in the main repo, so it can/should be
updated with the source code. People like this idea.

### High-level documentation of CTSM

How do we document what CTSM is? What documents do we point people to?

There's the original vision document, and other documents that we
prepared in earlier meetings. Feeling is that we can make those
documents available on the wiki.

Should we have a design document? We could have a high-level design
document, based on Martyn's ideas (and maybe add something on
LILAC). Other than that, the best thing right now could be to point
people to some good code examples.

### Do we want some mechanism for informing people?

Do we want an email list?

Sometime in spring / summer we want to more broadly introduce CTSM to
people.

Timing? When we have the hydrology of Noah-MP working within CTSM could
be the time to talk broadly about this.

Want to make the point that LILAC will facilitate adoption.



# January 3, 2018 - Software Meeting

Present: Dave Lawrence, Rosie Fisher, Ben Andre, Mariana Vertenstein,
Bill Sacks, Erik Kluzek.

## git transition

We don't want to switch over to git until we're ready to totally drop
the svn trunk

The git transition will be in beta09. There are still some changes
needed in beta08, in the next week or so.

Still more work is needed to get tools working, probably. Erik will work
on that.

Let's create a stable development branch in git, so we can bring
together whatever changes in git we want. We can start with that at the
head of the branch in pr #189.

People feel that the svn to git migration is good to go: we won't need
to redo this. So it's safe to base other changes off of what's there.

### tagging

What is the workflow for tagging once we've moved to git? Do we want to
make a tag every time a PR is merged to master, or make less frequent
tags?

Initial feeling is that we don't need to tag everything.

We could distinguish between documentation-only changes (or things like
.gitignore) vs. substantive changes (code, updating version of mosart,
etc.) - allowing documentation-only changes to come to master without
full testing and without being tagged.

Dave points out that our whole tag numbering will need to change with
CTSM, since it is a multi-model system - so the science version is kind
of meaningless.

## PDF of tech note?

You should be able to do `make latexpdf`. You need the right tools
installed for that to work, though. One problem is that the tech note
and User's Guide may be bundled into one pdf.


