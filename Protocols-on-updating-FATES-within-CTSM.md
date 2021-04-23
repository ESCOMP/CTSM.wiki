* [Introduction](#introduction)
* [FATES User](#fates-user)
* [CTSM/FATES Developer](#ctsm-fates-developer)

# Introduction:

The FATES code is an external to CTSM and an optional configuration. The version of FATES that CTSM points to is a version under the standard NGEET repository. FATES users and developers however, may have need to update the default version of FATES pointed to in CTSM tags and will need to update their FATES external pointed to in CTSM to a different tag or branch, as well as their own fork of FATES. Some of the core CTSM developers are also responsible to update the version of FATES pointed to by default CTSM as well as do the needed testing with the new version of FATES for CTSM. So this guide is divided into those two functions. Updating the FATES version for one's own use, and update FATES for CTSM tags.

**NOTE REGARDING MANAGE_EXTERNALS:** The philosophy of the manage_externals tool is to provide an easy way to checkout all of the externals needed that go along with a CTSM tag, and to checkout specific versions that a given tag was tested with. It's expected that your real version control work will be done using git. With that philosophy manage_externals tries to stay out of your way and not do too much. It does exactly what you ask it to do, and then stops, and that means pointing to a known frozen version. So it might not do what you *want* it to do, and in that case you should do what you are actually trying to do in git rather than with manage_externals. In general when you run manage_externals, you want to have "clean" directories in your clone, where any changes you have made have been committed. And you want the externals that are pointed to in Externals_CLM.cfg for manage_externals to be the repository and tag or branch to be in agreement with what the FATES git clone is pointing to. You don't want manage_externals to needlessly clobber over your work.

What we will show here are steps that keep the FATES version that manage_externals is pointing to in sync with what is in your fates clone under "src/fates". You don't HAVE to do this, but it makes it easier when it's time to actually run manage_externals. Note, that typically you don't really need to run manage_externals, except the first time you create a clone, and if you are updating to a newer CTSM tag that contains externals updates. If you aren't updating tags or externals, for a given clone, you don't really need to keep manage_externals up to date, with what you are doing in your FATES clone.

# FATES user 

## Updating FATES for your own use

In general we are keeping the version of FATES that CTSM points to close to the latest on FATES main-development. But, sometimes you will need to point to a different version or to a branch on your own fork.

When a FATES user wants to point to a different version of FATES than CTSM is pointing to. The following steps are taken. The first list are the steps you do to update your CTSM clone to point to a different NGEET FATES version.

1. `./manage_externals/checkout_externals -S # Just to check that your externals are updated`
(Should show that externals listed are correct without a "s", "M" or "e" prefix in front of them, nor does it call the externals "dirty".)
1. `cd src/fates`
1. `git checkout <fates_tag>`

(Optionally you could edit the Externals_CLM.cfg file so that manage-externals will know about the update. We show the above since it's simpler and useful for most FATES developers doing work on just FATES.)

## Creating a branch on your fork

These next steps are what you do to create a new FATES branch from your fork, to checkin changes that you are working on. It does assume you did all of the previous steps. This includes the step of creating a new branch, if you already have a branch on your fork, you can skip that step. To create a branch to work on...

1. `cd src/fates`
1. `git remote add $GITUSER https://github.com/$GITUSER/fates.git  # Add a remote for your fork`
1. `Create branch from origin remote (NGEET) branch or tag:
i.e. git checkout -b <newbranch> origin/master`
1. `Send the new branch to your fork
i.e. git push -u $GITUSER <newbranch>  # Note, assumes step 3 above`
1. `cd ../..`
1. `./manage_externals/checkout_externals -S` # Run status on manage-externals and it will show that fates is modified (i.e. M src/fates)
1. NOTE: You won't be able to run manage externals in this configuration unless you edit the Externals_CLM.cfg file to point to your branch
or if you delete your src/fates clone and allow manage_externals to check it out again, and then do the same steps to checkout the branch
from your fork. i.e \rm -rf src/fates; ./manage_externals/checkout_externals; cd src/fates; git checkout -b <newbranch> $GITUSER/<newbranch>

Then make changes and commit to your clone as normal.

To push commits on your clone to your fork.

1. `cd src/fates`
1. `git push -u $GITUSER <newbranch>`

# CTSM/FATES Developer 

When new FATES tags have gone into NGEET and we want to bring those changes into CTSM, the following steps need to happen.

1. 
1. A CTSM developer runs the standard testing for the FATES update on cheyenne and hobart using both the "aux_clm" and "fates" test lists. Any changes needed for testing go into a new tag in the NCAR fates-release fork.
1. The changes are presented as Pull Request to CTSM, and approved by a CTSM developer who updates the CTSM ChangeLog and creates a CTSM tag for the update.
1. If there are changes in the NCAR fates-release fork, those changes should be integrated into NGEET/fates as below. 



