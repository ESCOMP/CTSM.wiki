# Running [ILAMB](http://ilamb.org) with CUPiD for an existing case

## Background:
The International Land Model Benchmarking package (ILAMB) was built as part of the DOE's RUBISCO project and provides a way to compare model cases with various observations. 

ILAMB: 
- Can work on raw history files or single variable timeseries.
- Uses dictionaries to translate model variable names and units for comparison with observations.
- Can compare multiple cases at different spatial resolutions.
- Requires regular lat-lon grids, so history files from unstructured grids have to be regridded (currently not supported in CUPID).

ILAMB is an external to CUPiD in `tools/CUPiD/externals/LIAMB`

---
## ILAMB can be run in CUPiD via the following steps

In this tutorial you will:
  1) Set up the CUPID configuration file
  2) Generate CUPID configuration files
  3) Launch an interactive job
  4) Run CUPID
  5) Run CUPID diagnostics and webpage
  6) View the ILAMB webpage

**NOTE** This tutorial assumes that you've already cloned CTSM with CUPID enabled and have the CUPID conda environments installed.

----
## 1) Set up the CUPID configuration file

### 1a) Migrate to your CTSM checkout with CUPID and the land_only example 

```
cd /glade/work/$USER/ctsm_cupid_2026/tools/CUPiD
cd examples/land_only
conda activate cupid-infrastructure
```

### 1b) Create a softlink for the config file.

   > This example will create a subset of LDF output for quicker analyses. 
   > **DO THIS for the tutorial**
```
ln -s config_subset.yml config.yml
```

   > Alternatively, for the full LDF output on a BGC case
```
ln -s config_full.yml config.yml
```

### 1c) Modify the `config.yml` file

You can customize your post processing by modifying the cases or time period being analyzed, variables being plotted and more.  **This is not needed** for the purposed of this tutorial, but it's helpful to see what's in your CUPID config file, so have a look 

---
## 2) Generate CUPID configuration files

- This step uses `CUPiD/helper_scripts/generate_ilamb_config_files.py` that automatically pulls information from the CUPID `config.yml`
- Users define the run-type for a BGC or SP case. 
   - For the tutorial we've also included an option for a subset of BGC data.  
- The output needed to run ILAMB will be generated in the current `CUPiD/examples/land_only` directory.

   > This example will run ILAMB for a BGC case on fewer variables.
   > **DO THIS for the tutorial**, when you run ILAMB (below) it will take about 30 minutes on the 4x5 resolution example provided.
```
${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py --cupid-config-loc . --run-type BGC_subset --cupid-root ../../
```

   > To run full ILAMB anlayses for a BGC case use this `--run-type`, when you run ILAMB (below) it will take about 90 minutes on the 4x5 resolution example provided.
```
${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py --cupid-config-loc . --run-type BGC --cupid-root ../../
```

   > OR, for the full ILAMB output on an SP case: (not tested at this time)
```
${CUPID_ROOT}/helper_scripts/generate_ilamb_config_files.py --cupid-config-loc . --run-type SP --cupid-root ../../
```

- **HINT:** If you want to add more models to the comparison, just add them to the `model_setup.txt` file that was just created

---
## 3) Launch an interactive job on casper

TODO point to the tutorial queue
```
export PBS_ACCOUNT=P93300041
qinteractive -l select=1:ncpus=16:mpiprocs=16:mem=100G -q casper@casper-pbs -l walltime=02:00:00 -A $PBS_ACCOUNT 
```

---
## 4) Run ILAMB

- NOTE: If an `ILAMB_output` directory already exists in `CUPiD/examples/land_only`, rename or remove it

### 4a) Activate the conda environment

```
module load conda
conda activate cupid-analysis
export ILAMB_ROOT=../../ilamb_aux
```

### 4b Run ILAMB

   > This example will run ILAMB for a BGC case on fewer variables for quicker analyses.
   > **DO THIS for the tutorial**
```
mpiexec ilamb-run --config ilamb_nohoff_final_CLM_BGC_subset.cfg --build_dir ILAMB_output/ --df_errs ${ILAMB_ROOT}/quantiles_Whittaker_cmip5v6.parquet --define_regions ${ILAMB_ROOT}/DATA/regions/LandRegions.nc ${ILAMB_ROOT}/DATA/regions/Whittaker.nc --regions global --model_setup model_setup.txt --filter .clm2.h0a
```

   > for the full ILAMB output on a BGC case:
```
mpiexec ilamb-run --config ilamb_nohoff_final_CLM_BGC.cfg --build_dir ILAMB_output/ --df_errs ${ILAMB_ROOT}/quantiles_Whittaker_cmip5v6.parquet --define_regions ${ILAMB_ROOT}/DATA/regions/LandRegions.nc ${ILAMB_ROOT}/DATA/regions/Whittaker.nc --regions global --model_setup model_setup.txt --filter .clm2.h0a
```

**BE PATIENT** You'll see the following message on the screen stating: 
```
Setting up model results from model_setup.txt
````
This also takes a while, so let ILAMB do it's thing... this example takes about 30 minutes to complete.

---
## 5) Run CUPID diagnostics and webpage

After ILAMB has finished you can build CUPID web pages

- First exit your interactive casper session
```
exit
```
- Then run cupid diagnostics
```
conda deactivate 
conda activate cupid-infrastructure
cupid-diagnostics -lnd
```

- After diagnostics finish, run cupid webpage
```
cupid-webpage
```

**Note:** you can always remove a computed notebook & re-run cupid-diagnostics to get an updated version, e.g. if you run this before the LDF output exists and you want to rerun LDF and ILAMB later.

---
## 6) View the CUPiD and ILAMB webpages

You can also copy it to your local machine
- Open a terminal locally
- Move to your Desktop
- Set your username on derecho in the _export_ command, below. 
```
export USER=username
scp -r $USER@derecho.hpc.ucar.edu:/glade/work/$USER/ctsm_cupid_2026/tools/CUPiD/examples/land_only/computed_notebooks .
```


---
---

### [Next](https://github.com/ESCOMP/CTSM/wiki/CTSM_Case-With-CUPID) running CUPID with a CTSM case submission 

### [Back](https://github.com/ESCOMP/CTSM/wiki/LMWG-Winter-Meeting-2026:-CTSM%E2%80%90CUPID-Tutorial#welcome-to-the-ctsm-cupid-tutorial) to the Main LMWG-CUPiD Tutorial Page
