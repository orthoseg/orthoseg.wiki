# Anaconda
As the scripts are written in Python, it is a good idea to use a package manager to install the packages the scripts depend on. The rest of the installation manual assumes you use conda and python 3.6+. The installer for anaconda can be found here: [Anaconda download](https://www.anaconda.com/download/).

If you need some more installation instructions, have a look here: [Anaconda installation](https://conda.io/docs/user-guide/install/index.html)

# Dependent packages
Once you have anaconda installed, you can open an anaconda terminal window, create a new conda environment + install needed dependencies like this:

```
conda create --name orthoseg tensorflow-gpu pillow rasterio geopandas owslib
conda activate orthoseg
pip install segmentation-models   # No conda package available
```

# Run an example
The repository also contains a sample project, a segmentation of "sealed surfaces": buildings, roads,...

## Train/download the segmentation neural network
Either 
