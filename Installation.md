### Python package/environment manager

As the scripts are written in Python, a package manager is needed to install the packages the scripts depend on. The rest of the installation manual assumes you use miniconda or anaconda and python 3.8+. Using pip and ideally a virtual environment manager is possible as well, but some dependencies are a bit more difficult to install without using conda. 
The installer for miniconda can be found [here](https://docs.conda.io/en/latest/miniconda.html).

If you need some more installation instructions for miniconda, have a look [here](https://conda.io/projects/conda/en/latest/user-guide/install/index.html).

### Install orthoseg + dependent packages

The following commands will:
* create a new environment
* make conda-forge the default channel
* install the dependencies that are available as conda packages
* install orthoseg using pip, as orthoseg and some dependencies are not available as a conda package

```
conda create --name orthoseg 
conda activate orthoseg
conda config --env --add channels conda-forge
conda config --env --set channel_priority strict
conda install -y python=3.9 geofileops owslib pillow pycron pyproj rasterio "cudatoolkit>=11.2,<11.3" cudnn h5py numpy
pip install orthoseg
```

There are also some scripts available that do the same things, here: https://github.com/orthoseg/orthoseg/tree/master/install_scripts

***
**Remarks** 

1. In general it is strongly recommended when using conda to install everything from the same channel, eg. either defaults or conda-forge. Ending up with a mixture of packages from multiple channels for the dependencies of orthoseg can lead to import problems. The install script will setup the environment so dependencies will maximally be installed from conda-forge.
See the [conda-forge section on using multiple channels](http://conda-forge.org/docs/user/tipsandtricks.html#using-multiple-channels) for more details.
2. The installation scripts were - even though they are bash scripts - tested only on windows, but normally they should work on linux as well. To be able to run them on windows, the easiest is to install ["GitHub Desktop"](https://desktop.github.com/)
***
