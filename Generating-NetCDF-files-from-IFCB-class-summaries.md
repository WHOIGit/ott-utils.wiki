Required Python packages:

* scipy
* Pandas
* netCDF4
* Munch
* PyYAML

Clone this repository, making sure to use the `--recursive` flag.

    git clone --recursive https://github.com/joefutrelle/ott-utils

Inside the cloned directory, edit `config.yml` and modify the metadata entries for your deployment. In addition to metadata you can specify a time binning frequency and a threshold type to use (leave blank for default, or specify "opt" or "adhoc").

Run `classsummary2netcdf.py` specifying input and output directories. The input directory should contain files with names like `summary_allTB2015.mat`. If the output directory does not exist, it will be created.

    python classsummary2netcdf.py my_input_dir my_output_dir

The script will not print anything. It will create one NetCDF file for each yearly class summary, in the output directory.