### Anaconda

As the scripts are written in Python, you need to use a package manager to be 
able to install the packages the scripts depend on. The rest of the installation 
manual assumes you use miniconda or anaconda and python 3.6+. 
The installer for miniconda can be found here: https://docs.conda.io/en/latest/miniconda.html.

If you need some more installation instructions, have a look here:
https://conda.io/docs/user-guide/install/index.html

### Dependent packages

Once you have conda installed, you can open a conda terminal window and create 
a new environment with the needed dependencies. 

The latest version of OrthSeg should run if you use the same versions of the 
dependencies it was tested on. 
This is possible using the orthoseg.yml file in the project as explained here: 
[Create environment from yml file](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file)

If you want to install the latest versions of the dependencies, you can do this:
```
conda create --name orthoseg tensorflow-gpu pillow rasterio geopandas owslib
conda activate orthoseg
pip install segmentation-models   # No conda package available
```

# Run an example
The repository also contains a sample project, a segmentation of "sealed surfaces": buildings, roads,...

## Train/download the segmentation neural network
Either 
