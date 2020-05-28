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

These command will install the latest versions of the dependencies, but as orthoseg wasn't tested with these versions this can result in errors:
```
conda create --name orthoseg_dev tensorflow-gpu pillow rasterio geopandas owslib
conda activate orthoseg
pip install geofile-ops segmentation-models   # No conda package available
```