This page is still under construction... if you want more info, contact me ;-)...

### Python package/environment manager

As the scripts are written in Python, a package manager is needed to install the packages the scripts depend on. The rest of the installation manual assumes you use miniconda or anaconda and python 3.6+, but using pip and ideally a virtual environment manager is obviously possible as well. 
The installer for miniconda can be found here: https://docs.conda.io/en/latest/miniconda.html.

If you need some more installation instructions, have a look here:
https://conda.io/projects/conda/en/latest/user-guide/install/index.html

### Download/clone orthoseg
orthoseg is (at the moment) not packaged as a conda or pypi package yet. So you need to download or clone it yourself from this repository. The directory you download/clone it to will be referred to as <orthoseg_path> further on.

### Install dependent packages

Once you have conda installed, you can open a conda terminal window and create 
a new environment with the needed dependencies. 

Because the anaconda default channel lags behind in several of the important packages used, the conda-forge channel is used.


***

Remark

In general it is strongly recommended when using conda to install everything from the same channel, eg. either defaults or conda-forge. Ending up with a mixture of packages from multiple channels for the dependencies of orthoseg can lead to import problems. At the time of writing I use the defaults channel, as it contains the newest version of tensorflow. See the conda-forge section on using multiple channels for more details.

***

The following commands will create a new environment, make conda-forge the default channel and install the needed dependencies:
```
conda create --name orthosegdev 
conda activate orthosegdev
conda config --env --add channels conda-forge
conda config --env --set channel_priority strict
conda install python=3.8 pillow rasterio geopandas=0.8 pygeos owslib cudatoolkit=10.1 cudnn

# For the following packages, no conda package is available or -for tensorflow- no recent version.
pip install "tensorflow>=2.2" "segmentation-models>=1.0" "geofileops>=0.0.4"   
```
