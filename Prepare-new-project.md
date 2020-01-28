A few slightly technical steps need to be taken to prepare a new segmentation project.

1. Choose a new name for the segmentation project: par example 'greenhouses', 'trees', 'buildings',... In the rest of the manual will be refered to {segment_subject} for the project name.
1. Make a copy of the "project_template" project directory and rename it to {segment_subject}. Then rename the project file
"projects/{segment_subject}/projectfile.ini" to "projects/{segment_subject}/{segment_subject}.ini". Now you can edit the following variables in the project file to your needs:
   * in section [general]
      * segment_subject: the subject name choosen
      * label_names_to_use: the label names in the label data that will actually be used for the training. Features in the training data that have a label_name that isn't in this list will be ignored. Remark: at the moment, orthoseg only supports segmentation of one class per project/subject. So alle label names listed here will be treated as the same segmentation class in the training and output.
   * in section [train]
      * image_layer: the default image layer to generate images from for the training. Remark: you can overrule this default layer per location in the training data
   * in section [predict]: 
      * image_layer: the image layer you want to run predictions on with this config
   * Remark: you project will now use all default setting from {install_dir/orthoseg/helpers/project_defaults.ini}, except for the parameters that are defined in the project file. If you want to overrule any other settings for this project, you can just add them (both the section and the parameter!) in the project file. 
1. If the image layer needed for training/predicting isn't configured yet, configure it in projects/_config/image_layers.ini. Per layer you need to fill out the following properties:
   * wms_server_url: the wms server url
   * wms_layernames: the wms layer name to use to get the images
   * wms_layerstyles: the style name to use (typically 'default')
   * projection: the projection to get the images
   * wms_version: the WMS version to use (typically 1.1.1 or 1.3.0)
   * nb_concurrent_calls: optional: maximum nb of parallel calls 
   * random_sleep: optional: apply a random nb of secs of sleep between calls to evade stressing the wms server too much
   * bbox: optional: only load images in this bbox (eg. 140000, 170000, 180000, 220000)
   * roi_filepath: optional: path to a file containing the region of interest you want to use

If you want to create labels for training based on multiple image layers, you should make a seperate geopackage file per image layer.