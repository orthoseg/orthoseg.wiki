### Python package/environment manager

As the scripts are written in Python, a package manager is needed to install the packages the scripts depend on. The rest of the installation manual assumes you use miniconda or anaconda and python 3.6+, but using pip and ideally a virtual environment manager is obviously possible as well. 
The installer for miniconda can be found [here](https://docs.conda.io/en/latest/miniconda.html).

If you need some more installation instructions, have a look [here](https://conda.io/projects/conda/en/latest/user-guide/install/index.html).

### Install orthoseg + dependent packages

Once you have conda installed, you can open a conda terminal window and create 
a new environment with the needed dependencies. 

The latest version of orthoseg should run if you use the same versions of the 
dependencies it was tested on. 
This is possible using the orthoseg.yml file in the project. For this, start an anaconda/miniconda prompt and run
``` 
conda env create -f <orthoseg_path>\orthoseg.yml 
```

You can also install the latest versions of the dependencies, but as orthoseg wasn't tested with these versions this could result in errors. The following commands will install the latest version of orhoseg + its dependencies:
```
conda create --name orthoseg tensorflow-gpu pillow rasterio geopandas owslib
conda activate orthoseg
pip install orthoseg   # No conda package available
```


***
**Remark** 

In general it is strongly recommended when using conda to install everything from the same channel, eg. either defaults or conda-forge. Ending up with a mixture of packages from multiple channels for the dependencies of orthoseg can lead to import problems. At the time of writing I use the defaults channel, as it contains the newest version of tensorflow.
See the [conda-forge section on using multiple channels](http://conda-forge.org/docs/user/tipsandtricks.html#using-multiple-channels) for more details.

***
