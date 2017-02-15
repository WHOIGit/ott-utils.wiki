Make sure you have the Python packages `Munch` and `PyYAML` installed (depending on platform you may need to run this using `sudo`).

    pip install Munch PyYAML

Clone this repository, making sure to use the `--recursive` flag.

    git clone --recursive https://github.com/joefutrelle/ott-utils

Inside the cloned directory, edit `config.yml` with correct metadata for your deployment.

Run `classsummary2netcdf.py` specifying input and output directories. The input directory should contain files with names like `summary_all2015TB.mat`. If the output directory does not exist, it will be created.

    python classsummary2netcdf.py my_input_dir my_output_dir

The script will not print anything. It will create one NetCDF file for each yearly class summary, in the output directory.