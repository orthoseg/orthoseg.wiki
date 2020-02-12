A few slightly technical steps need to be taken to prepare a new segmentation project.

1. Choose a new name for the segmentation project: par example 'greenhouses', 'trees', 'buildings',... In the rest of the manual will be refered to {segment_subject} for the project name.
1. Make a copy of the "project_template" project directory and rename it to {segment_subject}. Then rename the project file
"projects/{segment_subject}/projectfile.ini" to "projects/{segment_subject}/{segment_subject}.ini". In the {segment_subject}.ini file you should change the following variable:
   * [general].segment_subject: change MUST_OVERRIDE to {segment_subject}
The settings used by your project will be as follows:
   1. All existing settings get a default value in the following file: [install_dir/orthoseg/project_defaults.ini](https://github.com/theroggy/orthoseg/blob/master/orthoseg/project_defaults.ini)
   1. You can overrule any of these default settings for all projects in you project directory in the file project [install_dir/projects/project_defaults_overrule.ini](https://github.com/theroggy/orthoseg/blob/master/projects/project_defaults_overrule.ini)
   1. Finally, you can overrule any parameters in the project-specific config file: [install_dir/projects/{segment_subject}/{segment_subject}.ini](https://github.com/theroggy/orthoseg/blob/master/project_template/projectfile.ini) 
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