# Introduction:

The FATES code is an external to CTSM and an optional configuration. The version of FATES that CTSM points to is a version under the NCAR/fates-release repository. Only major tags are brought to this repository from the main NGEET/fates repository. The version of FATES brought into CTSM will also undergo normal CTSM testing and as such may contain small bug fixes as needed to the FATES NGEET versions. Those bug fixes and changes will then make their way to the NGEET fates repository. FATES users and developers however, may have need to update the default version of FATES pointed to in CTSM tags and will need to update their FATES external pointed to in CTSM to a tag or branch in the NGEET FATES fork, as well as their own fork of FATES. Some of the core CTSM developers are also responsible to update the version of FATES pointed to by default CTSM as well as do the needed testing with the new version of FATES for CTSM. Core FATES developers then will also take any changes that go into NCAR/fates-release and bring it into the FATES NGEET repository. So this guide is divided into those three functions. Updating the FATES version for one's own use, update FATES for CTSM tags, and bringing FATES changes in NCAR/fates-release to the NGEET/fates repository.

## FATES user -- updating FATES for your own use

When a FATES user wants to point to a different version of FATES than CTSM is pointing to. The following steps are taken:

1. $EDITOR Externals_CLM.cfg
2. Change repo_url to your fork or to the NGEET fork and/or change the tag pointed to for FATES 
(or replace tag = <tagname> with branch = <branchname>).
3. manage_externals/checkout_externals

## CTSM Developer -- updating to a newer FATES version (without an API change)

## CTSM/FATES Developer -- updating to a newer FATES version WITH an API change

## FATES Developer -- bringing changes from NCAR/fates-release to NGEET/fates


