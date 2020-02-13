# 1. General info
You can use any GIS tool you want to create the training data, as long as it can edit .gpkg files. I personally use QGIS on a windows computer, but even though in some cases I might give specific instructions based on the environment I use, I'm sure valid alternatives exist using any other GIS tool on eg. linux.

Before you start digitizing examples, it is important to put a definition of the subject you want to segment on paper, with a clear scope of things you want to include or want to exclude. While you are busy creating your training dataset this might still evolve based on examples you encounter and didn't think of at this stage, but as it is important that the training dataset is consequent, make sure the definition is/stays clear.

Creating training data is - in my experience - an iterative process. You add some samples to the training dataset, you evaluate the results, add some more,... This way you can minimize the number of training samples you need to digitize/train on which can save a lot of time.
So, the following steps need to be iterated over till you are happy with the results:

# 1. Search for good examples and add them to the training input

There are different strategies possible to find good examples to add to the training input:

## 1.1. On random locations
For the initial examples, you can use an existing dataset or just zoom to random locations distributed over the territory you want to segment. 

## 1.2. Use the result of a previous training run 

If you already did a training run, you can use the current predictions on the training dataset and the predictions on a sample dataset to look for ways to improve the training data:
1. Check the predictions on the train images to make sure there are no errors in the masks. Possibly there are features that aren't digitized precisely enough or errors in setting the label_name or image_layer in the labeldata file. If errors are found, correct them in "{subject}_labeldata" file. Remarks:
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
1. In the vector file of the segmentation result, a column "nbcoords" will be available. Order this column descending to find the polygons with the most points: often these polygons with many points are bad segmentations.

## 1.4. Add good examples found to the training dataset

The way you digitize the examples in the training dataset will influence the quality of the result significantly, so here is some advice:
   * Digitize the examples for the training process as precise as you want the result to be.
   * If you need relatively complex interpretation yourself to deduct things from the image, the AI probably won't succeed in doing it... yet. An example of something I didn't get good results with:
      * A road that goes into a forest and comes out of it a bit further might be logic to a human that it will probably continue under the trees, but this didn't work in my quick tests.
   * If you want detailed results, make sure you digitize the examples on the same ortho imagery you are going to train the network on. Certainly for subjects that have a certain height (eg. buildings, trees,...) a significant translation of eg. the roof can occur between different acquisitions that can influence the accuracy. 
   * With the default parameters, the training works on images of 512x512 pixels and the prediction on 1228x1228. So the AI won't be able to take into account more information than available on those images. So if you need to zoom out and look on larger area's than those, take in account the AI won't have this option.

If you find good examples, you can add them to the training dataset as such:
1. First, add the location that will be used to determine the extent of the image to the {subject}_labellocations file. The bounding box of the image generated for the training process will be the minx and miny of the bounding box of the polygon digitized. The width and height of the image are determined by the pixel width and pixel height as defined in the configuration files. Par example, using the default pixel width and height of 512 pixels, and a pixel size of 0.25 meter/pixel the image width and height will be 128 meter (512 pixels * 0.25 meter/pixel). Ideally you try to digitize the location polygon as close to the size as the generated image will be, this way it is clear for which area you need to digitize the exact labeled polygons in the next step.
You need to fill out the following properties for each location:
   * traindata_type (text): determines how the image generated based on this location will be used in the training. Possible values: 'train', 'validation', 'test'. 
      * locations set to 'train' will actually be used to train the AI on. 
      * locations set to 'validation' will be used during the training to crosscheck if the AI is sufficiently learning in a general way so it will be working well on data it has never seen before instead of specialising on the specific cases in the 'train' locations. The best results are obtained if 10% to 20% of the locations are set to 'validation' and try to focus on as many different common examples as possible, but evade including difficult situations in the 'validation', only set those to 'train'. 
      * optionally, you can set locations to 'test': they won't be used in the training process, but after the training run the segmentation will be applied to them, including reporting. Eg. if you have an existing dataset with examples of moderate quality or if you encounter situations you are not sure about, you can set them to 'test'.
   * description (text): optional: a description of the label location
   * image_layer (text): optional: if you want to overrule the default image layer used for this label location, you can put the image layer you want to be used here.
Remark:
   * train images can't/won't overlap: when looping through the locations digitized, if an image location overlaps with an already generated image, it will be skipped.
1. If you are adding a 'false positive', so a location where the segmentation thinks the subject is present on this location, but it isn't, you are already ready and can look for another example.
1. If you are adding a 'false negative', or any new example, now you need to digitize the actual subject in the {subject}_labeldata file. It is important to digitize all samples of the subject in the location area added in the previous step, as any surface that isn't digitized will be treated (and trained) as a 'false positive'. 
The following properties need to be filled out:
   * label_name (text): the content of the label data digitized. The label names you can use are defined in the subjects configuration file. If it is different than the ones specified there, it will be ignored.
   * description (text): optional: a description of the feature digitized.

# 2. Do a new training run
Once you have add a meaningful number of (extra) examples, you can do a (new) training run. The number of added examples that is meaningful will depend on the case, but could be any number between 10 and 50 (or more of course).

You start a training run by running the script ``run_{segment_subject}.py

This script will:
1. If the input label files have changed since the last run, the train, validation and (optional) test images are generated using the image layer (-> WMS server) provided. Corresponding masks are generated as well. 
1. Then it will start learning the neural network... till it stops to improve.
1. Next, the best network trained will be used to run a prediction on the following directories:
   * the train images ({project_dir}/training/{train_version}/train")
   * the validation images ({project_dir}/training/{train_version}/validation")
   * the test images ({project_dir}/training/{train_version}/test")
   * random test images, if/as defined in the configuration

#  3. Run segmentation on the entire territory
If the result is already of good enough quality, you can run a prediction on the entire territory. This will result in a vector file of the segmentation.
This can also be an efficient way of finding errors in the segmentation as explained higher.