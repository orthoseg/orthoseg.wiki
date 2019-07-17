First, a few technical steps need to be taken to prepare a new segmentation project.

1. Choose a new name for the segmentation project: the "segmentation_subject". Eg. greenhouses, trees, buildings,...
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