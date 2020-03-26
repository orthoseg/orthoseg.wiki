Once the installation is completed, you can run the sample project included. The project is an easy way to get started and should give a good idea on how you can start your own segmentation project. 

It contains:
* a training dataset that can be used to train a network to detect football fields
* a sample of the basic configuration for a typical project
* a sample of the default directory structure used by orthoseg

Remark: the training data is as small as possible to give some results, but is not at all meant to offer a high quality detection.

Running the project is quite easy. If the installation was succesfull, the only thing you need to do is 
1. start a conda command prompt
2. activate the orthoseg environment: `conda activate orthoseg`
3. navigate to the folder where you downloaded the orthoseg project to: 
   `cd <orthoseg_direcory>` 
4. run orthoseg, with the -s command line switch to download the sample_projects directory to your home folder and run the sample project(s): 
   `python orthoseg/orthoseg.py -s`

Now "orthoseg" will start running the tasks as configured in [sample_projects/tasks.csv](https://github.com/theroggy/orthoseg/blob/master/sample_projects/tasks.csv). By default these are:
1. action **load_images** for footballfields.ini: this action fills the image cache of the layer you want to use to find the subject in, in this example footballfields.
1. action **train** for footballfields.ini: this action will train a neural network using all default settings and using the training data in the directory [sample_projects/footballfields/labels](https://github.com/theroggy/orthoseg/tree/master/sample_projects/footballfields/labels)
1. action **predict** for footballfields.ini: this action will perform a prediction (= segementation) on all images downloaded in step 1.
1. action **postprocess** for footballfields.ini: this action will postprocess the predictions as some vector files. The results will be put in sample_projects/footballfields/result_vector