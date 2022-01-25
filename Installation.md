### Python package/environment manager

As the scripts are written in Python, a package manager is needed to install the packages the scripts depend on. The rest of the installation manual assumes you use miniconda or anaconda and python 3.8+, but using pip and ideally a virtual environment manager is obviously possible as well. 
The installer for miniconda can be found [here](https://docs.conda.io/en/latest/miniconda.html).

If you need some more installation instructions for miniconda, have a look [here](https://conda.io/projects/conda/en/latest/user-guide/install/index.html).

### Install orthoseg + dependent packages

Once you have conda installed, the easiest way to install orthoseg is to use the install_orthoseg scripts included in the project. These script will create a new conda environment, install all necessary dependencies and install orthoseg. 

The install script, 'install_orthoseg.sh' can be downloaded here: https://github.com/theroggy/orthoseg/tree/master/install_scripts

If you want to install orthoseg without conda or,... you can look in the script to see the relevant dependencies.

***
**Remarks** 

1. In general it is strongly recommended when using conda to install everything from the same channel, eg. either defaults or conda-forge. Ending up with a mixture of packages from multiple channels for the dependencies of orthoseg can lead to import problems. The install script will setup the environment so dependencies will maximally be installed from conda-forge.
See the [conda-forge section on using multiple channels](http://conda-forge.org/docs/user/tipsandtricks.html#using-multiple-channels) for more details.
2. The installation scripts were - even though they are bash scripts - tested only on windows, but normally they should work on linux as well. To be able to run them on windows, the easiest is to install ["GitHub Desktop"](https://desktop.github.com/)
***
