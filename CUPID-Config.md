# CUPiD Configuration

While we’re waiting for CUPiD, let’s revisit the famous config.yml file. It’s delineated

## data_sources Section

The first section in the config.yml file is data_sources:

data sources section of config.yml

This typically does not need to be edited by the user, and may be removed in favor of command-line arguments to the cupid-diagnostics script. It points CUPiD to the notebook library and also tells CUPiD where to execute the notebooks (we want the notebooks to be run in the output directory rather than the nblibrary directory).

## computation_config Section

Much like the data_sources section, this section typically does not need to be modified by users and may turn into command-line arguments. It provides the name of the conda environment to run notebooks in by default (users can specify different environments for individual notebooks), and it also sets logging information:

computational configuration section of config.yml

## global_params Section

There are some parameters that are passed to every notebook. These are typically variables associated with the runs being compared (things like CESM case names, location of data, length of the run, and so on). For land_only, there are some parameters we want to pass to every land notebook and they are included here as well:

global parameters section of config.yml

## time_series Section

One of the data standardization tasks CUPiD does is converting CESM history files to time series files (rather than have many variables at a single time level, these files are a single variable at many time levels). The notebooks provided for this tutorial read history files, and the interface for this section is still under development, so we won’t spend much time discussing it.

time series generation section of config.yml

Want to generate a timeseries?

## compute_notebooks Section

This section tells CUPiD what notebooks to run, and what parameters should be passed to that notebook in addition to the ones listed in global_params. CUPiD will always run the infrastructure section, and the user can specify what components (atm, ocn, lnd, etc) should also be run. By default, CUPiD will run all the notebooks in this section.

The first key under each component (e.g. ILAMB) is the name of a notebook, and CUPiD will look in nblibrary/{component} for that file. In this example, CUPiD will run nblibrary/lnd/ILAMB.ipynb. You can provide more than one notebook per component. So you can run both ILAMB and LDF for example.

compute notebooks section of config.yml

## book_toc Section

After running all the notebooks specified in compute_notebooks, CUPiD can use Jupyter Book to create a website. Unfortunately there is not a great way to view HTML files that are stored on the NCAR super computers, so for this tutorial we will copy the HTML pages and images to your local desktop and look at them there. You could also run the notebooks that are created.

To build the website, however, the book_toc section lays out how to organize the notebooks into different chapters. Our examples organize the pages by component, but in other cases it may make sense to group notebooks differently (e.g. global surface plots in one section, time series plots of global means in another).

jupyter book table of contents section of config.yml

## book_config_keys Section

This section is used to set the title of the [Jupyter Book](https://jupyterbook.org/en/stable/intro.html) webpage. It should probably be combined with the book_toc section, or maybe it should be a command line argument instead.

jupyter book configuration section of config.yml




---
---

### [Next](https://github.com/ESCOMP/CTSM/wiki/CTSM_Case-With-CUPID) running CUPID with a CTSM case submission