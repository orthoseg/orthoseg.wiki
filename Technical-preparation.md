First, a few technical steps need to be taken to prepare a new segmentation project.

1. Choose a new name for the segmentation project: the {segment_subject}. Examples could be greenhouses, trees, buildings,...
1. Make a copy of config/segmentsubject_template.ini to "{segment_subject}.py", and edit the following variables to your needs:
   * in section [general]: segment_subject: the subject name choosen
   * in section [train]: image_layer: the default image layer to get images from for training. Remark: you can overrule this default layer per location in the train data
   * in section [predict]: image_layer: the image layer you want to run predictions on with this config
1. If the image layer needed for training/predicting isn't configured yet, configure it in config/image_layers.ini
1. Create the "project directory" for the project: {base_dir}\{segment_subject}
1. Prepare the training input directory
   1. Create a subdirectory "input_labels" in the project directory for the training data
   1. Create a new geopackage file for the locations you want to generate images for during the training (file name: "{subject}_labellocations.gpkg", layer name: {subject}_labellocations). The layer needs to have the following columns:
      * traindata_type (text): determines how the image generated based on this location will be used in the training. Possible values: 'train', 'validation', 'test'
      * description (text): optional: a description of the label location
      * image_layer (text): optional: if you want to overrule the default image layer used for this label location, you can put the image layer you want to be used here.
   1. Create a new geopackage file for the label data (file name: "{subject}_labeldata.gpkg", layer name: {subject}_labeldata). The layer needs to have the following columns:
      * label_name (text): the content of the label data digitized. At the moment all label names 
      * description (text): optional: a description of the label location

