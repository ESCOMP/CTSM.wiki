* [Introduction](#introduction)
* [FATES User](#fates-user)
* [CTSM/FATES Developer](#ctsmfates-developer)

# [Introduction]:

The FATES code is an external to CTSM and an optional configuration. The version of FATES that CTSM points to is a version under the standard NGEET repository. FATES users and developers however, may have need to update the default version of FATES pointed to in CTSM tags and will need to update their FATES external pointed to in CTSM to a different tag or branch, as well as their own fork of FATES. Some of the core CTSM developers are also responsible to update the version of FATES pointed to by default CTSM as well as do the needed testing with the new version of FATES for CTSM. So this guide is divided into those two functions. Updating the FATES version for one's own use, and update FATES for CTSM tags.

**NOTE REGARDING MANAGE_EXTERNALS:** The philosophy of the manage_externals tool is to provide an easy way to checkout all of the externals needed that go along with a CTSM tag, and to checkout specific versions that a given tag was tested with. It's expected that your real version control work will be done using git. With that philosophy manage_externals tries to stay out of your way and not do too much. It does exactly what you ask it to do, and then stops, and that means pointing to a known frozen version. So it might not do what you *want* it to do, and in that case you should do what you are actually trying to do in git rather than with manage_externals. In general when you run manage_externals, you want to have "clean" directories in your clone, where any changes you have made have been committed. And you want the externals that are pointed to in Externals_CLM.cfg for manage_externals to be the repository and tag or branch to be in agreement with what the FATES git clone is pointing to. You don't want manage_externals to needlessly clobber over your work.

# FATES user

What we will show here treats FATES differently from other externals in CTSM, because in this case FATES users are very likely to mostly do all of their work within FATES. You could use manage_extnerals to point to the FATES branch you are working on, but in general this workflow is easier and more intuitive to most FATES users.

## Updating FATES for your own use

In general we are keeping the version of FATES that CTSM points to close to the latest on FATES main-development. But, sometimes you will need to point to a different version or to a branch on your own fork.

When a FATES user wants to point to a different version of FATES than CTSM is pointing to. The following steps are taken. The first list are the steps you do to update your CTSM clone to point to a different NGEET FATES version.

1. `./manage_externals/checkout_externals -S # Just to check that your externals are updated`
(Should show that externals listed are correct without a "s", "M" or "e" prefix in front of them, nor does it call the externals "dirty".)
(If externals are NOT correct run `manage_externals/checkout_externals` to get the correct versions of everything)
1. `cd src/fates`
1. `git checkout <fates_tag>`

(Optionally you could edit the Externals_CLM.cfg file so that manage-externals will know about the update. We show the above since it's simpler and useful for most FATES developers doing work on just FATES.)

## Creating a branch on your fork

These next steps are what you do to create a new FATES branch from your fork, to checkin changes that you are working on. It does assume you did all of the previous steps. This includes the step of creating a new branch, if you already have a branch on your fork, you can skip that step. To create a branch to work on...

1. `cd src/fates`
1. `git remote add $GITUSER git@github.com:$GITUSER/fates.git  # Add a remote for your fork`
1. Create branch from origin remote (NGEET) branch or tag:
i.e. `git checkout -b <newbranch> origin/master`
1. Send the new branch to your fork
i.e. `git push -u $GITUSER <newbranch>  # Note, assumes step 2 above`
1. `cd ../..`
1. `./manage_externals/checkout_externals -S` # Run status on manage-externals and it will show that fates is modified (i.e. M src/fates)

Then make changes and commit to your clone as normal.

To push commits on your clone to your fork.

1. `cd src/fates`
1. `git push -u $GITUSER <newbranch>`

## To update to a newer CTSM version when you've done the above to change your fates version

1. `cd src/fates`
1. Make sure everything you have in your fates branch is checked in
i.e. `git status # make sure the branch is up to date and there are no modified files or files to be committed`
1. `cd ../..`
1. `git fetch --all`
1. `git checkout <ctsm-tag>`
1. Check if externals were updated:
i.e. `manage_externals/checkout_externals -S` You will only need to proceed if externals outside of FATES were updated
If FATES was updated you'll need to check if your branch is compatible with the new version of FATES that CTSM is using.
If not you'll need to either update your branch or go back to a previous version of CTSM.
1. `./manage_externals/checkout_externals` 
1. `cd src/fates`
1. `git checkout -b <yourbranch> $GITUSER/<yourbranch>`
NOTE: In some cases you might have to delete your src/fates version (with \rm -rf src/fates) in order to make manage_externals
happy. In that case do the above steps and then repeat the [steps above](#updating-fates-for-your-own-use) to point to your branch.

# CTSM/FATES Developer

When new FATES tags have gone into NGEET and we want to bring those changes into CTSM, the following steps need to happen. For most of this the same process for creating CTSM tags is done, mostly below are outlined the additional steps that need to happen. Note, also that in contrast to FATES Users manage_externals is used to point to the FATES version.

# FATES Updates that don't include API changes

1. Run the fates test list baselines on cheyenne and izumi for the baseline CTSM version.
1. Create a branch for CTSM that includes the FATES update
1. Externals_CLM.cfg file should be updated to point to the new FATES version and committed on the branch.
(NOTE: If the FATES tag is not made because it needs to be coordinated with the CTSM testing see the section below)
1. A CTSM/FATES developer runs the standard testing for the FATES update on cheyenne and izumi using both the "aux_clm" and "fates" test lists. 
1. The changes are presented as a Pull Request to CTSM and approved as a normal CTSM tag \(see [CTSM checklist](https://github.com/ESCOMP/CTSM/blob/master/doc/README.CHECKLIST.master_tags)\)

# FATES Updates that include API changes

In this case the FATES tag isn't complete, because it has to be coordinated with the CTSM PR and tag. Most of the above steps still apply, but there are some changes or additional steps that are added.

1. Create a branch in FATES that includes the updates
1. Create a branch in CTSM that points to the FATES branch
1. Create a PR in FATES for the update
1. Create a PR in CTSM for the update
1. Externals_CLM.cfg should be updated to point to the branch version (or latest hash on that branch) of FATES and testing done with that branch.
1. Get approvals for the FATES PR and figure out what the tag name will be for it (make sure no one else is going to put another tag
on FATES main-dev at the same time -- or plan for doing a branch tag of FATES)
1. Get the CTSM PR scheduled for next in line
1. As in the above section (step 1.) create the baselines for the fates test lists for the previous CTSM tag
1. As in the above section (step 4.) run the standard testing for CTSM
1. Also run the fates test list
1. Once, the testing is complete and satisfactory -- create the new FATES tag (this could be a branch tag if FATES master has gone on)
1. Fetch the changes from FATES origin for the new tag.
1. Make sure the version of FATES you actually ran with (in src/fates) and the new tag are identical.
1. Update the Externals_CLM.cfg to point to the new tag, commit and push that change to your branch in the PR.
1. `manage_externals/checkout_externals -S   # To make sure it's pointing to the right FATES version`
1. Complete the CTSM as a normal CTSM tag \(see [CTSM checklist](https://github.com/ESCOMP/CTSM/blob/master/doc/README.CHECKLIST.master_tags)\)

