### Python package/environment manager

As the scripts are written in Python, a package manager is needed to install the packages the scripts depend on. The rest of the installation manual assumes you use miniconda or anaconda and python 3.6+, but using pip and ideally a virtual environment manager is obviously possible as well. 
The installer for miniconda can be found here: https://docs.conda.io/en/latest/miniconda.html.

If you need some more installation instructions, have a look here:
https://conda.io/projects/conda/en/latest/user-guide/install/index.html

### Install dependent packages

Once you have conda installed, you can open a conda terminal window and create 
a new environment with the needed dependencies. 

The latest version of orthoseg should run if you use the same versions of the 
dependencies it was tested on. 
This is possible using the orthoseg.yml file in the project. For this:
1. clone/download the orthoseg project to your computer, eg. to c:\projects_github\orthoseg
1. start an anaconda/miniconda prompt and run
``` 
conda env create -f c:\projects_github\orthoseg\orthoseg.yml 
```

If you need more info about this, look here: [Create environment from yml file](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file)

You can also install the latest versions of the dependencies, but as orthoseg wasn't tested with these versions this can result in errors. The following commands will install the latest version of the dependencies of orthoseg:
```
conda create --name orthoseg tensorflow-gpu pillow rasterio geopandas owslib
conda activate orthoseg
pip install segmentation-models   # No conda package available
```

### Download/clone orthoseg
orthoseg is (at the moment) not packaged as a conda or pypi package. So you need to download or clone it yourself from this repository.