You can use any GIS tool you want to create the training data, as long as the result can be saved as shape files with the columns described in the section "technical preparation". I personally use QGIS on a windows computer, but even though in some cases I might give specific instructions based on the environment I use, I'm sure valid alternatives exist using any other GIS tool on eg. linux.

Before you start digitizing examples, it is important to put a definition of the subject you want to segment on paper, with a clear scope of things you want to include or want to exclude. While you are busy creating your training dataset this might still evolve based on examples you encounter and didn't think of at this stage, but as it is important that the training dataset is consequent, make sure the definition is/stays clear.

Creating training data is - in my experience - an iterative process. You add some samples to the training dataset, you evaluate the results, add some more,... So, the following steps need to be iterated over till you are happy with the results:

# 1. Search for good examples and add them to the training input

There are different strategies possible to find good examples to add to the training input:

## 1.1. On random locations
For the initial examples, you can use an existing dataset or just zoom to random locations distributed over the territory you want to segment. 

## 1.2. Use the result of a previous training run 

If you already did a training run, you can use the current predictions on the training dataset and the predictions on a sample dataset to look for ways to improve the training data:
1. Check the predictions on the train images to make sure there are no errors in the masks. Possibly there are features that aren't digitized precisely enough or errors in setting the usebounds or burninmask columns. If errors are found, correct them in "{subject}_trainlabels.shp". Remarks:
   * If you open the directory with the predictions and set the view in eg. "Windows explorer" to "large tiles", you will see the original image, followed by the mask and by the prediction, so you can easily compare them.
   * The file names of the predictions are formatted this way: `<prediction_quality>_<x_min>_<y_min>_<x_max>_<y_max>_<nb_pix_x>_<nb_pix_y>_<image_type>.tif`
      * <prediction_quality>: is the percentage overlap between the mask (as digitized in the training dataset) and the prediction, so examples with problems will have a small percentage overlap and will be shown first in the directory.
      * <x_min>,...: these are the coordinates of the location of the image. So if you want to correct a digitization of an image in eg. QGIS, you can: 
         1. copy/paste the <x_min>_<y_min> to the "coordinate" field the status bar (below) in QGIS
         2. replace the "_" by ","
         3. press the ENTER key, and you'll be in the right location.
      * <image_type>: 'mask' for the digitized mask, 'pred' for the prediction,...
1. Check the predictions on the validation images the same way.
1. If available, check the predictions on the test images
1. Check the predictions on the "random" test images. These are especially useful to find false positives: locations that are segmented as being the "subject", but they are actually something else. Because there aren't masks available for them, these prediction file names are prefixed with the percentage of white pixels, so the ones with the biggest potential "false-positive" errors will be shown first.

## 1.3. Use the vectorised result of a prediction on the entire territory

If a run has been done on the entire territory, a vectorized file of the segmentation will be available. Using this, there are several options to look for new examples using it:
1. Do overlays with existing datasets that can help to find missing examples.
1. Check locations in a random way distributed on the territory to find segmentation errors.
1. In the vector file of the segmentation result, a column "number_points" will be available. Order this column descending to find the polygons with the most points: often these polygons with many points are bad segmentations.

## 1.4. Add good examples found to the training dataset

The way you digitize the examples in the training dataset will influence the quality of the result significantly, so here is some advice:
   * Digitize the examples for the training process as precise as you want the result to be.
   * If you need relatively complex interpretation yourself to deduct things from the image, the AI probably won't succeed in doing it... yet. An example of something I didn't get good results with:
      * A road that goes into a forest and comes out of it a bit further might be logic to a human that it will probably continue under the trees, but this didn't work in my quick tests.
   * If you want detailed results, make sure you digitize the examples on the same ortho imagery you are going to train the network on.
   * With the default parameters, the training works on images of 512x512 pixels and the prediction on 1228x1228. So the AI won't be able to take into account more information than available on those images. So if you need to zoom out and look on larger area's than those, take in account the AI won't have this option.

If you find good examples, you can add them to one of the following training input datasets:
1. The "train" dataset: these are the digitizations that will actually be used to train the neural network. You need to fill out the following properties for each example:
   * descr (text): in this column you can give an (optional) short description of the example
   * usebounds (integer, 0 or 1): if value is 1, the location of the feature will be used later in the process to create a "train" image + mask there. More specific: 
      * the train image generated will be 20 pixels to the left and down of the left-bottom corner of the bounding box of the feature. 
      * train images can't/won't overlap: when looping through the features, if an image to be generated would overlap with an already generated image, it will be skipped.
   * burninmask: (integer, 0 or 1): if value is 1, the feature is treated as a positive example for the subject and will be burned in the masks generated. If the value is 0, the location can be used (if usebounds = 1), but the geometry won't be used to burn in the mask. This way you can define "negative" examples for the training to evade false positives of the subject. Typically you won't define those in the initial set, but it will be necessary to add them when optimizing later on.
1. The "validation" dataset: ideally, digitize +- 10% to 20% of the number of parcels in the train dataset in the validation validation. These will be used to validate that the training isn't specialising too much on the training examples. The best results are obtained if the validation samples are typical examples, don't include very difficult ones. 
1. Optionally, you can add samples to the test dataset. They aren't used in the training process, but after the training run the segementation will be applied to them including reporting. Eg. if you have an existing dataset with examples of moderate quality or if you encounter situations you are not sure about, you can digitize them here.

# 2. Do a new training run
Once you have add a meaningful number of (extra) examples, you can do a (new) training run. The number of added examples that is meaningful will depend on the case, but could be any number between 10 and 50 (or more of course).

You start a training run by running the script ``run_<segmentation_subject>.py

This script will:
1. Based on the shape files the train, validation and (optional) test images are generated using the WMS server provided. Corresponding masks are generated as well. If the shape files have changed since the last run, the train/validation images will be automatically regenerated.
1. Then it will start learning the neural network... till it stops to improve.
1. Next, the best network trained will be used to run a prediction on the following directories:
   * the train images (<project_dir>\training\train_...")
   * the validation images (<project_dir>\training\validation_...")
   * the test images based on the test labels shapefile (<project_dir>\training\test")
   * random test images (<project_dir>\training\test_random")
(<project_dir>\training\test_all_known_input...")

#  3. Run segmentation on the entire territory
If the result is already of good enough quality, you can run a prediction on the entire territory. This will result in a vector file of the segmentation.
This can also be an efficient way of finding errors in the segmentation as explained higher.