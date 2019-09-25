First, a few technical steps need to be taken to prepare a new segmentation project.

1. Choose a new name for the segmentation project: the {segment_subject}, par example 'greenhouses', 'trees', 'buildings',...
1. Make a copy of config/segmentsubject_template.ini to "{segment_subject}.py", and edit the following variables to your needs:
   * in section [general]
      * segment_subject: the subject name choosen
      * label_names_to_use: the label names in the label data that will actually be used for the training. Features in the training data that have a label_name that isn't in this list will be ignored. Remark: at the moment, orthoseg only supports segmentation of one class per project/subject. So alle label names listed here will be treated as the same segmentation class in the training and output.
   * in section [train]
      * image_layer: the default image layer to generate images from for the training. Remark: you can overrule this default layer per location in the training data
   * in section [predict]: 
      * image_layer: the image layer you want to run predictions on with this config
1. If the image layer needed for training/predicting isn't configured yet, configure it in config/image_layers.ini. Per layer you need to fill out the following properties:
   * wms_server_url: the wms server url
   * wms_layernames: the wms layer name to use to get the images
   * wms_layerstyles: the style name to use (typically 'default')
   * projection: the projection to get the images
   * wms_version: the WMS version to use (typically 1.1.1 or 1.3.0)
   * nb_concurrent_calls: optional: maximum nb of parallel calls 
   * random_sleep: optional: apply a random nb of secs of sleep between calls to evade stressing the wms server too much
   * bbox: optional: only load images in this bbox (eg. 140000, 170000, 180000, 220000)
   * roi_filepath: optional: path to a file containing the region of interest you want to use
1. Create the "project directory" for the project: {base_dir}\{segment_subject}
1. Prepare the training input directory
   1. Create a subdirectory "input_labels" in the project directory for the training data
   1. Create a new geopackage file for the label data. In this file you digitize polygons that will be used to learn the AI how the subject you want it to detect looks like. File name to use: "{subject}_labeldata.gpkg", layer name: {subject}_labeldata). The layer needs to have the following columns:
      * label_name (text): the content of the label data digitized. The label names you can use are defined in . If it is different it will be ignored.
      * description (text): optional: a description of the feature
   1. Create a new geopackage file for the label locations. In this file the locations you want to generate images for to use during the training need to be digitized. Mind: the images that will be generated for the training will use the minx and miny of the bounding box of the location digitized, and have the pixel width and pixel height as defined in the configuration files (general.ini or {segment_subject}.ini). File name to use: "{subject}_labellocations.gpkg", layer name: {subject}_labellocations. The layer needs to have the following columns:
      * traindata_type (text): determines how the image generated based on this location will be used in the training. Possible values: 'train', 'validation', 'test'
      * description (text): optional: a description of the label location
      * image_layer (text): optional: if you want to overrule the default image layer used for this label location, you can put the image layer you want to be used here.