This repository contains some scripts that should make it easy to train a neural network to segment certain features on orthophotos.

This is a step by step guide on how to do this using these scripts.

Remark: this is under construction!!!

1. Basic preparations for your own segmentation project
   1. Make a copy of run_greenhouse.py to "run_<segmentation_subject>.py"
   1. Edit the following variables to your liking/needs:
      * base_dir: the directory you want your segmentation project(s) to be placed in
      * segment_subject: this is your subject you want to be segmented, eg. water, roads,...
      * WMS_SERVER_URL: the URL to the WMS server you want to get your images from
   1. Create the "project directory" for the project: {base_dir}\{segment_subject}
   1. Prepare the training input directory
      1. Create a subdirectory "input_labels" in the project directory for the training data
      1. Create a shapefile for the train data (name: "{subject}_trainlabels.shp"). The shape file needs to have the following columns:
         * descr (text)
         * usebounds (integer, 0 or 1)
         * burninmask: (integer, 0 or 1)
      1. Create a shape file for the validation data (name: "{subject}_validationlabels.shp"), with the same columns as the train shapefile.
      1. Create a shape file for the test data (name: "{subject}_testlabels.shp"), with the same columns as the train shapefile.

1. Create + optimize your training dataset by iterating the training process as much as needed
   1. Add samples to the input for the training. There are different strategies possible to find good examples to add.
      1. For the initial examples, you can use an existing dataset or just zoom to random locations distributed over the territory you want to. 
      1. After you did a training run, you can look to the current predictions to look for ways to improve the training data:
         * Check the predictions on the train images to make sure there are no errors in the masks. Possibly there are features that aren't digitized precisely enough or errors in setting the usebounds or burninmask columns. If errors are found, correct them in "{subject}_trainlabels.shp". Remarks:
            * If you open the directory with the predictions and set the view to ag. "large tiles", you will see the original image, followed by the mask and by the prediction, so you can easily compare them.
            * The file names of the predictions are prefixed with the percentage overlap between the mask and the prediction, so examples with problems will be shown first in the directory. 
         * Check the predictions on the validation images the same way.
         * If available, check the predictions on the test images
         * Check the predictions on the "random" test images. These are especially useful to find false positives: locations that are segmented as being the "subject", but they are actually something else. Because there aren't masks available for them, these prediction file names are prefixed with the percentage of white pixels, so the ones with the biggest potential errors will be shown first.
      1. If a run has been done on the entire territory, a vectorized file of the segmentation will be available. Using this, there are several options to look for new examples using it:
         * Do overlays with existing datasets that can help to find missing examples.
         * Check locations in a random way distributed on the territory to find segmentation errors.
   1. Add samples to the train shapefile. these are the digitizations that will actually be used to train the neural network:
      * descr (text): in this column you can give an (optional) short description of the example
      * usebounds (integer, 0 or 1): if value is 1, the location of the feature will be used later in the process to create a "train" image + mask there. More specific: 
         * the train image generated will be 20 pixels to the left and down of the left-bottom corner of the bounding box of the feature. 
         * train images can't/won't overlap: when looping through the features, if an image to be generated would overlap with an already generated image, it will be skipped.
      * burninmask: (integer, 0 or 1): if value is 1, the feature is treated as a positive example for the subject and will be burned in the masks generated. If the value is 0, the location can be used (if usebounds = 1), but the geometry won't be used to burn in the mask. This way you can define "negative" examples for the training to evade false positives of the subject. Typically you won't define those in the initial set, but it will be necessary to add them when optimizing later on.
   1. Add samples to the validation shapefile: ideally, digitize +- 10% to 20% of the number of parcels in the train shapefile in the validation shapefile. These will be used to validate that the training isn't specialising too much on the training examples. The best results are obtained if the validation samples are typical examples, don't include very difficult ones. 
   1. Optionally, you can add samples to the test shapefile. They aren't used in the training process, but after the training run the segementation will be applied to them including reporting. Eg. if you have an existing dataset with examples of moderate quality or if you encounter situations you are not sure about, you can digitize them here.
   1. Once you have add a meaningful number of extra number of examples, you can do a new training run:
      1. Run script "run_<segmentation_subject>.py". This script will:
         1. Based on the shape files the train, validation and (optional) test images are generated using the WMS server provided. Corresponding masks are generated as well. If the shape files have changed since the last run, the train/validation images will be automatically regenerated.
         1. If the random test files don't exist yet, create those. 
         1. Then it will start learning the neural network... till it stops to improve.
         1. Next, the best network trained will be used to run a prediction on the following directories:
            * the train images (<project_dir>\training\train_...")
            * the validation images (<project_dir>\training\validation_...")
            * the test images based on the test labels shapefile (<project_dir>\training\test")
            * random test images (<project_dir>\training\test_random")
(<project_dir>\training\test_all_known_input...")
   1. If the result is already of good enough quality, you can run a prediction on the entire territory.