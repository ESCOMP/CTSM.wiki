# Running [LDF](https://github.com/NCAR/ADF/tree/clm-diags) (Land Diagnostics Framework) with CUPiD for an existing case.

## Background:
Land diagnostics were shamelessly built on work from the CAM group who built the Atmosphere Diagnostics Framework (ADF).  The implementation and development of LDF is very much a work in progress and contributions to improve the workflow, usability, and capabilities are welcome. [Sample output from LDF is in this link](https://webext.cgd.ucar.edu/I20TR/ctsm5.4.004_bgc_f09_131_HIST/lnd/computed_notebooks/_build/html/infrastructure/index.html).  

NOTE: LDF compares two cases and currently has limited observations available in regional climatology plots. It works when comparing two structured (e.g. f09) or unstructured (ne30) cases. No regridding is required for comparisons of unstructured cases!

LDF is included as an external to CUPiD in `CUPiD/externals/LDF`


In this tutorial you will:
  1) Set up the CUPID configuration file
  2) Generate LDF configuration files
  3) Launch an interactive job
  4) Run LDF
  5) Run CUPID diagnostics and webpage
  6) View the LDF webpage

----
LDF can be run in CUPiD via the following process
**NOTE** This tutorial assumes that you've already cloned CTSM with CUPID enabled and have conda environments installed.

## 1) Set up the CUPID configuration file

### 1a) Migrate to your CTSM checkout with CUPID and the land_only example 
```
cd /glade/work/$USER/ctsm_cupid_2026/tools/CUPiD
cd examples/land_only
conda activate cupid-infrastructure
```

### 1b) Create a softlink for the config file.

   > This example will create a subset of LDF output for quicker analyses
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
## 2) Generate LDF configuration files
- This step uses `CUPiD/helper_scripts/generate_ldf_config_file.py` that automatically pulls information from the CUPID `config.yml`  
- And points to an LDF template that we've provided (for plotting on structured or unstructured grids)
- The output will be an ldf_config.yml that we can use to run LDF. 
   > This example will run LDF on structured cases (e.g. f09 or 4x5 grid)
   > **DO THIS for the tutorial**
```
../../helper_scripts/generate_ldf_config_file.py --cupid-config-loc . --ldf-template ../../externals/LDF/config_clm_structured_plots.yaml --out-file ldf_config.yml

```
   > Alternatively, for the full LDF output on a BGC case
```
ln -s config_full.yml config.yml
```
---
## 3) Launch an interactive job

---
## 4) Run LDF

---
## 5) Run CUPID diagnostics and webpage

---
## 6) View the LDF webpage