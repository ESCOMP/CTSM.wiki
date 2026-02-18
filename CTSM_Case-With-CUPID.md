# Running a CTSM Case with CUPiD

In this tutorial you will:
  1) Clone CTSM to your home directory
  2) Create and customize a new case
  3) Submit your case 
  4) Look at diagnostic plots after the case has finished and CUPID runs LDF and ILAMB for you.

----
## 1) Clone CTSM
Tutorial example requires that you have an updated branch of CTSM. The example below will create a new clone on derecho.  If you already have a CTSM clone on derecho and feel comfortable with git commands feel free to create a new branch with an updated checkout.

1a) Log onto derecho

1b) clone ctsm 
```
cd ~
git clone https://github.com/ESCOMP/CTSM.git ctsm5.4 
git describe
````
  - What tag did you checkout?  It needs to be later than 5.4.021 for CUPID to work.

1c) create a branch and update submodules
```
git checkout -b ctsm_cupid_tutorial
./bin/git-fleximod update
```

----
## 2) Create and customize your case

2a) Create a new case
```
cd ~/ctsm5.4/cime/scripts/
mkdir /glade/work/$USER/ctsm5.4

export CASE=ctsm5.4.021_clm6_BGCcrop_crujra_4x5_2000 

./create_newcase --case /glade/work/$USER/ctsm5.4/$CASE
--compset I2000Clm60BgcCropCrujra --res f45_g37 --run-unsupported

cd /glade/work/$USER/ctsm5.4/$CASE
```
- What kind of compset is this?
- What resolution are you running?

2b) Customize your case
```
./xmlchange STOP_OPTION=nyears
./xmlchange STOP_N=5
./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=1:00:00

echo "use_init_interp = .true." >> user_nl_clm

echo "finidat = '/glade/campaign/cesm/development/cross-wg/diagnostic_framework/CESM_output_for_testing/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST/rest/2000-01-01-00000/ctsm5.4.002_clm6_BGCcrop_crujra_4x5_HIST.clm2.r.2000-01-01-00000.nc' " >> user_nl_clm
```

2c) Add CUPID modifications here

2d) Run in our special tutorial queue
```

```
2e) Setup and build your case

```
./case.setup  
qcmd -- ./case.build 
```
Check: does this case look like you'd expect?
HINT: You can compare lnd_in files with the baseline case.

2f) Submit your case

``` 
./case.submit 
```

 